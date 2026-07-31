# Host notes

> *Orientation guide, not a specification. Authoritative: repository source (behaviour), `STATUS.md` (verification), `CONCEPT.md` (security model), `USAGE.md` and the runbooks (procedures).*
> *Last reviewed against `v0.3.0-beta.2` (d5237ac).*

Per-distribution notes from running the rig on real hosts. **This is the page most worth adding
to** — it is exactly the kind of content that would go stale in the repository but stays useful
here, as long as each entry is dated and says what it was tested on.

Nothing here overrides
[STATUS.md](https://github.com/shafir-info/distro-rig-vps/blob/master/STATUS.md). If an entry
disagrees with it, STATUS.md is right and the entry is out of date.

## Format for new entries

    ### <distribution and version>
    Tested: <date> · <bare metal | nested L1> · kernel <version>
    <what worked, what needed doing, anything surprising>

Sign entries however you like. Undated entries will be removed — an undated host note is
indistinguishable from a wrong one.

---

### Fedora

Tested: 2026-07 · bare metal · Fedora 44

The most-exercised host family. Notes:

- **SELinux**: relabel the staged tree — `restorecon -RF /opt/distro-rig-vps`.
- **squid**: Fedora's stock `squid.conf` has no `conf.d` include, so the rig owns the whole file.
  If you already run squid for something else, `--force-squid` is required and it will take over
  that config. Do not do this on a host whose squid you care about.
- **firewalld**: if active, its zone REJECT outranks the rig's nft ACCEPT for guest→cache traffic.
  The installer handles this now (scoped rich rules plus the bridge's zone binding), but a real
  firewalld-host run is still listed as pending in STATUS.md — so if the cache is unreachable from
  guests on a firewalld host, that is the first thing to check.

### Ubuntu

Tested: 2026-07 · nested L1 · 22.04 / 24.04 / 26.04, and bare-metal 26.04 use reported by the
maintainer (recorded in STATUS.md as operator-reported, not a gate run)

- **Kernel readability**: Ubuntu ships `/boot/vmlinuz-*` mode 0600, so the non-root build user
  cannot read it and supermin cannot build the libguestfs appliance. Golden builds fail with
  `supermin exited with error status 1` until the kernel is readable.
- **Admin group is `sudo`, not `wheel`.** If you are checking that an agent account has no
  administrative rights, checking `wheel` alone proves nothing here.
- **Disk**: the stock Ubuntu cloud images are small (~2–3.5 GB root). The shipped `ubuntu*` recipes
  set `disk_size: "12G"` for that reason; cloud-init `growpart` expands the guest root on first
  boot.

### CentOS Stream / EL9

Tested: 2026-07 · nested L1 · centos9

- Exercises the `genisoimage` seed-builder fallback where `cloud-localds` is absent.
- Uses a pinned EPEL repo.

### Rocky, Debian

Container-tier evidence only (rootless podman with a real squid). No bare-metal or nested install
run recorded. If you run one, please add an entry.

---

## Disposable nested-L1 overrides -- NOT host tuning

The nested presentation recorder lowers the capacity and bake-space floors **inside its throwaway
L1 only**, and says so in the script: safe for a disposable guest, never to be carried to a real
host. The bake floor in particular guards against a build filling the disk and truncating files in
place.

On a real host, treat a `doctor` capacity refusal as a capacity problem — add RAM or disk — not as
an invitation to lower a safety floor.

For the recorder's current overrides and its reasoning, read `media/record-demo-nested.sh` at the
tag matching your checkout rather than trusting a copy here.
