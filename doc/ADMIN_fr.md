### Inscriptions

Ouvre ou ferme la création de comptes depuis **Applications → Solocial → Configuration**. Les comptes existants ne sont pas concernés.

### Données et sauvegardes

La base SQLite se trouve dans `__DATA_DIR__`. Les sauvegardes YunoHost l'incluent (une copie cohérente est prise sans arrêter le service). Le secret qui chiffre les clés API des utilisateurs est conservé dans les réglages de l'application et suit les sauvegardes : restaurer une base sans lui rendrait les clés enregistrées illisibles.

### Journaux

```bash
journalctl -u __APP__ -n 100
```
