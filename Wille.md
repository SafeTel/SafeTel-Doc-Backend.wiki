# WILLE

Wille est un outil de commande permettant de déployer facilement de la donnée sur le serveur DEV

Sur cette page vous trouverez les références pour **Wille** suivante:
- [Architecture](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Wille#architecture)
- [Compile](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Wille#compile)
- [Usage](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Wille#usage)
- [Hash](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Wille#hash)
- [Show](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Wille#show)
- [Upload](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Wille#upload)
- [Custom](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Wille#custom)
  - [Model Architecture](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Wille#models-architecture)

---
## Architecture

Wille is simply organised this way:

The folder of Wille, name **src**, is the following:

```
/root/:
- data/      -- Where you can find the models
- dataOld/
- Makefile -- For compilation purpuse
- src/  
    |
    - main.go 
    - core/ -- Where you implement new commands
```

The folder of the models, name **data**, with a specific format are describe the following way:
```
./data/
  |
   - $ModelName
      |
       - Profile.json
       - Show.json
       - Lists/
          |
           - Blacklist.json
           - History.json
           - Whitelist.json
       - Embedded/
          |
           - Box.json

```

We will describe deepre every file in the section [Custom](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Wille#custom)


---
## Compile

To use Wille, you have to go to the folder ``tools/Wille``.

Vous trouverez à disposition un Makefile

> Les règles du makefile:
```
make
make clean
make fclean
make re
```

> Dans le cas d'une architecture particulière:
```
make build-darwin-arch
make clean-darwin-arch

make build-linux-arch
make clean-linux-arch

make build-windows-arch
make clean-windows-arch
```

---
## Usage

Affiche une description de comment utiliser Wille

> Format:
```sh
./wille --help
```

> Output:
```sh
Usage:
    ./wille [options] argument...

Options:

    --apikey  ApiKey of the developer
    ./wille --apikey <apikey>

    --show    Show the user configuration
    ./wille --show <data>

    --upload  Upload on the database the user configuration
              Need a valid apiKey to perform this action 
    ./wille --apikey <apikey> --upload <data>

    --hash    Hash a password
    ./wille --hash <password>

Arguments:

    <data> The name of a user defined inside the model folder

    <password> Plain text password

    <apikey> Plain text apikey
```

---
## Hash

Permet de hasher un password en sha3 512 bytes.
Cette commande est utilisé dans le cas d'un ajout d'un model dans le dossier:
- ``/datas/``

Il est important d'insérer ces données dans les fichiers de configuration du model:
- ``Profile.json``: valeur hashé
- ``Show.json``: valeur non hashé


> Format:
```sh
./wille --hash $PWD
```

> Description de l'input:
```
$PWD
Definition: mot de passe à hasher
Type: string
```

---
## Show

Permet d'afficher toutes les données d'un model se trouvant dans le dossier de celui ci.

> Format:
```sh
./wille --show $NAME
```

> Description de l'input:
```
$NAME:
Definition: nom d'un model se trouvant dans le dossier /datas/
Type: string
```

> Les valeurs sont affiché dans le format suivant:
```
$KEY value: $DISPONIBILITY value: $VALUE
```

L'input change en fonction d'une variable:
- **correcte**
- **incorrecte**

> Dans le cas d'une valeur **correcte**:
```
$KEY: bleu
$DISPONIBILITY: vert
$VALUE: bleu
```

> Dans le cas d'une valeur **incorrecte**:
```
$KEY: bleu
$DISPONIBILITY: rouge
```

---
## Upload

Permet d'uploader un model sur la base de donnée de DEV.

> Format:
```sh
./wille --upload $NAME
```

> Description de l'input:
```
$NAME:
Definition: nom d'un model se trouvant dans le dossier /datas/
Type: string
```

Dans le cas d'une donnée **incorrecte** car déjà posté sur le serveur, l'outil affichera un message d'erreur:
```sh
Error:  Data already exist inside the server
```


---
## Custom

You can add custom user to upload by Wille following a specific architecture

### Models Architecture

The folder of the models, name **data**, with a specific format as followed:
```
./data/
  |
   - $ModelName
      |
       - Profile.json
       - Show.json
       - Lists/
          |
           - Blacklist.json
           - History.json
           - Whitelist.json
       - Embedded/
          |
           - Box.json

```

Each file implement a specific architecture:

#### Show.json File

```JSON
{
    "infos": "This is the show json file for $RVmodelName",
    "password": "$RVpassword"
}
```

> Description des Right Values:
```
RVpassword:
Definition: Password for the user authentification.
Type: string

RVmodelName:
Definition: The name of a model folder.
Type: string
```

> Example:
```JSON
{
    "infos": "This is the show json file for Amane",
    "password": "password"
}
```

#### Profile.json File

> Fromat:
```JSON
{
    "email": "$RVemail",
    "userName": "$RVusername",
    "password": "$RVhashedPassword",
    "customerInfos": {
        "firstName": "$RVfirstName",
        "lastName": "$RVlastName",
        "phoneNumber": "$RVphoneNumber"
    },
    "localization": {
        "country": "$RVcountry",
        "region": "$RVregion",
        "address": "$RVadress"
    },
    "Administrative": {
        "passwordlost": $RVpasswordlost
    },
    "guid": "$RVguid",
    "role": "$RVrole"
}
```

> Description des Right Values:
```
RVemail:
Definition: Email of the user to register.
Type: string

RVusername:
Definition: Username of the user to register.
Type: string

RVhashedPassword:
Definition: Hashed Password of the user to register.
Type: string

RVfirstName:
Definition: First name of the user.
Type: string

RVlastName:
Definition: Last name of the user.
Type: string

RVphoneNumber:
Definition: Phone numebr of the user.
Type: string

RVcountry:
Definition: Country of the user.
Type: string

RVregion:
Definition: Region of the user.
Type: string

RVaddress:
Definition: Adress of the user.
Type: string

RVpasswordlost:
Definition: Boolean to define if the user lost his password.
Type: bool

RVguid:
Definition: Guid of the User.
Type: string

RVrole:
Definition: The role of the user.
Type: string
```

> Example:
```JSON
{
    "email": "amane_safetel_wille@gmail.com",
    "userName": "Amane",
    "password": "eb2c51af12b20e5a9fbc66e1814493f2939bbff27ad21337197decff8249ca619f9adea66b4d3a4247bf27b2044fb266b31f6de7c00135eeffed66d899be9e24",
    "customerInfos": {
        "firstName": "Amane",
        "lastName": "Misa",
        "phoneNumber": "33701935712"
    },
    "localization": {
        "country": "Maroc",
        "region": "Marrakesh",
        "address": "186 Derb Rahala Road"
    },
    "Administrative": {
        "passwordlost": false
    },
    "guid": "01f012e0-d01e-4321-a0b1-01c54321e321",
    "role": "user"
}
```

#### Lists/ Folder

The Lists folder contain the files of the model that need to be upload:
```
 ./data/Lists/
         |
          - Blacklist.json
          - History.json
          - Whitelist.json
```

##### Blacklist.json File

> Format:
```JSON
{
    "guid": "$RVguid",
    "PhoneNumbers": "$RVphoneNumberArray"
}
```

> Description des Right Values:
```
RVguid:
Definition: Guid of the User.
Type: string

RVphoneNumberArray:
Definition: Blacklisted Phone number list of the authenticated user.
Type: List<string>
```

> Example:
```JSON
{
    "guid": "02f022e0-d02e-4322-a0b2-02c54322e322"
    "PhoneNumbers": [
        "00 00 00 10 00",
        "10 00 00 00 10",
        "00 10 11 00 10"
    ]
}
```


##### History.json File

> Format:
```JSON
{
    "guid": "$RVguid",
    "History": "$RVhistoryArray"
}
```

> Description des Right Values:
```
RVguid:
Definition: Guid of the User.
Type: string

RVhistoryArray:
Definition: Histor of calls of the authenticated user.
Type: List<HistoryCall>
```

Reference: [HistoryCall](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Data-Models%3A-Account.Lists#historyCall)

> Example:
```JSON
{
    "guid": "02f022e0-d02e-4322-a0b2-02c54322e322"
    "History": [
        {
            "number": "00 00 00 00 00",
            "status": "Blocked",
            "time": 23456
        },
        {
            "number": "00 00 00 00 00",
            "status": "Blocked",
            "time": 345678
        },
        {
            "number": "00 00 00 00 00",
            "status": "Blocked",
            "time": 567823
        }
    ]
}
```


##### Whitelist.json File

> Format:
```json
{
    "guid": "$RVguid",
    "PhoneNumbers": $RVphoneNumberArray
}
```

> Description des Right Values:
```
RVguid:
Definition: Guid of the User.
Type: string

RVphoneNumberArray:
Definition: Whitelisted Phone number list of the authenticated user.
Type: List<string>
```

> Example:
```JSON
{
    "guid": "02f022e0-d02e-4322-a0b2-02c54322e322"
    "PhoneNumbers": [
        "00 00 00 10 00",
        "10 00 00 00 10",
        "00 10 11 00 10"
    ]
}
```

#### Embedded/ Folder

The Embdedd folder contain the files of the model that need to be upload:
```
 ./data/Embedded
         |
          - Box.json
```

##### Box.json File

> Format:
```json
{
    "guid": "$RVguid",
    "Boxes": [
        {
            "boxid": "$RVboxid"
            "activity": $RVactivity
            "severity": "$RVseverity"
        }
    ]
}
```

> Description des Right Values:
```
RVguid:
Definition: Guid of the User.
Type: string

RVboxid:
Definition: Box identifier
Type: string

RVactivity:
Definition: Activity status
Type: bool

RVseverity:
Definition: Severity Mode
Type: string
```

> Example:
```JSON
{
    "guid": "01f012e0-d01e-4321-a0b1-01c54321e321",
    "Boxes": [
        {
            "boxid": "01acbe5c-01d6-4101-b01f-f3a101ca8801",
            "activity": true,
            "severity": "normal"
        },
        {
            "boxid": "02acbe5c-02d6-4102-b02f-f3a102ca8802",
            "activity": false,
            "severity": "max"
        }
    ]
}
```
