## Liste des utilisateurs

_[Description des différents types d'utilisateurs de l'application, par exemple :]_

* Administrateur : [Explication du métier]

* Client connecté : [Description des spécificités de cet utilisateur, de ses besoins spécifiques et de ses droits d'accès]

## EPICs

_[Chaque étudiant décrit ici un EPIC, avec les maquettes associées, pour bien comprendre globalement l'application. La liste des fonctionnalités ("User Stories") des Epic est listée. (Le détail n'est pas obligatoire dans un premier temps.)]_

## Gestion de la création et administration des tournois

### Contexte:
Donner la possibilité aux utilisateurs de créer et gérer un tournoi. Les équipes doivent avoir la possibilité d'inscrire le résultat des matchs dans l'onglet tournoi, cependant l'organisateur doit pouvoir modifier les résultats déjà inscrits. L'utilisateur doit pouvoir donner les droits d'admin de son tournoi à d'autres utilisateurs. S'il le veut, le détenteur du tournoi pourra également décider de créer un tournoi sous invitation, ouvert à tous ou limité à certains utilisateurs. Une équipe peut participer dans plusieurs tournois mais un joueur peut uniquement participer à un tournoi à la fois.

#### Création de tournoi

**formulaire de création de tournoi** : un formulaire permettant de créer un tournoi en y indiquant son nom, sa date de début, son jeu, son nombre de participants,...

**système d'administration de tournoi** : Permet de donner des droits sur le tournoi à d'autre utilisateurs afin d'être plusieurs à l'adiministration d'un tournoi.

#### administration d'un tournoi

**seeding** : le seeding d'un tournoi peut être effectué manuellement ou automatiquement basé sur les résultats des joueurs enregistrés sur le site.

**arbre de bracket** : la contruction et visualisation du bracket du tournoi est automatisé mais peut être modifié.

**match de tournoi** : les joueurs d'un match peuvent déclarer le résultat de leur match et déclarer un vainqueur.

##### Maquette :
<img src="https://cdn.discordapp.com/attachments/1204437569266393139/1212053522166579271/creation_tournoi.png?ex=65f06fce&is=65ddface&hm=fd5c7148c61af05572bc8e4951993d54901b8ea484717c31a4242d6f9b5132da&" alt="Description visuelle du formulaire de création du tournoi" width="300">
<img src="https://cdn.discordapp.com/attachments/1204437569266393139/1212053522531487805/mes_tournoi.png?ex=65f06fce&is=65ddface&hm=cf7703b601ad0ff2d2fb2a6078fe471d6fd1fd3f53294343aae2e2e60d9eaf3c&" alt="Description visuelle de la page de gestion de mes tournois" width="300">
<img src="https://cdn.discordapp.com/attachments/1204437569266393139/1212053522900721775/mon_tournoi.png?ex=65f06fce&is=65ddface&hm=fa0ff615d3893a2750594a24bcf3c90ab8a3b2518d67c1271dffc43ca1da83dc&" alt="Description visuelle de la page de gestion d'un tournoi que je posséde" width="300">

## Gestion de la création et administration des comptes

### Contexte : 
Donner la possibilité aux joueurs de créer et gérer les informations de leur compte. Le joueur doit avoir la possibilité de modifier ses informations personnelles, supprimer ainsi que visualiser les statistiques de son compte. Il doit aussi pouvoir se connecter et se déconnecter.

* Définir les informations personnelles (pseudonyme, réseaux, mail, description)
* Modifier les informations personnelles (pseudonyme, réseaux, mail, description)
* Modifier les informations de connexions (mot de passe)
* Supprimer le compte
* Pouvoir me connecter ou me déconnecter de mon compte

## Rechercher un tournoi - une équipe - un joueur

### Contexte :
Dans l'environnement de la plateforme, les utilisateurs souhaitent pouvoir accéder facilement aux informations relatives aux tournois, équipes et joueurs. Pour faciliter cette expérience, des fonctionnalités de recherche sont disponibles selon les catégories suivantes :

#### Recherche de tournois :

- **Affichage des tournois** : Sur la page d'accueil, une liste de tournois est présentée avec les détails pertinents tels que le nom, la date et le jeu associé.
- **Barre de recherche** : Une barre de recherche en haut de la page permet aux utilisateurs de trouver un tournoi spécifique en saisissant des mots-clés.
- **Filtres** : Des options de filtrage sont disponibles pour trier les tournois par jeu, date, région, etc.
##### Maquette :
<img src="https://cdn.discordapp.com/attachments/1204437569266393139/1212055614633545829/Page_Tournois.png?ex=65f071c1&is=65ddfcc1&hm=e82904f41dca5040024ba18061be3d2ff4763ad4e29f727923e141ae7e8e3e82&" alt="Description visuelle de la page de recherche de tournois" width="300">

#### Recherche d'équipes :

- **Affichage des équipes** : Sur la page dédiée aux équipes, les utilisateurs peuvent consulter une liste d'équipes avec des informations telles que le nom, la photo de profil et les jeux de prédilection.
- **Barre de recherche** : Une barre de recherche dédiée aux équipes permet aux utilisateurs de rechercher une équipe par son nom ou d'autres critères.
- **Filtres** : Des filtres sont disponibles pour affiner la recherche d'équipes en fonction de critères tels que le jeu, le niveau de compétition, etc.
##### Maquette :
<img src="https://cdn.discordapp.com/attachments/1204437569266393139/1212053052572311604/Page_Equipes.png?ex=65f06f5e&is=65ddfa5e&hm=0a628e36ff4864439548762347b61f6a18c951189e6256a3e9b6703601e5666e&" alt="Description visuelle de la page de recherche d'équipes" width="300">

#### Recherche de joueurs :

- **Affichage des joueurs** : Sur la page des joueurs, une liste de profils de joueurs est présentée avec des détails comme le pseudonyme, la photo de profil et les jeux préférés.
- **Barre de recherche** : Une barre de recherche spécifique aux joueurs permet aux utilisateurs de rechercher un joueur par son pseudonyme ou d'autres critères.
- **Filtres** : Des options de filtrage sont disponibles pour affiner la recherche de joueurs en fonction de critères tels que le jeu, le niveau de compétence, etc.
##### Maquette :
<img src="https://cdn.discordapp.com/attachments/1204437569266393139/1212053564663398400/Page_Joueurs.png?ex=65f06fd8&is=65ddfad8&hm=d9e7745315ab29d9558b9bbd1dc80af1df845de8be39bffe622342be707980c3&" alt="Description visuelle de la page de recherche de joeurs" width="300">

## Administration et gestion des équipes

### Contexte : 
Dans le cadre d'un utilisateur, j'aimerais pouvoir créer et gérer mon équipe. Depuis la page d'une équipe que je possède, j'aimerais pouvoir modifier les informations de l'équipe telles que le nom, la photo de profil, les jeux de prédilection, mais aussi la possibilité de gérer les membres, ainsi que la possibilité d'inviter des joueurs à rejoindre mon équipe. Une équipe pourra théoriquement accueillir un nombre illimité de joueurs qui constitueront un ensemble de joueurs disponibles à inscrire dans les tournois.

- Création de l'équipe, on y renseigne les informations de l'équipe.
- Inscription à une équipe, si on n'y a pas été invité, on peut demander à rejoindre une équipe via un bouton sur la page de l'équipe.
- Statistiques de l'équipe, sur la page de l'équipe, on pourra y trouver des statistiques liées aux résultats de l'équipe sur les tournois auxquels elle a participé.
- Page d'équipe, partie visible pour un utilisateur.

#### Maquette :

<img src="https://cdn.discordapp.com/attachments/1204437569266393139/1212039304130601011/Team_profile.png?ex=65f06290&is=65dded90&hm=21c4632afcb3191caa46330057c82be44d5027998529cc5f77b6896f360ddf64" alt="Description visuelle de la page de gestion d'une équipe" width="300">

## Visualiser le profil d'un joueur

- Le profil d'un joueur contient les informations du joueur (pseudonyme, réseaux, mail, description)
- Possibilité de "suivre" un joueur

## Visualiser les tournois ouverts ou fermés

- La page d'un tournoi contient l'arbre en cours du tournoi (nom de l'équipe, nombre de BO gagnés)
- La page comprend un bouton d'inscription

## Fonctionnalités Admin

### Contexte :
Les admins ont la capacité et la grande responsabilité de pouvoir gérer et régler les conflits grâce à leur permission plus élevée. Ils peuvent entre autres bannir des joueurs, supprimer un tournoi/équipe en cas de débordement. Un grand pouvoir implique de grandes responsabilités.

- Pouvoir modifier le profil d'autres utilisateurs
- Pouvoir modifier le profil de différentes équipes
- Pouvoir modifier les données d'un tournoi
- Pouvoir certifier une équipe/joueur

## User Stories

_Mettre ici le lien vers le logiciel que vous utilisez pour définir votre backlog, ou décrire directement les US ici si c'est votre choix._
_Au fur et à mesure de l'avancement du projet, vous compléterez les User Stories. Il est attendu un soin tout particulier pour la description des US personnelles. Le nom de l'auteur de l'US est clairement indiqué dans le backlog._

[GitHub Project Board](https://github.com/users/Bistouflere/projects/3/views/1)

Pour rappel, une US analysée comporte :
- un **nom correct** (Le titre est sous forme "en tant que …, je souhaite… afin de…")
- un **code unique**, il faut pouvoir les **TRIER PAR ORDRE DE PRIORITE** toutes les US du projet, chacune avec un code, numéro ou nom unique, permettant d'ordonner.
- la **valeur** pour le client
- une **description textuelle** claire et complète, accompagnée de maquettes, définissant précisément la US, notamment son début et sa fin.
- les US sont **bien découpées**. Une US devrait porter sur un ajout fonctionnel utile au client. Idéalement, une US devrait pouvoir être implémentée en une journée.
- la **référence** aux autres US liées, à faire avant ou après, est indiquée pour bien comprendre le contexte
- les **critères d'acceptation** clairs et complets, sous forme de scénario (

voire de checklist), permettant de définir précisément si une US est bien implémentée, complètement (attention aux cas d'erreurs également)

Fournir également avant d'implémenter :
- une découpe en **tâches techniques** avec les infos nécessaires à l'implémentation, notamment les dépendances techniques de la US : prérequis, endpoints API, tables de la DB, librairies utilisées, 
- la **complexité/durée** estimée, pour aider à planifier le développement et pour comparer par la suite avec l'effort réellement apporté