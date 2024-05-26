# Résumé coaching 6.a
```diff
+ Le groupe a pu mettre en ligne l'application développée dans son état actuel.
+ Le groupe peut expliquer ce qu'il a dû faire pour héberger et déployer, et justifier les choix. 

+ Le groupe présente sur le wiki le choix qui a été posé pour héberger l'application web : fournisseur, configuration matérielle, prix, garantie, plateforme logicielle, …
+ Le groupe présente sur le wiki la configuration du serveur utilisée et la justifie. 
+ Les étudiants présentent sur le wiki la manière dont le code est déployé en production : moment, étapes, outils et protocoles utilisés, …  
+ Le groupe explique dans le wiki l'automatisation (CI/CD) qui aurait été mis en place.
```

## 1. Choix du serveur d'hébergement

[Présentation et justification du serveur choisi : configuration matérielle, prix, garanties fournies par le fournisseur, ...]

Nous avons choisi d'héberger notre backend et notre serveur web sur un seul et même VPS. Nous avons opté pour l'hébergeur allemand [Hetzner](https://www.hetzner.com/cloud/). Nous avons sélectionné une formule incluant 1 vCPU, 2 Go de RAM, 20 Go de stockage et 20 To de trafic sortant pour 3,98 € par mois. Avec [Hetzner](https://www.hetzner.com/cloud/), nous bénéficions d'une protection anti-DDoS, d'une disponibilité 24h/24 et 7j/7, d'un pare-feu, d'un système de sauvegardes, et bien plus encore.

## 2. Technique de déploiement

[Schéma + explication de la méthodologie de déploiement du code sur le serveur.  Quand le code est-il déployé/mis à jour?  Quelles sont les étapes?  Les outils utilisés?  Avez-vous mis de l'automatisation en place? ]

Nous n'avons pas d'automatisation pour le déploiement de notre code. Lorsque le code est prêt à être déployé, nous exécutons la commande `npm run build` dans le dossier racine du projet. Ensuite, nous nous connectons en FTP au VPS et remplaçons les fichiers présents sur le serveur.

Le front-end est servi via [NGINX](https://nginx.org/en/), ce qui permet un rafraîchissement automatique des modifications. En revanche, le backend est géré par [PM2](https://pm2.keymetrics.io/), un gestionnaire de processus Node.js. Par conséquent, après avoir mis à jour le backend, nous devons redémarrer l'instance en utilisant la commande `pm2 restart backend`.

## 3. Automatisation (CI/CD)

Nous n'avons pas de processus d'automatisation.