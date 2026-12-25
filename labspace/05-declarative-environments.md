# Declarative, reproducible environments

> ⏱️ ~10 min · Everything you did by hand in lessons 2–4, in one file a teammate
> can run.

Lessons 2–4 brought up a sandbox, set a policy, denied registries, and wired in
an MCP server — all imperatively, one command at a time. That's `launch.sh`.
It works, but it's a script to maintain and it drifts.

The declarative version pairs a **201-style kit** — the DHI mixin, which carries
the `dhi.io` allow, the competitor deny, and the MCP startup hook — with an
**`sbxenv.yaml`** that names the workload, composes the mixin, and provisions the
secrets:

Go back to the demo repo, which has the full version of the kit you just read:

```bash no-run-button
cd ../docker-cloud-sandboxes-demo/agent-cli/codex-dhi
```

```bash no-run-button
cat dhi-mixin/dhi-mixin.yaml
```

```bash no-run-button
grep -v '^\s*#' dhi-mixin/sbxenv.yaml | grep -v '^$'
```

> **This file is for a local sandbox.** It mounts the project (`workspace: .`) and uses the
> kit from a folder. A cloud sandbox can do neither. In lesson 9 you write a file for the
> cloud and run it with `sbx --cloud env`.

```mermaid
flowchart LR
  ENV["📄 sbxenv.yaml"] --> RUN{{"sbx env run"}}
  KIT["🧰 DHI mixin kit<br/>allow + deny + MCP hook"] --> RUN
  SEC["🔑 openai + github secrets"] --> RUN
  RUN --> BOX["📦 sandbox<br/>identical, every time"]
```

## 1. Preview the plan

The file reads your keys from the shell, so export them first:

```bash no-run-button no-test
export OPENAI_API_KEY=sk-...           # your OpenAI key
export GITHUB_TOKEN=$(gh auth token)   # or a GitHub token
```

`plan` shows what *would* happen, changing nothing. The file lives in
`dhi-mixin/`, so pass that directory:

```bash no-run-button
sbx env plan dhi-mixin
```

## 2. Reproduce the whole setup from one file

```bash no-run-button
sbx env run dhi-mixin
```

Approve when asked. One command provisions the secrets, composes Codex + the DHI
mixin, and creates the box — the agent credential, the `dhi.io` allow, the
competitor deny, and the MCP server, all from the file. No `launch.sh`, no drift.
Detach (**Ctrl+\\**) or switch to **Terminal 2** and check the kit's rules landed:

```bash no-run-button
sbx policy ls codex-dhi-demo
```

> The imperative script (`launch.sh`) and the declarative kit + `sbxenv.yaml` are
> two routes to the same box. Scripts are great for a quick demo; the kit + env
> file is what you hand a team.

----

**Reproducible, shareable, versionable.** Next: what changes when the same kit runs in
the cloud. →
