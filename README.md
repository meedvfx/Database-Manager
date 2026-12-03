# Database Manager

Une interface web légère pour explorer et gérer une base de données MySQL depuis votre navigateur. Database Manager propose un tableau de bord, un explorateur de tables et une console SQL, avec une interface simple à lancer en local.

[![Licence MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Node.js 18+](https://img.shields.io/badge/Node.js-18%2B-339933?logo=node.js&logoColor=white)](https://nodejs.org/)
[![MySQL](https://img.shields.io/badge/MySQL-compatible-4479A1?logo=mysql&logoColor=white)](https://www.mysql.com/)

## Fonctionnalités

- **Tableau de bord** : nombre de tables, taille totale et moyenne, index, clés primaires et étrangères, et graphique des dix tables les plus volumineuses.
- **Explorateur de tables** : consultez les colonnes, types, index et données d’une table. Les données sont affichées par pages de 50 lignes.
- **Console SQL** : exécutez des requêtes SQL et consultez les lignes renvoyées ou le nombre de lignes affectées.
- **Connexion MySQL** : renseignez les paramètres de connexion depuis la page d’accueil.

## Prérequis

- [Node.js](https://nodejs.org/) 18 ou une version ultérieure.
- Un serveur MySQL accessible depuis la machine qui exécute l’application.

## Installation et démarrage

Clonez le dépôt et installez les dépendances :

```bash
git clone https://github.com/meedvfx/Database-Manager.git
cd Database-Manager
npm install
```

Démarrez le serveur :

```bash
node server.js
```

Ouvrez ensuite [http://localhost:3000](http://localhost:3000) dans votre navigateur. Sur la page de connexion, saisissez l’hôte, le nom d’utilisateur, le mot de passe et le nom de la base de données.

## Sécurité

**Cette application est destinée à un usage local ou à un environnement de confiance. Ne l’exposez pas directement à Internet.**

Elle ne comporte actuellement ni authentification de l’application ni gestion de sessions isolées : les connexions à la base sont partagées par le serveur. La console SQL exécute les requêtes fournies avec les droits de l’utilisateur MySQL connecté. Utilisez un compte MySQL aux permissions minimales et évitez les requêtes susceptibles de modifier ou supprimer des données importantes.

## Technologies

- **Serveur** : Node.js, Express 5
- **Base de données** : MySQL via `mysql2`
- **Interface** : HTML, CSS et JavaScript

## Contribuer

Les contributions et suggestions sont les bienvenues. Pour signaler un problème ou proposer une amélioration, ouvrez une [issue](https://github.com/meedvfx/Database-Manager/issues). Pour contribuer avec du code, créez une branche, effectuez vos changements et soumettez une pull request.

## Licence

Ce projet est distribué sous licence [MIT](LICENSE).

## Auteur

Développé par [Mohamed ZAHZOUH](https://github.com/meedvfx).
