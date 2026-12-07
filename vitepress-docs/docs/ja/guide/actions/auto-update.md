# GitHub Actions デプロイメントの自動更新の設定方法 {#how-to-configure-auto-update-for-github-actions-deployment}

::: warning 注意
何か問題が発生した場合は、`GitHub Issues`を通じて報告してください。ありがとうございます。
自動更新ではD1データベースのSQLファイルは実行されません。データベースのスキーマが変更された場合は、手動で実行する必要があります。
:::

1. リポジトリの`Actions`ページを開き、`Upstream Sync`を探し、`enable workflow`をクリックして`workflow`を有効にします。
2. `ssh-keygen -t ed25519 -N "" -f upstream-sync-key` で専用の SSH 鍵を作成します。フォークの `Settings → Deploy keys` に `upstream-sync-key.pub` を追加し、**Allow write access** を有効にします。
3. 秘密鍵 `upstream-sync-key` の内容を `Settings → Secrets and variables → Actions` に `UPSTREAM_SYNC_DEPLOY_KEY` というリポジトリシークレットとして登録します。秘密鍵をコミットしないでください。この鍵はこのフォークにのみ書き込み可能です。
4. `Upstream Sync`の`schedule`設定を変更することで、更新間隔をカスタマイズできます。[cron expressions](https://crontab.guru/)を参照してください。

GitHub の `Sync fork` で手動同期した場合は、バックエンドと利用中のフロントエンドのデプロイワークフローを手動で実行します。
