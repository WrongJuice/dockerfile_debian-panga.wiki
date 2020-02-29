# Comment gérer le conteneur (lancer et quitter)

## 1. Lancer le conteneur
Une fois **Docker lancé**, exécutez la commande suivante pour démarrer le conteneur :

`docker container start panga`

## 2. Lancer un shell du conteneur
Lorsque le conteneur est démarré, vous pouvez alors "vous placer dedans", pour avoir le shell **zsh** (avec _oh my zsh_ installé) lancez la commande suivante :

`docker exec -it panga zsh`

### Si vous souhaitez à tout prix un shell bash classique

`docker exec -it panga bash`

***
## 3. Quitter le bash
Pour cela, il vous suffit d'exécuter cette commande :

`exit`

## 4. Stopper le conteneur
Pour cela, il vous suffit d'exécuter cette commande :

`docker container stop panga`

