# rakazo-compose

Compose file for a self-hosted [Rakazo](https://github.com/elie222/rakazo) on [Coolify](https://coolify.io).

It is the upstream `infra/compose/docker-compose.images.yml` with **one line changed**:

```diff
-      - ${RAKAZO_DEPLOY_DIR:-/srv/rakazo}:${RAKAZO_DEPLOY_DIR:-/srv/rakazo}
+      - /srv/rakazo:/srv/rakazo
```

Coolify's compose validator rejects variables in the container path of a volume
(`the container path ${RAKAZO_DEPLOY_DIR:-/srv/rakazo} contains a variable`), which makes the
upstream file from v0.13.0 on undeployable there. The `updater` service is profile-gated
(`profiles: [updater]`) and is not started in this setup anyway.

Source tag: **v0.40.0** (identical to v0.39.0) (`infra/compose/docker-compose.images.yml`).

## Updating

1. Copy `infra/compose/docker-compose.images.yml` from the new release tag.
2. Re-apply the one-line change above.
3. Commit and push. Coolify deploys on the next trigger.
