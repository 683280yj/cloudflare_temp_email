# Como configurar a atualização automática para a implantação do GitHub Actions {#how-to-configure-auto-update-for-github-actions-deployment}

::: warning Atenção
Se você encontrar qualquer problema, por favor relate-o através dos `GitHub Issues`. Obrigado.
A atualização automática não executará arquivos SQL para o banco de dados D1. Quando o esquema do banco de dados mudar, você precisará executá-los manualmente.
:::

1. Abra a página `Actions` do repositório, encontre `Upstream Sync` e clique em `enable workflow` para ativar o `workflow`.
2. Gere uma chave SSH dedicada com `ssh-keygen -t ed25519 -N "" -f upstream-sync-key`. Adicione `upstream-sync-key.pub` em `Settings → Deploy keys` do seu fork e ative **Allow write access**.
3. Salve o conteúdo da chave privada `upstream-sync-key` como segredo do Actions chamado `UPSTREAM_SYNC_DEPLOY_KEY` em `Settings → Secrets and variables → Actions`. Não envie a chave privada ao repositório. Ela só pode escrever neste fork.
4. Você pode personalizar o intervalo de atualização modificando a configuração `schedule` em `Upstream Sync`, consulte [expressões cron](https://crontab.guru/).

Se usar `Sync fork` no GitHub, execute manualmente os fluxos de implantação do backend e do frontend que estiver usando.
