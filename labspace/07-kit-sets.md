# One kit for the whole team

> ⏱️ ~20 min · Join Codex and the DHI mixin into one kit with one name.

A cloud sandbox takes a mixin only from a registry, not from a folder on your disk. So
first we publish the mixin. Then we join it with Codex in a **kit set**.

Go back to the `project` folder of this lab:

```bash no-run-button
cd ../../../project
```

Set your Docker Hub name and sign in:

```bash no-run-button
export DOCKERHUB_USER=your-dockerhub-username
docker login
```

## 1. Publish the mixin

```bash no-run-button
docker buildx build dhi-mixin -f dhi-mixin/dhi-mixin.yaml --platform linux/amd64,linux/arm64 -t $DOCKERHUB_USER/dhi-mixin:1.0.0 --push
```

## 2. Read the set, line by line

```bash no-run-button
cat -n dhi-codex/dhi-codex.yaml
```

| Lines | Part | What it does |
|---|---|---|
| 1 to 3 | `kind: set` | Join published kits into one kit. |
| 4 to 5 | `labels` | The name and version of the set. |
| 7 to 9 | `namespace` | A value you must give. |
| 10 to 11 | `pattern` | Which characters a name can have. |
| 12 | `buildArg` | Use it at build time. After that it is fixed. |
| 14 | `kits` | The list to join. A set has no Dockerfile. |
| 15 | `ref` | The workload: Codex, at one exact version. |
| 16 | `ref` | Your mixin, from your Docker Hub name. |
| 17 to 18 | `args` | Fix the server address, so users cannot change it. |

Three rules for sets:

- Every `ref` must be in a registry. A local folder or a Git address is refused.
- A set has no Dockerfile. Its content is the kits in the list.
- The order of the list does not matter.

## 3. Publish the set

`namespace` is the arg from line 8. You give it at build time:

```bash no-run-button
docker buildx build dhi-codex -f dhi-codex/dhi-codex.yaml --platform linux/amd64,linux/arm64 --build-arg namespace=$DOCKERHUB_USER -t $DOCKERHUB_USER/dhi-codex:1.0.0 --push
```

The build pulls both kits, checks that they fit together, and joins them. The published kit
says `kind: workload`, because the set has a workload in it. It also records the exact image
of each kit, so it does not change when a tag moves.

## 4. Look at the result

```bash no-run-button
sbx kit inspect docker.io/$DOCKERHUB_USER/dhi-codex:1.0.0
```

Look for the deny list from the mixin and the settings from Codex, now in one kit.

> A new version of the mixin does not change the set. Publish the mixin with a new tag,
> change line 16, change the version of the set, and publish the set again.

----

**Your team can use one name.** Next: run it in the cloud from one file. →
