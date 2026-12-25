# Read the DHI mixin, line by line

> ⏱️ ~15 min · You set a policy and added an MCP server by hand. This kit does the same
> work from one YAML file.

This lab has a short copy of the DHI mixin, without the long comments, so the line numbers
stay easy to follow. Go to the `project` folder of this lab. If you followed the last
lesson, you are three folders deep in the demo repo:

```bash no-run-button
cd ../../../project
pwd
```

The path should end in `/project`. If it does not, open a new terminal tab and run
`cd project`.

```bash no-run-button
cat -n dhi-mixin/dhi-mixin.yaml
```

## Line by line

| Lines | Part | What it does |
|---|---|---|
| 1 to 3 | `same start` | The same three lines as in 201. |
| 4 to 6 | `labels` | The name, the author and what it does. |
| 7 | `sourceUrl` | Where people can read the source. |
| 8 | `version` | Used when there is no image tag. |
| 9 | `licenses` | A list of standard license names. |
| 11 to 12 | `mcpUrl` | The name of the value. |
| 13 | `default` | Used when nobody sets it. |
| 14 | `pattern` | Must be https and must be on dhi.io. |
| 15 | `description` | Help text for the user. |
| 16 | `env` | Set it as DHI_MCP_URL inside the sandbox. |
| 18 to 21 | `network-policy` | Rules for when the agent is working. |
| 22 to 23 | `allow` | The kit opens only dhi.io. |
| 24 | `deny` | Sites that stay closed, even if another kit opens them. |
| 25 to 30 | `the list` | Each site and its subdomains. Text that starts with * needs quotes in YAML. |
| 32 to 34 | `optional` | If the secret is missing, skip this part and go on. |
| 35 to 37 | `service, phase` | The secret name, used while the agent works. |
| 38 to 39 | `apiKey, inject` | There is no name line, so the sandbox gets no variable at all. |
| 40 to 42 | `domain to format` | Only for dhi.io. Send the value as it is, in this header. |
| 56 to 58 | `startup` | Runs every time the sandbox starts. |
| 59 to 60 | `command` | If Codex is not here, stop without an error. |
| 61 | `mcp add` | Add the DHI server. \|\| true means: go on if it is already there. |
| 62 to 63 | `user, env` | Run as the agent user. Pass in DHI_MCP_URL. |
| 64 | `description` | The label in the startup log. |
| 65 to 66 | `path` | The full path of the file to write. |
| 67 | `mode` | The owner can edit it. Others can read it. |
| 68 to 69 | `overwrite` | false keeps your own changes. |
| 70 to 72 | `content` | kit.args.mcpUrl is replaced by the real address. |
| 74 to 76 | `agent-context` | Tell the agent to choose DHI images. |

Lines 44 to 54 are the same as lines 32 to 42, for the access token in place of the
username.

## Which step did each part replace?

| What you typed | Where it is in the kit |
|---|---|
| `--allow-network dhi.io` | Lines 22 to 23 |
| `sbx policy deny network ...` | Lines 24 to 30 |
| `codex mcp add dhi ...` | Lines 56 to 64 |
| The instructions in `AGENTS.md` | Lines 74 to 76 |

## Check it

```bash no-run-button
docker buildx build -f dhi-mixin/dhi-mixin.yaml -t dhi-mixin:dev dhi-mixin/
```

Now break one rule on purpose. In line 23, change `dhi.io` to `example.com` and build
again. The build stops, because lines 40 and 52 send a secret to `dhi.io`, and that site
is no longer in the allow list. Put `dhi.io` back.

----

**You can read a real kit.** Next: run it from one file. →
