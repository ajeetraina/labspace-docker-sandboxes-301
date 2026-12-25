# What changes in the cloud

> ⏱️ ~5 min · The YAML is the same. Some lines work differently.

| In the YAML | On your machine | In the cloud |
|---|---|---|
| network-policy hosts | Works | Works |
| methods and paths (@2) | Works | Not checked. The whole host is open. |
| network, install phase | Closes after setup | Stays open |
| credential, install phase | Ends after setup | Stays available |
| agent-skill@1 | Works | Not supported |
| lifecycle hooks and files | Works | Works |
| port@1 | Works | IPv4 TCP only |
| volume@1 | Kept after removal | Normal sandbox disk |

Source: [kit capability support](https://docs.docker.com/sandboxes/kits/author/capabilities/).

## The one to remember

In 201 the `acme-api` kit allowed only `GET` and `HEAD` on `/v1/`. In the cloud, that rule
still opens the host, but the method and the path are not checked. A `POST` is not stopped
by the kit.

So for cloud work:

- use a token that can only read, so the API itself says no;
- put hosts you never want in `deny`, because deny works in both places;
- do not count on the install phase to close a site.

## Required or optional

If a kit needs something the cloud does not have, the sandbox is not created. To let the
kit run without that part, mark the entry:

```yaml no-copy-button
  - type: com.docker.sandbox/agent-skill@1
    optional: true
    config:
      path: /usr/share/acme-skills/changelog-entry
```

The DHI mixin uses only network hosts, credentials at run time, lifecycle and agent
context. All of them work in the cloud, so we can take it there.

----

**You know what to check.** Next: join your kits into one. →
