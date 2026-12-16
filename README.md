# Atelier_cybersec_Lillah — NinjaOS (Tempête de Glace)

Atelier interactif de sensibilisation à la cybersécurité prenant la forme d'un faux système d'exploitation (**NinjaOS**) sur le thème de l'Académie de Konoha.

À la suite d'une tempête de glace, les serveurs de l'école sont hors ligne. Le joueur incarne l'enquêteur sur la session de **`kakashi07`** afin de retrouver son mot de passe administrateur et relancer le réseau.

Accessible directement ici : [vim-mosfet.github.io/Atelier_cybersec_Lillah/](https://vim-mosfet.github.io/Atelier_cybersec_Lillah/)

## Fonctionnalités

- **Bureau interactif (`NinjaOS`)** : fenêtres déplaçables (souris et tactile), réduction/fermeture, menu Démarrer, barre des tâches, horloge et effets sonores via Web Audio API.
- **Instructions** : rappel de l'objectif et des règles de création de mot de passe de l'école.
- **NinjaMail** : consultation de messages contenant des indices contextuels.
- **Notes de `kakashi07`** : bloc-notes protégé par un code PIN à 4 chiffres.
- **Galerie** : album photo protégé par une question secrète avec affichage agrandi.
- **État Serveurs** : visualisation de l'état des serveurs (`SRV-01` à `SRV-03`) et des journaux système.
- **Ninja Réseau** : formulaire d'authentification avec retour visuel sur les critères de sécurité et rétablissement complet de l'environnement en cas de réussite.

## Structure du dépôt

index.html : application complète (structure HTML, styles, logique d'enquête et interface).

## Déploiement / Hébergement (ex. GitHub Pages)

1. Place le fichier HTML à la racine du dépôt et renomme-le en `index.html` (ou ouvre-le directement dans un navigateur).
2. Active **GitHub Pages** dans les paramètres du dépôt (`Settings` > `Pages`) sur la branche et le dossier choisis.

> Note : l'application utilise Tailwind CSS via CDN, Google Fonts et des images hébergées à distance ; un accès internet est donc nécessaire pour un affichage complet. Les codes et mots de passe de l'atelier sont gérés côté client dans le script.
