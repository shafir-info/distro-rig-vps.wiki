# Troubleshooting

> *Orientation guide, not a specification. Authoritative: repository source (behaviour), `STATUS.md` (verification), `CONCEPT.md` (security model), `USAGE.md` and the runbooks (procedures).*
> *Last reviewed against `v0.3.0-beta.2` (d5237ac).*

Symptom first. The canonical exit-code list is
[CONCEPT.md §9](https://github.com/shafir-info/distro-rig-vps/blob/master/CONCEPT.md); the canonical
recovery steps are in the
[README](https://github.com/shafir-info/distro-rig-vps#troubleshooting) and
[USAGE.md](https://github.com/shafir-info/distro-rig-vps/blob/master/USAGE.md). This page is the
"what does this actually mean" layer on top.

## `rigctl: could not reach the submit socket`

Almost always one of two things:

- **Your current session is not in `drvpsctl`** — either the account was never added, or it was
  added and you have not logged out and back in since. Group membership does not apply
  retroactively to a running session. `id -nG` shows what your *current* session has.
- The socket unit is down: `systemctl status drvps-rigsubmit.socket`.

## `rigctl` timed out

The envelope distinguishes two cases, but **treat either as indeterminate for a mutation**:

- **claimed** — a worker recorded the claim. The operation may still be running, or the watcher may
  have died mid-operation. Look at `journalctl -u drvps-rigctl`.
- **never claimed** — no durable claim marker was seen. The request may still be queued, the watcher
  may be stalled or down, or the claim write may have failed while the operation nevertheless ran.

Do not blindly retry a mutation on either result. If the first attempt used `--idem`, repeat the
byte-identical command with the same key; otherwise check what actually happened before retrying.

## A verb refused with exit 24 (egress policy)

The fence is stale or was flushed. A root oneshot re-applies it every boot and roughly every two
minutes, and VM creation plus guest-exec deliberately **fail closed** while the marker is missing.
Check `systemctl status drvps-egress`. This is the expected behaviour after something flushed
nftables out from under the rig, not a bug.

## A verb refused with exit 12 (capability)

Exit 12 is a **generic** capability refusal, not necessarily a host one — read the returned error
text. For egress or service-class operations it is usually the caller: check current `drvpsvc`
membership and whether the operator enabled that path. For a genuine host capability failure, the
operator runs `dr-vps doctor`.

## The guest cannot install packages

Expected, unless it is going through the cache — the fence is deny-by-policy.

**Do not use the presence or absence of a default route as the health test.** The nftables policy
enforces the boundary, not the route table, and `10.123.0.1` is the simulated network's
gateway/cache endpoint rather than a leak.

Check the proxy and CA configuration **for the package-manager family this golden uses** — the
dnf paths below are not valid checks on an apt guest:

```
# dnf family (fedora, centos, rocky)
grep -i proxy /etc/dnf/dnf.conf
trust list --filter=ca-anchors | grep distro-rig-vps
```

For other families see the version-matched install runbook. On the host: `squid -k parse`, and
check the mirror is in the **installed** allowlist at `/etc/distro-rig-vps/fleet.json` — not the
copy in the source tree.

## A golden build fails

- **Checksum mismatch** — several recipes ship with a `PIN_ME` placeholder and the operator must pin
  the vendor sha first; the build refuses fail-closed until it matches. Ubuntu's cloud-image URLs
  are rolling, so a previously good pin can drift when the vendor republishes.
- **`supermin exited with error status 1`** on a Debian/Ubuntu host — the non-root build user cannot
  read the kernel, because those distributions ship `/boot/vmlinuz-*` mode 0600.
- **The appliance cannot resolve DNS** — `/etc/resolv.conf` is the systemd-resolved stub, which is
  useless inside the libguestfs appliance.

The build's own error message names both of the last two, with the fix. Read it rather than
guessing.

## A VM shows as `broken`

`dr-vps destroy <id>` clears it, and the reaper eventually reaps expired broken VMs anyway. This
state exists so that a VM whose rebuild was interrupted cannot be silently used.

## Before reporting a bug

Have ready: host distribution and kernel, bare metal or nested, `rigctl version` or `dr-vps
version`, `dr-vps doctor` output, and which guest or golden was involved. The
[issue form](https://github.com/shafir-info/distro-rig-vps/issues/new/choose) asks for exactly
these, because without them the first two replies are always the same questions.

**Redact before pasting.** Journal and console output can contain credentials, tokens and private
addresses.
