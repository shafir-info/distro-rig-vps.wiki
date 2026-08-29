# Glossary

> *Orientation guide, not a specification. Authoritative: repository source (behaviour), `STATUS.md` (verification), `CONCEPT.md` (security model), `USAGE.md` and the runbooks (procedures).*
> *Last reviewed against `v0.3.0-beta.2` (d5237ac); the agent domain pack it mentions is on `master` since 7e9d1d8.*

Terms that appear throughout the documentation and are not obvious from context.
[CONCEPT.md](https://github.com/shafir-info/distro-rig-vps/blob/master/CONCEPT.md) is authoritative
for all of them.

**golden** — an immutable, digest-pinned qcow2 image of a real distribution, built by the operator
from a recipe. Its id is content-addressed over the raw virtual-disk stream, so identical guest
content yields the same id regardless of container metadata. Agents never build these.

**overlay** — the copy-on-write disk a VM actually runs on, backed by exactly one pinned base:
a golden, or an owner-authorized snapshot for a VM created with `use --from-snap`. `recreate` drops
the overlay and re-clones that same base, which is why a reset is a fresh clone rather than a
repair.

**pinned base** — what a VM resets to. Usually a golden; for a VM created from a snapshot
(`use --from-snap`) it is that snapshot. Saying "resets to the golden" is wrong in the snapshot
case.

**recipe** — the per-distribution JSON in `etc/recipes/` naming the upstream image, its expected
sha256, the package-manager family, and optionally a larger `disk_size`. Adding a distribution
inside an existing family needs a recipe and an allowlist entry, not code.

**simnet** — the isolated libvirt network guests sit on. Own bridge, DHCP on, internal DNS off.

**the fence** — the deny-by-default nftables ruleset plus the libvirt port isolation that together
stop a guest reaching the host, its siblings or the internet. Re-applied every boot and roughly
every two minutes by a root oneshot; VM creation and guest-exec fail closed while its marker is
stale.

**the cache** — the rig's squid, the one endpoint guests normally reach. It SSL-bumps allowlisted
mirrors so package files are cached across VMs. The guest's package manager still GPG-verifies
everything: the cache is speed, never trust.

**splice** — an additional egress destination. A `drvpsvc` member can *request* one; a root
operator reviews and approves it. Off until an operator opens one.

**the gate** — the single authorization choke point before any `virsh`/`ssh`/`scp` on an
agent-named VM. Two tiers: an identity bind proving the live domain is the store row, and for
guest-I/O verbs a positive closed-shape proof over the live domain XML.

**the watcher** — the never-root service (`User=drvps`) that executes the fixed verb whitelist. It
is trusted infrastructure: it owns the state, and the model does not defend against a hostile
watcher.

**drvpsctl** — the group granting access to the submit socket. One rig is one agent trust domain;
do not co-tenant mutually distrusting agents in it.

**drvpsvc** — the operator-created service-plane group. Adds quota-gated service-class VMs and the
ability to *request* a splice. Not created by the installer.

**domain pack** — [`share/agent-context/drvps/DOMAIN.md`](https://github.com/shafir-info/distro-rig-vps/blob/master/share/agent-context/drvps/DOMAIN.md):
the compact orientation a persistent-memory agent loads on "use drvps". It defers to the AGENT-GUIDE
and to `rigctl`; a drift test keeps its verbs real. The Claude Code skill (`drvps-skill-install`) is
its adapter.

## Verification states

`STATUS.md` owns both the legend and every subsystem's assigned state. Open it **at the tag or
commit matching your installed build** and use the exact state shown there; the vocabulary itself
can change, so a copy here would drift silently.

The distinction people get wrong: a state is not a defect. A subsystem being verified only offline,
or built but switched off by default, is not by itself evidence of a bug. Report the concrete
behaviour that is wrong within the documented current scope, separately from its verification
state.
