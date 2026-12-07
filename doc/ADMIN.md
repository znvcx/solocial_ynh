### Registrations

Open or close account creation from **Applications → Solocial → Configuration**. Existing accounts are not affected.

### Data and backups

The SQLite database lives in `__DATA_DIR__`. YunoHost backups include it (a consistent copy is taken without stopping the service). The encryption secret for users' API keys is stored in the app settings and travels with the backups: restoring a database without it would make stored keys unreadable.

### Logs

```bash
journalctl -u __APP__ -n 100
```
