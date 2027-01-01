# headplane chart

Headplane with headscale as a sidecar, in integrated mode.

## Where the configuration lives

From 0.1.10 the headscale configuration is **declarative**. The `headscale-config`
ConfigMap is the single source of truth and is mounted read-only:

| Path | Volume | Written by |
| --- | --- | --- |
| `/etc/headscale-config/config.yaml` | ConfigMap `headscale-config`, read-only | Helm values only |
| `/etc/headscale/` | PVC (`headscale.persistence.pvc.name`) | headscale: database, `noise_private.key`, DERP key, unix socket |
| `/etc/headscale/extra_records.json` | same PVC, writable | you, by hand, with Headplane 0.8.x (see below) |

headscale is pointed at the ConfigMap through `HEADSCALE_CONFIG`, so nothing in
the cluster can edit its configuration and drift away from git.

Because the file is read-only, Headplane detects it and renders the DNS
settings as read-only rather than accepting edits it could not persist.

Extra DNS records live in their own file on the writable volume, which headscale
watches and applies without a restart. Headplane 0.8.x still disables them in
its UI along with the rest of the DNS page, because it only checks whether the
main config is writable. Until the next Headplane minor, which checks the
records file on its own, edit `extra_records.json` on the volume directly.

### Which changes restart the pod

The StatefulSet's `checksum/configmap-headscale` annotation deliberately hashes
the configuration **without** the sections headscale reloads on its own, so:

| Changing | Effect |
| --- | --- |
| `dns.magicDns`, `dns.nameservers`, `dns.overrideLocalDns` | applied live, no restart |
| `oidc.allowedDomains`, `oidc.allowedUsers` | applied live, no restart |
| anything else, including `dns.baseDomain` | pod restarts |

`dns.baseDomain` restarts because it is baked into every node's FQDN, and
headscale refuses to change it at runtime.

Live reload needs a headscale build with `config_watch` support. Without it the
`dns` and `oidc.allowed_*` changes reach the file but are not picked up until
the next restart.

> Adding a key that headscale **cannot** reload? Put it outside the
> `includeReloadable` guards in `_helpers.tpl`, or changing it will silently do
> nothing.

## Upgrading to 0.1.14

- **Needs headscale 0.30.0-beta.1 or newer. Move the chart and
  `headscale.image.tag` in the same change, both ways.** headscale 0.30 renamed
  part of its configuration and does not start while an old name is left, so
  0.1.13 cannot run it. The other way round fails silently: an older image,
  `v0.30.0-k3k8.2` included, ignores names it does not know. It would start
  without the `oidc.allowedUsers` list, so **anyone the provider lets in could
  join** unless `oidc.allowedDomains` also limits it.

  | Rendered before | Rendered now |
  | --- | --- |
  | `derp.server.automatically_add_embedded_derp_region` | `derp.server.add_region_to_map` |
  | `derp.auto_update_enabled`, `derp.update_frequency` | `derp.refresh_interval` |
  | `disable_check_updates: true` | `check_updates: false` |
  | `database.gorm.prepare_stmt` | removed |
  | `oidc.only_start_if_oidc_is_available` | `oidc.require_provider_at_startup` |
  | `oidc.allowed_users` | `oidc.allowed_emails` |

  The names in your values stay the same.
- **Back up the database first, and go back with that backup.** headscale 0.30
  migrates it on the first start. An older image does start on the migrated
  database, but it misreads it: nodes that still wait for approval get in, and a
  permanent node that logged in again with an ephemeral key is deleted once it
  goes offline. So restore the backup together with the old image and chart.
  Nodes that joined after the backup have to log in again.
- **Check the policy with the new version before you upgrade.** The chart keeps
  it in the database, and headscale 0.30 refuses some policies that 0.29 took,
  such as a grant with `"ip": ["tcp:80,443"]`: write `"tcp:80", "tcp:443"`. It
  then stops at startup, after the migration.

  ```bash
  kubectl exec -n <ns> <pod> -c headscale -- headscale policy get > policy.hujson
  docker run --rm -i headscale/headscale:0.30.0-beta.1 check policy - < policy.hujson
  ```

  Keep that file. The first policy saved under 0.30 deletes the older ones from
  the database, and after that only the backup has them.
- **Clients older than v1.86.0 are refused.** The relay's default image moves from
  v1.80.3 to v1.104.7 for that reason. If `relay.image.tag` is set in your
  values, check it too.
- Headplane 0.8.4 works with headscale 0.30, but its Restrictions page reads the
  old name and no longer lists the allowed users. headscale still applies them.
- The pod restarts once, and headscale with it, since both run in one pod.
  **Watch the new pod take over after the sync.** Until the old one stops, the
  old headscale can read the new ConfigMap, where it finds no
  `oidc.allowed_users` list. That is normally seconds. If the sync stops half
  way, put the ConfigMap back too. Going back to 0.1.13 has no such gap: the new
  headscale refuses the old names and keeps the list it has.

## Upgrading to 0.1.13

- **Headplane moves from 0.8.3 to 0.8.4**, which fixes four permission holes.
  The first two need no role at all, only an account that can sign in:
  - Anyone could change the tags, routes and owner of their own machines
    ([GHSA-9gqw-6fr2-9c5q](https://github.com/tale/headplane/security/advisories/GHSA-9gqw-6fr2-9c5q)).
  - Everyone's auth keys were sent to anyone signed in
    ([GHSA-5pp7-gqm9-w3w9](https://github.com/tale/headplane/security/advisories/GHSA-5pp7-gqm9-w3w9)).
  - Viewers and auditors could create tagged auth keys and expire other
    people's keys
    ([GHSA-mxj8-76rx-3rw7](https://github.com/tale/headplane/security/advisories/GHSA-mxj8-76rx-3rw7)).
  - Admins and IT admins could make themselves owner
    ([GHSA-j856-qcm2-p284](https://github.com/tale/headplane/security/advisories/GHSA-j856-qcm2-p284)).

  If `headplane.image.tag` is set in your values, change it too: it overrides
  the chart's version.
- **Auditors and viewers can no longer change the tags, routes, key expiry or
  owner of their own machines.** Give anyone who needs to a role that manages
  machines, such as IT admin.
- **Expire old auth keys after upgrading.** Keys created before headscale 0.28
  were sent in full, and the upgrade does not revoke them. In
  Settings → Pre-Auth Keys, look through the active ones. headscale 0.30 lists
  them as `hskey-auth-legacy-…`; older versions show the whole key without the
  `hskey-auth-` prefix.
- Nothing in the values or the rendered configuration changes, and there is no
  database migration, so going back to 0.1.12 works, but reopens the holes.
- The pod restarts once, and headscale with it, since both run in one pod.

## Upgrading to 0.1.12

- **Headplane moves from 0.8.1 to 0.8.3**, which fixes
  [GHSA-jhh3-g853-mxjc](https://github.com/tale/headplane/security/advisories/GHSA-jhh3-g853-mxjc):
  images up to 0.8.1 trust certificate chains from the compromised eMudhra
  intermediates, so someone who can intercept Headplane's outbound traffic
  could pose as the OIDC provider. If `headplane.image.tag` is set in your
  values, change it too: it overrides the chart's version.
- Nothing in the values or the rendered configuration changes, and there is no
  database migration, so going back to 0.1.11 works.
- A machine's page now needs a role that can view machines, like the machines
  list already did.
- The pod restarts once, and headscale with it, since both run in one pod.

## Upgrading to 0.1.11

- **Headplane comes from the official image**, `ghcr.io/tale/headplane:0.8.1`.
  The fork no longer carries any application code, so there is nothing left
  to build. 0.8.x needs headscale 0.27 or newer. Its database migrates on
  first start, so going back to an older image is not supported.
- **`headscale.config.randomizeClientPort` is gone.** headscale 0.29 refuses
  to start while `randomize_client_port` is in its config, even as `false`,
  and the chart now fails the render if the value is set. Delete it from your
  values. If you used it, set `"randomizeClientPort": true` at the top level
  of the policy, but only once headscale 0.29 is running: 0.28 rejects the
  unknown field and stops loading the policy.
- **The grpc port (50443) is removed** from the Service and the container,
  along with `grpc_listen_addr` and `grpc_allow_insecure`. headscale no longer
  has a gRPC API.

headscale itself cannot skip a minor version. A database last used by 0.28
must be started once with 0.29.x before a 0.30 image will accept it, so go
0.28 → 0.29.x → 0.30.x and back up the database before each step.

## Upgrading from 0.1.9 or earlier

Before 0.1.10 an init container copied the ConfigMap to `/etc/headscale/config.yaml`
on first run only, and Headplane wrote to it directly. That copy is where your
running configuration actually lives, and it has almost certainly drifted from
your values: anything changed through the Headplane UI — split DNS entries,
search domains, OIDC allow-lists — was never written back to git.

**Reconcile before upgrading, or those changes are dropped.** The old file is
left in place rather than deleted, so a rollback to 0.1.9 picks it up again.

```bash
# Read the live configuration (the headscale image has no shell, so go through
# /proc from an ephemeral container; the pod shares its PID namespace)
PID=$(kubectl logs <pod> -n <ns> -c headplane | grep -o 'Found headscale serve (PID [0-9]*' | grep -o '[0-9]*$')
kubectl debug -n <ns> <pod> --image=busybox:latest --target=headscale \
  --container=peek --profile=sysadmin -q -- \
  sh -c "cat /proc/$PID/root/etc/headscale/config.yaml" >/dev/null
kubectl logs -n <ns> <pod> -c peek > live-config.yaml

# Diff it against what the chart would render
helm template <release> . -f your-values.yaml \
  | yq '. | select(.metadata.name == "headscale-config") | .data["config.yaml"]' > rendered.yaml
diff -u rendered.yaml live-config.yaml
```

Fold anything that exists only in `live-config.yaml` into your values, then
upgrade. `dns.extra_records` in the old file should move to the new
`extra_records.json`, which the init container seeds as `[]`.

## Note on names

The ConfigMap `headscale-config` and the PVC claim (also `headscale-config` by
default, via `headscale.persistence.pvc.name`) share a name but are different
objects. The claim name is left alone on purpose: renaming it would strand the
existing volume, and with it `noise_private.key` — losing that forces every
node to re-authenticate.
