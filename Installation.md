# Introduction :

Le but de ce projet est de grandement faciliter le travail des développeurs dans leur travail vis à vis d'un projet déjà existant spécifique.
Ce projet tournera sur un environnement Debian.
***
# Étape 1 : Installation de Docker

Pour pouvoir profiter de ce projet, vous devrez utiliser Docker.
Veuillez vous référer à la documentation officiel en fonction de votre OS :

***

* Mac OS :
[Installation de Docker pour Mac (documentation officielle)](https://docs.docker.com/docker-for-mac/install/)
***
* Windows :
[Installation de Docker pour Windows (documentation officielle)](https://docs.docker.com/docker-for-windows/install/)
***
* Cent OS :
[Installation de Docker pour Cent OS (documentation officielle)](https://docs.docker.com/install/linux/docker-ce/centos/)
***
* Debian :
[Installation de Docker pour Debian (documentation officielle)](https://docs.docker.com/install/linux/docker-ce/debian/)
***
* Fedora :
[Installation de Docker pour Fedora (documentation officielle)](https://docs.docker.com/install/linux/docker-ce/fedora/)
***
* Ubuntu :
[Installation de Docker pour Ubuntu (documentation officielle)](https://docs.docker.com/install/linux/docker-ce/ubuntu/)
***
# Étape 2 : Compilation de l'image

Tout d'abord, il faut récupérer le fichier **`Dockerfile`** [ici](https://github.com/WrongJuice/dockerfile_debian-panga/archive/master.zip).
Ensuite, il faut ouvrir un terminal et se placer à dans le répertoire où le fichier est stocké (le fichier ne doit pas être renommé et doit impérativement s'appeler `Dockerfile`, il est recommandé de placer ce fichier dans un répertoire vide).

Enfin, il faut exécuter la commande suivante :

`docker build -t debian-panga .`

où `debian-panga` sera le nom de l'image compilée.

# Étape 3 : Lancement du premier conteneur

Maintenant que l'image est compilée, il faut exécuter un conteneur associé à cette image, pour se faire il suffit de lancer la commande suivante :

`docker run -v '{chemin du répertoire partagé}:/home/' -it --name panga debian-panga`

où `{chemin du répertoire partagé}` sera un répertoire partagé entre votre machine et le futur conteneur qui sera en fait la racine de `/home/` pour celui-ci (il contiendra tous les projets).
**Ne fermez pas/quittez pas le conteneur pour la prochaine étape.**

# Étape 3 : Finalisation de l'installation (**impératif**)

Il faut tout d'abord récupérer toutes les ressources [ici](https://github.com/WrongJuice/ressources_debian-panga).

Placez le fichier `Panga.zip` et `install.sh` dans le dossier `{chemin du répertoire partagé}`.
Puis dans le terminal associé au conteneur lancé dans l'étape précédente, exécutez la commande suivante :

`/home/install.sh`

Cela va compiler les librairies nécessaires pour l'existant, traiter les ressources du fichier _.zip_ et effectuer quelques ajustements.