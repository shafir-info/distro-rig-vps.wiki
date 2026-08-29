# Driving it from an agent

> *Orientation guide, not a specification. Authoritative: repository source (behaviour), `STATUS.md` (verification), `CONCEPT.md` (security model), `USAGE.md` and the runbooks (procedures).*
> *Last reviewed against `v0.3.0-beta.2` (d5237ac); the agent domain pack it mentions is on `master` since 7e9d1d8.*

The [AGENT-GUIDE](https://github.com/shafir-info/distro-rig-vps/blob/master/docs/AGENT-GUIDE.md) is
the complete, drift-tested verb reference and is kept code-true by a test. Read that for *what* the
commands are. This page is about *how to point an agent at them* and what tends to go wrong.

## Set-up, once

The agent is an ordinary unprivileged host account in `drvpsctl`. It needs no sudo, no `/dev/kvm`
and no libvirt group. After `usermod -aG drvpsctl <account>` it must **log in again** — this is the
most common first-run failure.

Any agent with a persistent memory or instruction file (`CLAUDE.md`, `AGENTS.md`, another tool's
notes) can be pointed at the repository's domain pack,
[share/agent-context/drvps/DOMAIN.md](https://github.com/shafir-info/distro-rig-vps/blob/master/share/agent-context/drvps/DOMAIN.md) — a compact,
drift-tested orientation: the mental model, the four-command start, the envelope, and what bites.
After that, "use drvps" in a task is enough.
[MEMORY.example.md](https://github.com/shafir-info/distro-rig-vps/blob/master/share/agent-context/drvps/MEMORY.example.md) beside it is the entry to
copy; the rig never edits a memory file for you.

For Claude Code specifically there is a skills pack, the adapter for the same domain:
`drvps-skill-install` writes only the agent's own `~/.claude`, needs no sudo, and is idempotent, so
a future session discovers the verbs without re-reading the guide.

## The shape of the loop

Check every verb. A trailing pipe would hide the failure — `$(... | jq -e ... | tr ...)` reports
`tr`'s status, so a refused verb still assigns cleanly and the script runs on with an empty id:

```sh
# Run an enveloped verb: fail on transport error AND on a refusing envelope.
run_verb() {
  local reply rc
  reply=$("$@"); rc=$?
  [ "$rc" -eq 0 ] || { printf '%s\n' "$reply" >&2; return "$rc"; }
  printf '%s\n' "$reply" | jq -e 'select(.status=="ok" and .exit_code==0)' >/dev/null \
    || { printf '%s\n' "$reply" >&2; return 1; }
  printf '%s\n' "$reply"
}

reply=$(run_verb rigctl create <name> <distro>) || exit 1
vmid=$(printf '%s\n' "$reply" | jq -er '.stdout | rtrimstr("\n")') || exit 1

run_verb rigctl wait     "$vmid" >/dev/null || exit 1
run_verb rigctl exec     "$vmid" '<anything>' || exit 1
run_verb rigctl recreate "$vmid" >/dev/null || exit 1   # back to the pinned base
run_verb rigctl destroy  "$vmid" >/dev/null || exit 1
```

`create` takes a human name and returns the **id**; every later VM verb takes the id.

`pull` and `console-dump` do not fit this helper on success — they print raw bytes and console text
rather than an envelope. Handle those two separately.

## Things worth telling an agent explicitly

- **Most verbs print a JSON result envelope**, not bare output: check the process status, then
  branch on `.status` and `.exit_code`. Two documented exceptions — on success `pull` streams the
  guest file's raw bytes and `console-dump` prints sanitized console text; on failure either prints
  an error envelope. An agent that greps a raw envelope will eventually match its own echoed
  command instead of the result.
- **`exec` is unrestricted inside the guest.** Destroying the guest is a supported operation, not an
  accident to be avoided. That is the whole point of the rig.
- **The guest has no general internet route.** An agent that assumes `pip install` or `curl
  https://...` works will loop confusedly. Packages go through the cache; arbitrary hosts do not
  resolve.
- **Long jobs need `exec-detach`.** A synchronous `exec` has a timeout; installers and builds
  exceed it. Detach, then poll `exec-status` and collect with `exec-output` / `exec-errors`.
- **Give every VM a TTL.** The reaper is the backstop, but an agent that creates and forgets will
  fill the rig.
- **The watcher is serialised.** One operation at a time, rig-wide. If several agents share a rig
  they queue behind each other, and long operations block short ones.

## What an agent cannot do, by design

It cannot build goldens — that is the operator's BUILD plane. It cannot mutate another account's
VMs or run guest-content verbs against them, **but `list`, `status`, `inspect` and `wait` are
rig-global by design**. Result payloads are owner-private only in the default private-result mode;
under the legacy `DR_VPS_RESULT_PRIVATE=0` opt-out they are group-readable. It cannot open an egress
destination: a `drvpsvc` member can *request* one, and a root operator decides.

## One rig is one trust domain

Do not put mutually distrusting agents in `drvpsctl` and expect isolation between them. Mutations
and guest-content verbs are owner-scoped, but the rig is one confinement domain and the read verbs
are not peer-filtered. The canonical statement is in
[STATUS.md](https://github.com/shafir-info/distro-rig-vps/blob/master/STATUS.md) under "Trust
model".
