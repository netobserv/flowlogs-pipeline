# OpenShift HAProxy request records

This input receives the versioned HTTP access log in [log-format.txt](log-format.txt)
using UDP syslog. The reported client endpoint is the client IP address and source
port (`%ci:%cp`); it can identify an upstream LB if the original source is hidden.
It relates backend TCP tuples to the client reported by HAProxy,
without uprobes. HTTP, edge and reencrypt Routes are supported. TLS passthrough,
Envoy, user-defined networks and original identities inferred from HTTP headers
are outside this first implementation.

A record describes one completed HTTP request. Backend connection reuse can
associate several clients with the same TCP connection. Records never supply
flow byte/packet counts. The operator configures their path to bypass flow
conntrack, flow deduplication and flow metrics; FLP does not hard-code that topology.
The operator provisions a separate pipeline, Kubernetes enrichment and a Loki
stream with `app="netobserv-proxy"` and `_RecordType="proxyRequest"`.

## Enable with the operator

Configure a source on the FlowCollector:

```yaml
spec:
  processor:
    proxyCorrelation:
      enable: true
      sources:
        - name: openshift-router
          type: HAProxy
          haproxy:
            port: 10514
```

Loki is required. The optional `port` defaults to UDP 10514. The receiver is exposed by
`flowlogs-pipeline-proxy` in Service/Direct deployments, and by
`flowlogs-pipeline-transformer-proxy` with Kafka. Kafka deployments receive these
logs directly in the processors; proxy records bypass Kafka. This is an initial
implementation choice. They share processor resources with flow processing, and
their volume follows HTTP request rate, including requests on reused connections.
Production-scale capacity has not been validated. The bounded input queue drops
records when full (`queue_full` ingestion errors); UDP loss before the queue is
also possible. A future Kafka path could buffer bursts and replay successfully
published records, but processors would still need capacity for the sustained
rate. It would not recover logs lost on the initial UDP hop. UDP delivery is best
effort and is not durable.

Read that Service's allocated `spec.clusterIP` and configure the intended
IngressController explicitly:

```yaml
spec:
  logging:
    access:
      destination:
        type: Syslog
        syslog:
          address: <receiver Service clusterIP>
          port: 10514
          facility: local0
          maxLength: 2048
      httpLogFormat: <exact single line from log-format.txt>
```

The operator does not change IngressControllers. Review existing logging first:
changing the destination replaces it; use a relay if you need to retain another
consumer. The destination requires an IP address, and must be updated if the
Service is recreated with a new address. Ensure router egress policies allow it.
The operator's ingress NetworkPolicy allows this port from `openshift-ingress`
and the OVN host-network peer where applicable. Host-network rules cannot
authenticate individual routers. UDP syslog carries no sender authentication;
keep this receiver private and control access to its network.

If an external LB hides the client source address, it must provide that identity
to the router (for example, through an explicitly configured PROXY protocol).
Without it, the record identifies the LB. The current payload does not include X-Forwarded-For, and the receiver does not
use that header to infer client identity. Supporting it would require updating
the versioned contract and parser, defining trusted proxies and header selection
rules, and distinguishing a header-derived address from the observed IP/port
endpoint: the header does not reliably carry the original source port.

## Timing and limits

`%trg` supplies UTC request start time to the second, `%tr` supplies request-start
milliseconds, and `%Ta` supplies active request duration in milliseconds. These
are request timestamps, not the connection accept timestamp. Partial/early logs
(with `+` duration), missing backend sockets, unknown versions, invalid endpoints
and durations beyond 24 hours are discarded. Do not enable `logasap` for this
contract. Health checks without a backend do not produce correlation records.
`ProxyRequestID` is `<instance>/<process>/<request-counter>/<request-start-ms>`,
using `%H`, `%pid`, `%rt` and the parsed request start time in Unix milliseconds.
For example: `router-abc/37/12/1793190860050`. All four components must repeat for
a key collision; this is a composite deduplication key, without a formal global
uniqueness guarantee across restarts.

All fields in `log-format.txt` are required by the current parser. Matching uses
the backend tuple and request interval, the client endpoint identifies the client,
and source/counter/start-time fields construct the request ID. The frontend
destination is retained context and is also required, even though the lookup does
not use it. `%fi:%fp` and `%bi:%bp` describe separate frontend/backend sockets;
their addresses can be equal without making their ports interchangeable.

The Loki entry timestamp is reception time (`TimeReceived`, in seconds), rather
than a stream label. The operator configures `app="netobserv-proxy"`,
`_RecordType="proxyRequest"`, `SrcK8S_Namespace`, `DstK8S_Namespace` and
`K8S_ClusterName` as stream labels, with dynamic values when populated, plus
configured static Loki labels (`app` is overridden). Client/backend IPs, ports,
request IDs and request timestamps remain JSON fields to avoid stream cardinality.

The console matches the full tuple in either direction and exact request overlap:
`ProxyStartMs <= flowEndMs` and `ProxyEndMs >= flowStartMs`, without clock tolerance.
It searches reception time from the start of the second containing flow start
(to account for `TimeReceived` precision) through flow end plus ten minutes,
capped at now. Rounding the reception-time bound does not expand request overlap.
A lookup accepts flow intervals up to 24 hours and returns at most 1000 entries
before request-ID deduplication. It reports its coverage and result limit. Until
ten minutes after flow end, the UI warns that more records may arrive and asks
the user to run the search again; the completed lookup does not auto-refresh.
Closing that arrival window does not guarantee completeness. Long-running requests,
buffering, packet loss or missing configuration can leave gaps. An empty result
is not proof that no clients used the connection.

The first console integration is administrator-only. Multi-cluster lookups require
the flow's cluster identity; overlapping network addresses without identity and
user-defined networks are unsupported. Request URLs, headers and bodies are not
collected. IP/port/request IDs are not Loki stream labels.

## Standalone FLP

A minimal receiver can be configured as follows (add enrichment and a writer):

```yaml
pipeline:
  - name: proxy
parameters:
  - name: proxy
    ingest:
      type: haproxy
      haproxy:
        address: ':10514'
        bufferLength: 1000
        maxMessageSize: 2048
```

The queue and datagram size are bounded. Oversized, unsupported, incomplete,
malformed, backend-less and queue-full messages increment the existing ingestion
error counter with a bounded error category, without logging the original payload.
The socket is closed when the pipeline shuts down.

## Forward to multiple consumers

The IngressController supports one access-log destination and one HTTP log
format. FLP does not re-forward the original logs. To retain another consumer,
run a separately managed relay such as rsyslog or syslog-ng:

```text
HAProxy router -> relay UDP Service -> NetObserv proxy receiver
                                   -> existing log consumer
```

[rsyslog-relay.conf](rsyslog-relay.conf) is a fan-out configuration example.
Replace the destination placeholders, mount it as the relay's rsyslog
configuration and expose UDP port 10514 with a Service. Point the
IngressController's `destination.syslog.address` at the relay Service's allocated
ClusterIP and `port` at 10514. Keep the exact `httpLogFormat` in `log-format.txt`.
Validate the configuration with `rsyslogd -N1 -f /path/to/rsyslog-relay.conf`
before starting the relay. The NetObserv operator does not deploy this component.

The example preserves each raw syslog message, including the HAProxy envelope
and versioned JSON payload required by this receiver. The other consumer must
accept this format, or its copy must be transformed from the available fields.
A relay cannot restore fields absent from the router's configured log format.
This example uses UDP for both outputs and adds no delivery guarantee.

Allow router egress to the relay and relay egress to NetObserv. When the relay
runs in the operands namespace, the operator's same-namespace allowance applies.
Otherwise add an administrator-managed NetworkPolicy allowing the relay's actual
source namespace/pods to reach the FLP workload on its configured UDP receiver
port. Do not edit the reconciled operator policy directly.
