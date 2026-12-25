# Run it in the cloud from one file

> ⏱️ ~15 min · One `sbxenv.yaml`, one command, one cloud sandbox.

> `sbx env` is still experimental. The commands and the file format can change.

## 1. Read the file, line by line

```bash no-run-button
cat -n cloud/sbxenv.yaml
```

| Lines | Part | What it does |
|---|---|---|
| 1 to 3 | `version, name, agent` | agent is the last part of the kit name: dhi-codex. |
| 4 to 7 | `args` | Ask for your Docker Hub name. |
| 8 to 9 | `kits` | The set you published. Note env.args here, not kit.args. |
| 10 to 12 | `sandboxOptions` | 1 CPU and 2 GB, the micro size. |

Two things are missing on purpose. There is no `workspace` line and no `ports` line,
because both are for local sandboxes only.

In a kit file you write `${{ kit.args.name }}`. In an environment file you write
`${{ env.args.name }}`.

## 2. Check the key

The cloud has its own secret store, and a sandbox gets its secrets when it is created:

```bash no-run-button
sbx secret ls --cloud
```

You need an `openai` row, from lesson 2.

## 3. Preview

```bash no-run-button
sbx --cloud env plan --env-arg namespace=$DOCKERHUB_USER cloud/sbxenv.yaml
```

Nothing is created yet.

## 4. Create

> 💸 This starts a cloud sandbox, which costs money while it runs. The time limit below
> removes it after one hour if you forget.

```bash no-run-button
sbx --cloud env create --env-arg namespace=$DOCKERHUB_USER --ttl 1h --on-timeout delete cloud/sbxenv.yaml
```

Approve the plan when asked.

## 5. Check the rules and the tools

```bash no-run-button
sbx policy ls dhi-cloud --cloud
```

You should see the deny rules from the mixin. Now try a blocked site:

```bash no-run-button
sbx --cloud exec dhi-cloud curl -sSI --max-time 10 https://cgr.dev || true
```

The request should not reach the site. To see the decision, look at the log:

```bash no-run-button
sbx --cloud policy log dhi-cloud
```

And check that the DHI server is there:

```bash no-run-button
sbx --cloud exec dhi-cloud codex mcp list
```

Nobody typed `codex mcp add` this time. The startup hook in the mixin did it.

## 6. Remove it

```bash no-run-button
sbx --cloud env rm --env-arg namespace=$DOCKERHUB_USER cloud/sbxenv.yaml
```

----

**One file, and your team gets the same cloud sandbox.** Last stop: the platform, and
cleaning up. →
