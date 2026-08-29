# distro-rig-vps wiki

> *Orientation guide, not a specification. Authoritative: repository source (behaviour), `STATUS.md` (verification), `CONCEPT.md` (security model), `USAGE.md` and the runbooks (procedures).*
> *Last reviewed against `v0.3.0-beta.2` (d5237ac); the agent domain pack it mentions is on `master` since 7e9d1d8.*

Practical, task-shaped notes for people **evaluating or running** the rig.

This wiki is deliberately not documentation. It is a separate git repository with its own
revision history, but its revisions are **not bound to code tags** — so a page cannot tell you what
was true of the build you installed. That makes it good for "how do I get unstuck on Ubuntu" and
bad for anything that must be exactly true.

The links below open the repository's default branch, for orientation. Before relying on an
authoritative file, run `rigctl version` or `dr-vps version`, open that tag or commit, and read the
file **at that ref**.

**Anything authoritative is in the repo, not here:**

| Question | Where the answer actually lives |
|---|---|
| What is it, and what does the boundary look like? | [README](https://github.com/shafir-info/distro-rig-vps#readme) |
| What is verified, and what is not? | [STATUS.md](https://github.com/shafir-info/distro-rig-vps/blob/master/STATUS.md) |
| How is it designed, and what is the security model? | [CONCEPT.md](https://github.com/shafir-info/distro-rig-vps/blob/master/CONCEPT.md) |
| How do I install and operate it? | [USAGE.md](https://github.com/shafir-info/distro-rig-vps/blob/master/USAGE.md) · [INSTALL-RUNBOOK](https://github.com/shafir-info/distro-rig-vps/blob/master/docs/INSTALL-RUNBOOK.md) |
| What can an agent actually run? | [AGENT-GUIDE](https://github.com/shafir-info/distro-rig-vps/blob/master/docs/AGENT-GUIDE.md) |
| How do I point an agent at it once and then just say "use drvps"? | [domain pack](https://github.com/shafir-info/distro-rig-vps/blob/master/share/agent-context/drvps/DOMAIN.md) |
| Which gates ran for a release? | [RELEASE-EVIDENCE](https://github.com/shafir-info/distro-rig-vps/blob/master/docs/RELEASE-EVIDENCE.md) |

## Start here

- **[Evaluating the rig](Evaluating-the-rig)** — decide whether to install it, without committing a machine you care about.
- **[Troubleshooting](Troubleshooting)** — symptom, likely cause, what to run next.
- **[Host notes](Host-notes)** — per-distribution papercuts people have hit.
- **[Driving it from an agent](Driving-it-from-an-agent)** — pointing a coding agent at the rig.
- **[Glossary](Glossary)** — golden, overlay, simnet, drvpsctl, SEAM/GATED/LIVE, splice.

## In one paragraph

The rig boots disposable, real-boot Linux VMs from digest-pinned golden images and hands an
unprivileged host account root **inside the guest**. The rig grants that account no host sudo, no
`/dev/kvm` and no libvirt: its whole capability is submitting validated requests over a Unix socket
to a watcher that never runs as root. Guests have no general route out — the fence opens the
package cache and configured mock ports, plus any destination a root operator has approved.
Breaking a guest is the intended use; `recreate` re-clones its pinned base.

It is a single-host rig with one agent trust domain. It is not a multi-tenant platform, not a
container runtime, and does not claim a zero-trust boundary.
