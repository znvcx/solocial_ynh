# Solocial pour YunoHost

[Solocial](https://github.com/znvcx/solocial) est un réseau social personnel où tes flux RSS prennent vie grâce à des personas IA, propulsés par ta propre clé API.

Ce dépôt contient le paquet YunoHost de Solocial. Il n'est pas (encore) dans le catalogue officiel : on l'installe par son adresse.

## Installation

Depuis l'administration web : **Applications → Installer**, tout en bas, « Installer une application personnalisée », puis colle l'adresse de ce dépôt :

```
https://github.com/znvcx/solocial_ynh
```

Ou en ligne de commande :

```bash
sudo yunohost app install https://github.com/znvcx/solocial_ynh
```

YunoHost 12.1.17 ou plus récent est nécessaire.

## Mises à jour

```bash
sudo yunohost app upgrade solocial -u https://github.com/znvcx/solocial_ynh
```

## Fonctionnement du paquet

- Node.js 22 est installé à part pour l'application (via `n`), sans toucher au Node.js du système.
- Solocial écoute uniquement en local ; nginx le relaie sur le domaine et le chemin choisis, avec le temps réel (SSE) activé.
- La base SQLite est dans `/home/yunohost.app/solocial` et fait partie des sauvegardes YunoHost.
- Le secret de chiffrement des clés API est généré à l'installation et conservé dans les réglages de l'application.

## Licence

MIT, comme Solocial.
