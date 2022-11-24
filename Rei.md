# Rei
---
This folder hold the copy database's code, the tool name is **Rei**.

---
## Architecture

Rei is simply organised this way:

The folder of Asuka, is the following:

```
/root/:
- Dockerfile -- For compilation purpose
- docker-compose.yml -- For compilation purpose
- config.json -- For env variables
- config.env -- Env file for Docker
- src/  -- Where you implement new commands
```

## Usage

---
Rei is wrapped with Docker.

Command:
```sh
$ sudo docker-compose build && sudo docker-compose up
```

Don't forget to prune your docker before rerunning Rei.

Command:
```sh
$ sudo docker system prune
```

If you have any weird trouble don't hesitate to prune everything.

Command:
```sh
$ sudo docker system prune -a
```

## Documentation
---

This tool copy a **target** database inside an save everything inside a **destination** database

#### The Copy Command

To perform the intended copy you have to update the env file:
```
DB_MELCHIOR= <>
DB_CASPER= <>
DB_CASPER_02= <>
DB_BALTHASAR= <>
DB_URI=**Destination Database**
DB_URI_SERVER_TO_COPY=**Target Database**
w= <>
PING_URI= <>



```




