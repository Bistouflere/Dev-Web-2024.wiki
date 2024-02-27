# Résumé coaching 2b 
```diff
+ Les utilisateurs de l'application sont identifiés et présentés dans le Wiki dans le backlog, éventuellement en utilisant des personas. 
+ Les EPIC(regroupement logique de fonctionnalités) sont définies et décrites pour le projet, un EPIC par étudiant. 
+ Les User stories des EPIC sont listées (pas encore le détail). 
+ Les EPICS s'accompagnent de maquettes pour comprendre l'application visée.
+ Le groupe a défini où il rédigera son Backlog, soit la liste des user stories. Si c'est dans un outil en dehors du wiki, il donne le lien.
```

# 1. Liste des utilisateurs

_[La descriptions des différents types d'utilisateurs de l'application, par exemple :
]_
* Administrateur : [Explication du métier]

* Client connecté : [Description des spécificités de cet utilisateur, de ses besoins spécifiques et de ses droits d'accès]

# 2. EPICs

_Chaque étudiant décrit ici un EPIC, avec les maquettes associées, pour bien comprendre globalement l'application. La liste des fonctionnalités ("User Stories) des Epic est listée. (Le détail n'est pas obligatoire dans un premier temps.)

## Gestion de la création et administration des tournois
### contexte:
Donner la possibilité aux utilisateurs de créer et gérer un tournoi. Les équipes doivent avoir la possibilité d'inscrire le résultat des matchs dans l'onglet tournoi, cependant l'organisateur doit pouvoir modifier les résultats deja inscrit. L'utilisateur doit pouvoir donner les droits d'admin de son tournoi à d'autre utilisateurs. Si il le veut, le détenteur du tournoi pourra également décidé de créer un tournoi sous invitation, ouvert à tous ou limité à certain utilisateurs. Une équipe peut participer dans plusieurs tournois mais un joueur peut uniquement participer à un tournoi à la fois

- Création d'un tournoi avec le nombre de participant, le format compétitif,...
- Gestion des droits d'accès utilisateur et admin d'un tournoi
- Système de seeding
- Construction d'arbre de bracket d'un tournoi
- Affichage d'un arbre de bracket
- Gestion d'un match dans le tournoi (déclaration vainqueur, enregistrement du score final)
- Gestion du format de tournoi (bracket, pool, ronde suisse)

## Créer mon compte
### Contexte :
- Définir les informations personnelles (pseudonyme, réseaux, mail, description)

## Rechercher un tournoi - une équipe - un joueur
- Les tournois sont affichés sur la page d'accueil
  - La page comprend une search bar
  - La page comprend des filtres
- Les recherches sur une équipe se font via l'onglet "équipe"
  - L'onglet comprend une search bar
  - L'onglet comprend des filtres
- Les recherches sur un joueur se font via l'onglet "joueur"
  - L'onglet comprend une search bar
  - L'onglet comprend des filtres

## Administration et gestion des équipes
### contexte : 
Dans le cadre d'un utilisateur, j'aimerais pouvoir créer et gérer mon équipe. Depuis la page d'une équipe que je possède, j'aimerais pouvoir modifier les informations de l'équipe telles que le nom, la photo de profil, les jeux de prédilections, mais aussi la possibilité de gérer les membres, ainsi que la possibilité d'inviter des joueurs à rejoindre mon équipe. Une équipe pourra théoriquement accueillir un nombre illimité de joueurs qui constitueront un ensemble de joueurs disponibles à inscrire dans les tournois.

- Création de l'équipe, on y renseigne les informations de l'équipe.
- Inscription à une équipe, si on n'y a pas été invité, on peut demander à rejoindre une équipe via un bouton sur la page de l'équipe.
- Statistiques de l'équipe, sur la page de l'équipe, on pourra y trouver des statistiques liées aux résultats de l'équipe sur les tournois auxquels elle 
                            a participé.
- Page d'équipe, partie visible pour un utilisateur.

### maquette :
 
<img src="https://cdn.discordapp.com/attachments/1204437569266393139/1212039304130601011/Team_profile.png?ex=65f06290&is=65dded90&hm=21c4632afcb3191caa46330057c82be44d5027998529cc5f77b6896f360ddf64" alt="Description visuelle de la page de gestion d'une équipe" width="300">

## Visualiser le profil d'un joueur
- Le profil d'un joueur contient les informations du joueur (pseudonyme, réseaux, mail, description)
- Possibilité de "suivre" un joueur

## Visualiser les tournois ouverts ou fermés
- La page d'un tournoi contient l'arbre en cours du tournoi (nom de l'équipe, nombre de BO gagnés)
- La page comprend un bouton d'inscription

## Fonctionnalités Admin
### Contexte :
Les admins ont la capacité et la grande responsabitlité de pouvoir gérer et régler les conflits grâce a leur permissions plus élevée. Ils peuvent entre autre bannir des joueurs, supprimer un tournoi/équipe si débordement. Un grand pouvoir implique de grandes responsabilités.
- Pouvoir modifier le profil d'autre utilisateur
- Pouvoir modifier le profil de différentes équipes
- Pouvoir modifier les données d'un tournoi
- Pouvoir certfier une équipe/joueur
# 3. User Stories

_Mettre ici le lien vers le logiciel que vous utiliser pour définir votre backlog, ou décrire directement les US ici i c'est votre choix._
_Au fur et à mesure de l'avancement di projet, vous complèterez les User Stories. Il est attendu un soin tout particulier pour la description des US personelles. Le nom de l'auteur de l'US est clairement indiqué dans le backlog._

https://github.com/users/Bistouflere/projects/3/views/1

Pour rappel, une US analysée comporte :
- un **nom correct** (Le titre est sous forme "en tant que …, je souhaite… afin de…")
- un **code unique**, il faut pouvoir les **TRIER PAR ORDRE DE PRIORITE** toutes les US du projet, chacune avec un code, numéro ou nom unique, permettant d'ordonner.
- la **valeur** pour le client
- une **description textuelle** claire et complète, accompagnée de maquettes, définissant précisément la US, notamment son début et sa fin.
- les US sont **bien découpées**. Une US devrait porter sur un ajout fonctionnel utile au client. Idéalement une US devrait pouvoir être implémentée en une journée.
- la **référence** aux autres US liées, à faire avant ou après, est indiquée pour bien comprendre le contexte
- les **critères d'acceptation** clairs et complets, sous forme de scénario (voire de checklist), permettant de définir précisément si une US est bien implémentée, complètement (attention aux cas d'erreurs également)

Fournir également avant d'implémenter : 
- une découpe en **tâches techniques** avec les infos nécessaires à l'implémentation, notamment les dépendances techniques de la US : prérequis, endpoints API, tables de la DB, librairies utilisées, 
- la **complexité/durée** estimée, pour aider à planifier le développement et pour comparer par la suite avec l'effort réellement apporté