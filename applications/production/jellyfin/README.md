# Jellyfin stack upgrades

Before committing and pushing the Jellyfin 12 and Recyclarr 9 upgrade:

- Back up Jellyfin's data and configuration, including its plugins. Jellyfin 12
  changes the database; rolling back requires a full restore. Remove installed
  repository plugins before upgrading and check compatibility before restoring
  them. After upgrading, run a full library scan.
- Back up the Recyclarr configuration and state in the `recyclarr` subpath of
  `nfs-config`. Migrate any affected configuration using the
  [v8 upgrade guide](https://recyclarr.dev/guide/upgrade-guide/v8.0/) and
  [v9 upgrade guide](https://recyclarr.dev/guide/upgrade-guide/v9.0/).
  Invalid configuration prevents the v9 server from starting.
- Create a random Recyclarr server API key of at least 32 characters in Vault's
  `kubernetes` KV store, at key `recyclarr`, property `api-key`. Do not commit
  the key. The ExternalSecret supplies it to the Recyclarr deployment.

After reconciliation, check the deployments and Recyclarr logs, and verify a
Recyclarr sync. Restart Recyclarr after rotating its API key because the key is
provided through an environment variable.

See the [Jellyfin 12.0 upgrade notes](https://github.com/jellyfin/jellyfin/releases/tag/v12.0).

## ROM and intro storage

Jellyfin mounts the NFS export `/volume1/media/roms` read-write at `/roms`.
It also mounts `/volume1/media/intros` read-write at `/intros`.

Jellyfin library definitions are persisted in the `jellyfin_/root-restored`
subpath of `nfs-config`.
