# Résumé coaching 5.a
```diff
+ Les choix de conception de l'API sont expliqués sur le Wiki : Ressources exposées, choix de nommage, technologie utilisée… Les noms et conventions utilisés sont cohérents.
+ La documentation de l'API est accessible depuis le Wiki.  Elle est claire et bien organisée. 
"Pour chaque ressource, une section détaille au moins : 
* la description de la ressource
* les endpoints associés et les méthodes pour y accéder
* les éventuels paramètres disponibles
* un exemple de requête
* un exemple de réponse"
+ L'API respecte globalement les principes REST
+ Le groupe peut présenter un exemple fonctionnel de endpoint de l'API (par ex. avec curl).  Tous les étudiants peuvent en expliquer le fonctionnement.  
+ Le groupe utilise un outil adéquat dédié pour tester son API lors du développement

```
## 1. Choix de conception pour l'API

## 2. Documentation de l'API

http:://localhost:3000/api/webhooks
Ceci est une méthode post pour avoir la confirmation de la validité du login d'une personne lorsqu'elle veut se connecter.
http://localhost:3000/api/tournaments
Ceci est une méthode get ou on peut lui placer des paramètre(query & page / id). Le query fait office de barre de recherche et nous permet de trouver les tournois correspondant à ce qui est écrit dedans. Alors que l'id permet de ne chercher qu'un seul tournoi.
http://localhost:3000/api/users/
Utilise une méthode get et permet d'avoir la liste des différents users de la base de donnée. 
http://localhost:3000/api/users/count
renvoie un nombre pour pouvoir avoir une pagination de la page. Il utilise une méthode get pour faire cela.
## 3. Outils utilisés pour développer et tester l'API 