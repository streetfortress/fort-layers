# The rendered tree — why the monitoring layer's files are shaped as they are

`fort monitoring scaffold` renders configuration, not prose: the files
carry no commentary, and the estate owns them from the first commit. This
page holds the reasons behind the shapes, so a reader of a bare file can
find the why here. What each file *is* and where it lands is the render
table in [monitoring.md](monitoring.md), "The verbs".

## Lines the verbs read

| File | Anchor | Who reads it |
| --- | --- | --- |
| `flux/infrastructure/configs/monitoring/kustomization.yaml` | the `patches:` entry whose `path` is `push-metrics.yaml` | `scaffold` adds it when `[push] metrics` is on and the file predates the push; `check` requires it. |
| `flux/apps/<hub>/gateway/kustomization.yaml` | `- path: listener-grafana.yaml` under `patches:` | `scaffold` appends it; `check` requires it. |
| `nixos/hosts/<hub>/default.nix` | the `monitoring-hub` module import and `sfi.monitoring-hub.enable = true` | `scaffold` appends both; `check` requires both. |
| `flux/hub/<hub>/kustomization.yaml` | `- <fort>.yaml` | `scaffold` adds, `dismantle` removes, `check` requires one per fort. |

## The two layer files

`layers/monitoring/estate.toml` is `[push]`: both streams on unless a
line says otherwise. `layers/monitoring/forts/<fort>.toml` is
`[monitoring]`, the positive declaration that the hub watches the fort.
The fort that serves the role adds `[monitoring.hub]`: `hostname` is what
`grafana.<hostname>` hangs off on the fort's Gateway, and
`[monitoring.hub.retention]` is how long the hub keeps what it receives,
the central Prometheus's TSDB and Loki's filesystem store. The fort's
disk is the horizon; a layer built on this one that adds an object store
owns longer ones. The first scaffold of a hub fort writes this file with
the defaults and stops, so the operator refines it before the stack
renders.

## The edge stack

**prometheus-edge.yaml.** Full mode, not Agent: rule evaluation must keep
working on the edge when the mesh is down, and the WAL dominates memory
either way, so Agent mode buys nothing. Local retention is short and
nearly free: 24h with a size cap under the PVC. `externalUrl` is the mesh
NodePort, so an alert's Source link resolves from any mesh member rather
than a pod URL. `externalLabels` are the two identity labels every series
leaves the fort with, `cluster` and `estate` from cluster-vars (forts#50):
a hub that serves several estates groups by estate, and the dead man's
switch keys on cluster alone. Changing either on a running edge changes
the identity of every series it remote-writes; the hub's old series end
and new ones start. The `securityContext` pins uid 65534, which is what
the image runs as and what the TSDB on local-path is owned by, so an
image change cannot strand the data. `alerting` names the local
Alertmanager and only it: Prometheus fans out to every configured
Alertmanager, so a second target double-pages. The selectors take every
monitor and rule except rules labelled `monitoring.sfi/scope: central`,
which belong to the hub's ruler and must not evaluate twice.

**alertmanager-edge.yaml and alertmanager-config.yaml.** One replica,
pages with the mesh down, which is the point of the edge stack. The
config is a plaintext Secret committed in the repo, because nothing in
the default is a secret and a route change should be a readable diff;
the operator reads `alertmanager-<name>`, key `alertmanager.yaml`, and
silently ignores any other name. The default route delivers to a receiver
with no integration, so a fresh estate reconciles green. A notifier is an
opt-in edit plus one secret; [monitoring.md](monitoring.md), "The
Alertmanager config is committed, the webhook is opt-in", has the three
steps.

**rules-edge.yaml.** "This cluster is unhealthy" and nothing else; these
must evaluate and page locally with the mesh down. Cross-cluster rules
and the dead man's switch live on the hub's ruler so nothing pages
twice. The less obvious rules: `KubeInitContainerCrashLooping` exists
because init containers restart under a separate KSM metric and a
grafana init-chown crashloop was invisible to the pod rule.
`KubePodImagePullFailing` exists because a pod that never starts restarts
nothing; KSM's waiting-reason gauge is sparse since v2, so an absent
series is the healthy state, and the 20m `for` rides out a registry
hiccup. `FluxResourceNotReady` reads the KSM customResourceState wiring
below and skips suspended resources, which are deliberately not ready.
`TextfileCollectorBroken` guards the whole textfile-collector pattern,
since one unreadable `.prom` file silently drops every metric in it.
`NixosGenerationPinned` nags after 6h because a rollback hold is
deliberate for hours, not days, and a forgotten one is a host quietly off
main. `WireGuardPeerSilent` is keepalive-gated so roaming clients going
quiet never page; mesh peers all carry persistentKeepalive and handshake
every 2 to 3 minutes, so 300s is death, not jitter. `WireGuardMetricsStale`
catches a dead collector timer, without which the peer rule would
eventually fire on stale handshake ages.

**servicemonitors.yaml.** The KSM endpoint sets `honorLabels` because
KSM's labels describe the objects it reports on, and drops the
scrape-target identity labels the operator stamps (namespace, pod,
service, endpoint, container): they say nothing about the reported
object and land `namespace="kube-state-metrics"` on metrics that have no
namespace of their own. `job` and `instance` stay so `up` and TargetDown
keep identifying the target. The kubelet monitor scrapes the
authenticated 10250 port through the operator-maintained
`kube-system/kubelet` Service, with `insecureSkipVerify` because k3s
signs the kubelet serving cert for the node name, not the service path.

**podmonitors.yaml** scrapes pod ports directly for components whose
charts ship no metrics Service, so the controllers layer stays uncoupled
from the monitoring CRDs. **node-exporter.yaml** is the scrape seam for
the host's node_exporter, a NixOS service: an Endpoints-backed headless
Service at the host's mesh address, which pod traffic reaches on cni0
where k3s-server opens 9100; the relabel sets `instance` to the cluster
name because dashboards key on names, not IP:port pairs.
**mesh-services-edge.yaml** exposes the edge Prometheus and Alertmanager
as NodePorts (9090 → 30909, 9093 → 30993) because 80/443 face the public
internet on a cluster fort and the mesh interface, opened in
k3s-server.nix, is the trust boundary; silences live per Alertmanager,
so edge alerts can only be silenced here. **ops-read.yaml** is the
layer's read rule for the read-only ops identity (forts#169): a
ClusterRole labelled `sfi.ops/read: "true"` with no binding, which the
core's aggregated role takes up.

**push-metrics.yaml** is a kustomize patch, not an edit of the rendered
Prometheus CR: it adds `remoteWrite` to the hub's NodePort 30990 at
`HUB_MESH_IP`. The mesh IP, not a name: a dual A record survives only
because Go's dialer retries every answer, and the paging path should not
depend on dialer behaviour. The push carries no authentication; the mesh
is the boundary.

## The controllers

**prometheus-operator-crds** ships the CRDs apart from the operator so
CRD upgrades are explicit and kube-prometheus-stack runs with
`crds.enabled=false`. **prometheus-operator** is kube-prometheus-stack
with every bundled component off: the edge Prometheus and Alertmanager
are the layer's own CRs, node_exporter is a host service, and
kube-state-metrics ships from its own release. Control-plane scrape
targets are off because single-node k3s embeds them in the k3s process;
kubelet and cadvisor get the hand-written ServiceMonitor above.
Admission webhooks and their TLS are off, one less moving part per
cluster, and the operator still rejects malformed rules at reload.
`kubeletService` stays on because the kubelet ServiceMonitor selects it.

**kube-state-metrics** keeps its NodePort 30080 from the pre-fort layout.
Its `customResourceState` turns flux CR status into `gotk_resource_info`
(ready condition, applied revision, suspended), the flux-blessed pattern
from flux2-monitoring-example; `rbac.extraRules` grants the list and
watch the collector needs, without which it logs forbidden errors and
exports nothing. `attempted_revision` beside `revision` on a
Kustomization is the flux drift signal: lastApplied advances only on a
fully healthy reconcile. A layer with CRDs of its own adds one more
`resources:` entry and the matching rbac rule.

**fluent-bit** is one DaemonSet per cluster: container logs by CRI tail,
host journald, and the API server's audit log from `/var/log/kube-audit`,
which exists only on forts whose manifest sets `[cluster] audit_logging`;
a tail on an absent path reads nothing, so a fort that does not audit
pays nothing. Loki push goes to `HUB_MESH_IP`, not a name: fluent-bit's
resolver takes one answer per attempt and cannot retry across records.
The label set is identical on every cluster: `job`, `cluster`, `estate`,
`host`, `namespace`, `pod`, `container`. Everything else stays in the
line, which `Merge_Log` has already lifted into fields, so it is
queryable without burning label cardinality. `host` comes from record
accessors, not a `${NODE_NAME}` env reference, because flux's post-build
envsubst is strict and fails the whole layer on a variable cluster-vars
does not define; bare `$accessors` pass through untouched. The audit
stream has no host field, so its `host` is `$${NODE_NAME}`: flux turns
`$$` into one `$` and leaves the name alone, so fluent-bit sees the plain
env reference, filled from `spec.nodeName` by the `env` block. The
`HOSTNAME` env in a DaemonSet pod is the pod's name, not the node's.
`/var/lib/fluent-bit` persists the tail and journald cursors so logs are
not re-shipped from head after a restart.

## The hub

**namespace.yaml.** The central stack has its own namespace apart from
the edge's `monitoring` because the operator maintains one
`alertmanager-operated` and one `prometheus-operated` Service per
namespace that selects every pod of that kind in it; co-located, every
edge alert would fan into both Alertmanagers.

**central-prometheus.yaml.** The remote-write receiver for every edge,
and the estate's whole metric history at the table's retention with a
size cap under the PVC. Retention on the fort's disk is not durability;
the backup is a backup of the volume. It evaluates the fleet rules, every
PrometheusRule labelled `monitoring.sfi/scope: central`, the label every
edge excludes, so the rule sets are disjoint; the dead man's switch of
every fort arrives through the subscription and evaluates here, where the
silence is visible. Static targets are `ScrapeConfig` CRs with the same
label, not `additionalScrapeConfigs`: the plain forts' targets arrive
through the subscription and an estate's probes sit beside this file.
Both selectors pin the namespace through the kube-populated name label.
No `externalLabels`: `prometheus` is operator-reserved and the injected
pair is identity enough. The Role grants endpoint reads in this namespace
only, because `spec.alerting` is implemented as endpoint discovery; the
uid pin and the single Alertmanager target are the edge's reasons.

**alertmanager-central.yaml and alertmanager-config.yaml** mirror the
edge pair, grouped by alert name and cluster so a fleet-wide alert is one
notification per fort and a fort's burst is one. The opt-in webhook
secret lives under the hub fort's own sops rule, since the hub cluster is
the only reader.

**loki.yaml.** Loki 3.x as a single binary with the TSDB index and chunks
on the filesystem. `clusterLabelOverride` is the cluster-var: the chart's
ServiceMonitor relabels `cluster` onto every series and remote_write does
not overwrite a label a series already carries, so at the default (the
release name) the hub's own identity would be lost for exactly this job.
`retention_period` is inert without the compactor enforcing it, hence
`retention_enabled` and a delete-request store; `delete_request_cancel_period`
is 10m because the default 24h is too slow when a stream runaway is what
you are deleting. `otlp_config` decides which resource attributes become
index labels, on the receiver and not the sender: the stream identity
plus a task attribution pair (`repo`, `issue`); the rest is structured
metadata. The ruler runs inside the single binary, reads rules the chart's
sidecar syncs from ConfigMaps labelled `loki_rule`, and fires into the
central Alertmanager; `/rules/fake` is Loki's fixed tenant with auth
disabled. The SimpleScalable targets are zeroed explicitly because the
chart refuses to render both modes at once; gateway, caches, canary and
test are off for a single node.

**loki-rules.yaml** holds the fleet log rules; log rules cover what
metrics cannot see, and rate-shaped health stays on the Prometheus side
so nothing pages twice. `NixosUpgradeFailed` reads PID1's failure record
from the journald stream; the 1h window means it self-resolves an hour
after firing, and the notification is the deliverable.

**grafana.yaml.** The datasource uids are the contract a dashboard names
(`fenqsyb8rfke8c` metrics, `cenug0ko9f4zkd` logs): a query tier repoints
the url and keeps the uid. `initChownData` is off because the chart's
init runs with `drop ALL, add CHOWN` and cannot descend into the 0700
directories grafana creates, so it crashloops after first boot; grafana
owns its data from birth and fsGroup covers the volume.
`deploymentStrategy` is `Recreate` because a RWO PVC and RollingUpdate
briefly run two grafanas on one sqlite, and the explicit `rollingUpdate:
null` is load-bearing: a live Deployment carries parameters from its
RollingUpdate days and the API rejects the merged object unless the
apply clears them. Every Alertmanager is registered as a datasource so
Grafana's Silences page is the single pane; silences are per
Alertmanager, so an alert firing from three edges needs three. The
datasources sidecar is how each watched fort's edge Alertmanager arrives,
without an edit to this file.

**mesh-services.yaml** exposes the central Prometheus (30990) and Loki
(31100) as NodePorts, since the ingress path means nothing to a
remote_write client on the mesh; the hub module opens both on the mesh
interface. **servicemonitors-central.yaml** scrapes the operator-managed
half of the stack through the operator's own `operated-*` labels; the
chart-managed half ships its own monitors, and the namespace selector
default keeps the edge's identically named services out of scope.
**blackbox.yaml** ships the prober and no targets: a probe is a
`ScrapeConfig` the estate adds, labelled central, with `metricsPath
/probe` and `__address__` relabelled to the exporter. **kustomization.yaml**
lists `grafana-admin.sops.yaml` before `mint` writes it, the kustomize
guard, and bundles the two dashboards as `grafana_dashboard` ConfigMaps.

**serve.yaml** is the hub's subscription to `flux/hub/<hub>/` of this
repo through the estate's own flux source, applied as a ServiceAccount
that can write PrometheusRule, ScrapeConfig and ConfigMap in
`monitoring-central` and nothing else: a fort file that names another
kind or namespace fails to apply, which is the guard. Flux is the
reconciler, so a dismantled fort leaves by prune.

## The watched side

**`flux/hub/<hub>/<fort>.yaml`** holds everything the hub has to know
about one fort, so no fort is configured outside its own paths and
nothing is written into the hub's tree. For a cluster fort:
`ClusterStreamSilent` is `absent(up{cluster="<fort>"})` because when an
edge stops remote-writing its series go stale and vanish, and only
`absent()` can fire on missing data; `LogStreamSilent` is the log analog,
a warning distinct from the critical cluster-down page; and the fort's
edge Alertmanager is a Grafana datasource, over the mesh at NodePort
30993, or through cluster DNS when the fort is the hub itself. For a
plain fort there is no edge, so the hub pulls: a `ScrapeConfig` on
node-exporter over the mesh, and `HostDown` on `up == 0`, pull-shaped, so
no `absent()` is needed. `job` is the CR's `jobName`: the operator
relabels job after the target's own labels merge, so a `job` under
`staticConfigs` never survives (deployments#442). `host-node-exporter`
is the name a cluster fort's edge gives the same exporter, so the plain
fort appears on the same dashboards. `cluster` is the fort's name, a
cluster of none but the label every rule keys on; `instance` is the
hostname, as on a cluster fort; `estate` is stamped here because a pulled
target has no edge to stamp it.
