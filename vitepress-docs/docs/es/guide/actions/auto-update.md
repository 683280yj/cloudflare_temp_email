# Cómo configurar la actualización automática para la implementación en GitHub Actions {#how-to-configure-auto-update-for-github-actions-deployment}

::: warning Atención
Si encuentra algún problema, por favor reportelo a través de `GitHub Issues`. Gracias.
La actualización automática no ejecutará archivos SQL para la base de datos D1. Cuando el esquema de la base de datos cambie, será necesario ejecutarlo manualmente.
:::

1. Abre la página `Actions` del repositorio, busca `Upstream Sync` y haz clic en `enable workflow` para activar el `workflow`.
2. Genere una clave SSH dedicada con `ssh-keygen -t ed25519 -N "" -f upstream-sync-key`. Añada `upstream-sync-key.pub` en `Settings → Deploy keys` de su fork y active **Allow write access**.
3. Guarde el contenido de la clave privada `upstream-sync-key` como secreto de Actions `UPSTREAM_SYNC_DEPLOY_KEY` en `Settings → Secrets and variables → Actions`. No incluya la clave privada en el repositorio. La clave solo puede escribir en este fork.
4. Puede personalizar el intervalo de actualización modificando la configuración `schedule` en `Upstream Sync`, consulte [expresiones cron](https://crontab.guru/).

Si usas `Sync fork` en GitHub, ejecuta manualmente los flujos de despliegue del backend y del frontend que uses.
