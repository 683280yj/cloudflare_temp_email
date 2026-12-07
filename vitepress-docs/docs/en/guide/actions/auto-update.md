# How to Configure Auto-Update for GitHub Actions Deployment

::: warning Notice
If you encounter any issues, please report them via `GitHub Issues`. Thank you.
Auto-update will not execute SQL files for the D1 database. When the database schema changes, you need to execute them manually.
:::

1. Open the `Actions` page of the repository, find `Upstream Sync`, and click `enable workflow` to enable the `workflow`
2. Generate a dedicated SSH key with `ssh-keygen -t ed25519 -N "" -f upstream-sync-key`. In your fork, add `upstream-sync-key.pub` under `Settings → Deploy keys` with **Allow write access** enabled.
3. Add the contents of the private `upstream-sync-key` file as an Actions repository secret named `UPSTREAM_SYNC_DEPLOY_KEY` under `Settings → Secrets and variables → Actions`. Keep the private key out of the repository. The key can write only to this fork and lets upstream workflow changes sync automatically.
4. You can customize the update interval by modifying the `schedule` configuration in `Upstream Sync`, refer to [cron expressions](https://crontab.guru/)

If you use `Sync fork` on GitHub, manually run the backend and applicable frontend deployment workflows afterward.
