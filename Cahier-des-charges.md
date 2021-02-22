# Wolwes Tournament Master

## Description
Wolwes Tournaments est une application web de gestion de tournois e-sportifs en ligne.  
Le but est de permettre aux organisateurs de créer un tournoi et de laisser les équipes se former par elles-mêmes.  
Il existe plusieurs rôles : organisateur, arbitre, chef d'équipe et membre d'équipe.  

## Création d'un tournoi
L'organisateur définit le jeu, le nombre d'équipes, la deadline d'inscription et les arbitres du tournoi.  

## Formation des équipes
Le chef d'équipe inscrit son équipe aux tournois auquel il souhaite participer.  
Les inscriptions sont possibles jusqu'à la deadline définie par l'organisateur.  
(Objectif secondaire) Un joueur peut aussi demander à rejoindre une équipe. Ce sera au chef d'équipe de l'accepter ou de le refuser.  

## Déroulement du tournoi
L'application crée l'arbre de tournois lorsque les arbitres démarrent celui-ci.  
Elle gère ensuite les matchs qui doivent se jouer en fonction des scores renseignés par les arbitres. Si l'arbre n'est pas complet (en cas de nombre d'équipes impair), l'équipe qui n'a pas d'adversaire passe le premier tour.  
Les arbitres veillent également à ce que les joueurs ne trichent pas, et peuvent disqualifier une équipe si nécessaire.  
Une équipe disqualifiée perd automatiquement le match actuel et les suivants si elle est en finale. Elle est automatiquement dernière du classement.  

## Type de tournois
Élimination directe puis BO (best of) 3 en finale.  

# Rôles
Il existe plusieurs rôles :
* Organisateur
* Arbitre
* Chef d'équipe
* Membre d'équipe  

Ils sont fixes dans la première version, c'est-à-dire qu'un utilisateur aura le même rôle pour tous les tournois auxquels il participe.
(Objectif secondaire) Les rôles sont dynamiques mais doivent respecter les contraintes (voir [Contraintes (Objectifs secondaires)](#contraintes-secondaires)).

## Organisateur
* Crée un tournoi
* Assigne les arbitres
* Définit le nombre d'équipes max dans un tournoi
* Définit le jeu

## Arbitre
* Entre les scores en fin de match
* Disqualification en cas de triche
* (Objectif secondaire) : avertissement voir disqualification si une équipe fait plusieurs comportements antisportifs de suite
* Il peut y avoir plusieurs arbitres par tournois

## Chef d'équipe
* Gère les membres de son équipe (ajouter / supprimer)
* Inscrit son équipe aux tournois

## Membre d'équipe
* Accepte ou non de rejoindre une équipe
* Peut quitter une équipe

# Contraintes
Un organisateur ne peut pas faire partie d'une équipe

# Contraintes (Objectifs secondaires) <a name="contraintes-secondaires"></a>
Un chef d'équipe peut appartenir à plusieurs équipes, mais pas dans un même tournoi
Un membre d'équipe peut appartenir à plusieurs équipes, mais pas dans un même tournoi
Un arbitre peut appartenir à plusieurs équipes, mais pas dans les tournois qu'il arbitre

# Relation N:M
Une équipe peut participer à plusieurs tournois et un tournoi contient plusieurs équipes