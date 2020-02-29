## Lister les images :

`docker image ls`
## Lister les conteneurs :

`docker container ls -a` OU `docker ps -a`
## Supprimer une image :

`docker image rm nomImage/idImage`
## Supprimer un conteneur :

`docker container stop nomConteneur/idConteneur` (si il n'est pas déjà arrêté)

puis

`docker container rm nomConteneur/idConteneur`