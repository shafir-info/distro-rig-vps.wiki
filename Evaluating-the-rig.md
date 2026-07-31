# Evaluating the rig

> *Orientation guide, not a specification. Authoritative: repository source (behaviour), `STATUS.md` (verification), `CONCEPT.md` (security model), `USAGE.md` and the runbooks (procedures).*
> *Last reviewed against `v0.3.0-beta.2` (d5237ac).*

For deciding whether this is worth adopting, without risking a machine you care about.

Installation is a **privileged, host-modifying, one-time step**. It creates a service account and a
group, installs systemd units, defines a libvirt network, loads nftables rules, and takes over
`/etc/squid/squid.conf`. That is not a thing to try on your workstation because you were curious.

## What you need

- A spare or nested KVM host you can rebuild. Fedora has the most bare-metal evidence behind it;
  see the host-installer matrix in the [README](https://github.com/shafir-info/distro-rig-vps#readme).
- Hardware virtualisation: `grep -qE '\b(vmx|svm)\b' /proc/cpuinfo && echo ok`
- Enough disk for a golden plus overlays. A 12 GB root is tight; the goldens are several GB each.
- The host packages listed in the README. `dr-vps doctor` checks the ones it depends on.

## The evaluation itself

Follow the [README quick start](https://github.com/shafir-info/distro-rig-vps#quick-start-operator)
for the real commands — they are versioned and this page is not. The shape is:

1. Stage the tree root-owned under `/opt`. The installer refuses a user-owned checkout by design,
   because root executes those files.
2. `dr-vps-setup --yes`.
3. **Re-login.** Group membership does not apply to your existing session, and skipping this is the
   single most common "it doesn't work" report.
4. Build one golden. It takes a while; it is a real distro image being fetched, verified and baked.
5. Add an agent account to `drvpsctl` and re-login *as that account*.
6. Drive the loop: `create` → `wait` → `exec` → break it → `recreate` → `destroy`.

## What to look at while deciding

- **`dr-vps doctor`** — the capability gate. If this is unhappy, nothing downstream will work.
- **The demo in the README** — the same loop, recorded. If your run differs from it, that difference
  is the interesting thing.
- **[STATUS.md](https://github.com/shafir-info/distro-rig-vps/blob/master/STATUS.md)** — read the
  LIVE / SEAM / GATED table *before* concluding something is broken. Several subsystems are
  deliberately off by default or verified only offline, and the table says which.

## Uninstalling

Preview first:

```
sudo /opt/distro-rig-vps/bin/dr-vps-setup --uninstall --dry-run
```

Then, if it looks right, drop `--dry-run`. Uninstall removes the rig's network, nft rules, units,
spool and state — **including stored goldens, overlays and snapshots** — while destroying only
libvirt domains it can prove are store-owned, by UUID. The UUID restriction governs which *domains*
it touches, not which persisted data it deletes. Back up anything you mean to keep.

## Judging it fairly

Two failure modes are worth naming, because both produce a wrong conclusion:

- **Treating a SEAM subsystem as broken.** SEAM means offline-verified only, not defective.
- **Expecting container ergonomics.** Boots take real time, goldens take real disk, and the fence
  really does block the internet. Those are the product, not friction.
