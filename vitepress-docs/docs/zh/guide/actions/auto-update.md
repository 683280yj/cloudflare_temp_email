# Github Actions 部署如何配置自动更新

::: warning 注意
有问题请通过 `Github Issues` 反馈，感谢。
自动更新不会执行 D1 数据库的 sql 文件，当数据库 schema 变动时，需要手动执行。
:::

1. 打开仓库的 `Actions` 页面，找到 `Upstream Sync`，点击 `enable workflow` 启用 `workflow`
2. 运行 `ssh-keygen -t ed25519 -N "" -f upstream-sync-key` 生成专用 SSH 密钥。在 Fork 仓库的 `Settings → Deploy keys` 中添加 `upstream-sync-key.pub`，并启用 **Allow write access**。
3. 将私钥文件 `upstream-sync-key` 的内容保存为 Actions 仓库密钥 `UPSTREAM_SYNC_DEPLOY_KEY`（`Settings → Secrets and variables → Actions`）。不要将私钥提交到仓库。该密钥仅能写入此 Fork，可自动同步上游 workflow 变更。
4. 修改 `Upstream Sync` 的 `schedule` 配置可自定义更新间隔，参考 [cron 表达式](https://crontab.guru/)

如果在 GitHub 上手动点击 `Sync fork`，同步后要手动运行后端及所用的前端部署工作流。
