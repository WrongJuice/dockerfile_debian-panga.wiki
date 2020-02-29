## Pour compiler ce type de code, il convient de vous placer à la racine du dossier du projet, là où le fichier _.pro_ est localisé.
Ensuite exécuter la commande :

* `qmake fichier.pro`

Le/Les fichier(s) `Makefile` vont alors être construits.

***


## Afin de compiler il ne vous reste plus qu'à exécuter la commande :

* `make`

### Si le fichier `Makefile` sur lequel vous souhaitez vous baser ne porte pas le nom de "`Makefile`", exécutez alors :

* `make -f leNomDuMakefile`

### Si vous souhaitez récupérer le fichier issu de la compilation dans un autre répertoire que celui dans lequel se trouve le code, déplacez vous simplement dans cet autre répertoire et exécutez :

* `make -f chemin+leNomDuMakefile`

### Si vous souhaitez compiler depuis un autre répertoire, exécutez :

* `make -C chemin`

### Si vous souhaitez compiler depuis un autre répertoire en vous basant sur un `Makefile` qui ne porte pas le nom de "`Makefile`", exécutez :

* `make -C chemin -f leNomDuMakefile`
***
## Lancer le fichier compilé :
Après la compilation, un fichier du nom du projet est généré, il suffit alors de l'exécuter avec :

`./nomDuFichierGénéré`

Notez que vous pouvez toujours rendre ce fichier exécutable avec :

`chmod +x nomDuFichierGénéré`