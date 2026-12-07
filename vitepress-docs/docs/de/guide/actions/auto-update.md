# Wie man die Automatische Aktualisierung für die GitHub Actions-Deployment konfiguriert {#how-to-configure-auto-update-for-github-actions-deployment}

::: warning Hinweis
Falls Sie Probleme erleben, berichten Sie bitte über diese über `GitHub Issues`. Vielen Dank.
Die automatische Aktualisierung führt keine SQL-Dateien für die D1-Datenbank aus. Wenn sich das Datenbankschema ändert, müssen Sie diese manuell ausführen.
:::

1. Öffnen Sie die `Actions`-Seite des Repositoriums, finden Sie `Upstream Sync` und klicken Sie auf `enable workflow`, um den `workflow` zu aktivieren.
2. Erstellen Sie mit `ssh-keygen -t ed25519 -N "" -f upstream-sync-key` einen eigenen SSH-Schlüssel. Fügen Sie `upstream-sync-key.pub` unter `Settings → Deploy keys` Ihres Forks hinzu und aktivieren Sie **Allow write access**.
3. Speichern Sie den Inhalt des privaten Schlüssels `upstream-sync-key` als Actions-Repository-Secret `UPSTREAM_SYNC_DEPLOY_KEY` unter `Settings → Secrets and variables → Actions`. Committen Sie den privaten Schlüssel nicht. Er kann nur in diesen Fork schreiben.
4. Sie können den Update-Intervall anpassen, indem Sie die `schedule`-Konfiguration in `Upstream Sync` ändern. Siehe [cron-Expressionen](https://crontab.guru/).

Wenn Sie `Sync fork` auf GitHub verwenden, starten Sie danach die Bereitstellungsworkflows für das Backend und das verwendete Frontend manuell.
