# Tools Wille

Wille est un outil de commande permettant de déployer facilement de la donnée sur le serveur DEV

Sur cette page vous trouverez les références pour **Wille** suivante:
- [How to launch Wille](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Tools-Wille#how-to-launch-wille)
- [Help](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Tools-Wille#help)
- [Hash](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Tools-Wille#hash)
- [Show](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Tools-Wille#show)
- [Upload](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Tools-Wille#upload)

## How to launch Wille

To use Wille, you have to go to the folder **Tools/Wille**. Vous trouverez à disposition un Makefile

Les règles du makefile:
```
make
make clean
make fclean
make re
```

Dans le cas d'une architecture particulière:
```
make build-darwin-arch
make build-linux-arch
make build-windows-arch

make clean-darwin-arch
make clean-linux-arch
make clean-windows-arch
```

## Help

Affiche une description de comment utiliser Wille

Format:
```
./wille help
```

Output

```
Help :
./<binary_name> <command>
<binary_name>: the name of the binary
<command>: show <data> | upload <data> | hash <password> | help
<data>: The name of a user defined inside the model folder. You can find the available models by doing: ls ./data
<password>: Password to hash
```



## Hash

Permet de hasher un password en sha3 512 bytes.
Cette commande est utilisé dans le cas d'un ajout d'un model dans le dossier:
- /datas/

Il est important d'insérer ces données dans les fichiers de configuration du model:
- Profile.json: valeur hashé
- Show.json: valeur non hashé


Format:
```
./wille hash $PWD
```

Description de l'input:
```
$PWD
Definition: mot de passe à hasher
Type: string
```

## Show

Permet d'afficher toutes les données d'un model se trouvant dans le dossier de celui ci.

Format:
```
./wille show $NAME
```

Description de l'input:
```
$NAME:
Definition: nom d'un model se trouvant dans le dossier /datas/
Type: string
```

Les valeurs sont affiché dans le format suivant:
```
$KEY value: $DISPONIBILITY value: $VALUE
```

L'input change en fonction d'une variable:
- correcte
- incorrecte.

Dans le cas d'une valeur **correcte**:
```
$KEY: bleu
$DISPONIBILITY: vert
$VALUE: bleu
```

Dans le cas d'une valeur **incorrecte**:
```
$KEY: bleu
$DISPONIBILITY: rouge
```


## Upload

Permet d'uploader un model sur la base de donnée de DEV.

Format:
```
./wille upload $NAME
```

Description de l'input:
```
$NAME:
Definition: nom d'un model se trouvant dans le dossier /datas/
Type: string
```

Dans le cas d'une donnée **incorrecte** car déjà posté sur le serveur, l'outil affichera un message d'erreur:
```
Error:  Data already exist inside the server
```

