# Deployment: Automatic Deployment

You can find here the documentation of the following concepts:
- [Github Action](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Deployment%3A-automatic-deployment#github-action)
- [Docker Dedicated to the Automatic Deployment](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Deployment%3A-automatic-deployment#docker)

---

## Github Action

The automatic deployment is the same for the branch:
- master
- DEV

It is handled using GitHub action. The steps are the following:

For every push on a principle branch ``master OR DEV``:
- Upload the last version of the server on Docker Hub
- Connect to the Azure Virtual Machine
- Go to the project repository
- Docker pulls the last version of the dedicated branch
- Go to the automatic deployment repository
- Pull & Relaunch the dedicated Docker service

The following can be found inside the files in the repository: ``.github/workflows``

Let's take an example using a push on Dev:

#### Upload the last version of the server on Docker Hub

```yml
## To Upload the last version of a server, you first need to connect the client to docker using this github action built-ins:
        name: Login to Docker Hub
        uses: docker/login-action@v1
        with:
          username: ${{ secrets.DOCKER_HUB_USERNAME }}
          password: ${{ secrets.DOCKER_HUB_ACCESS_TOKEN }}

## To prepare the docker, you need to create and boot a builder that can be used in the following steps of the workflow.
## To do so, we are using the keyword workflow the step 'uses' using the tool docker/setup-buildx-action@v1
## Reference: https://github.com/docker/setup-buildx-action

        name: Set up Docker Buildx
        uses: docker/setup-buildx-action@v1

# The code responsible to upload the last version of the server on Docker hub is the following:

        name: Build and push
        uses: docker/build-push-action@v2
        with:
          context: .
          file: ./Dockerfile
          push: true
          tags: ${{ secrets.DOCKER_HUB_USERNAME }}/safetel-back:$RVbranchTag
```

> Right Values Details:
```
RVbranchTag:
Definition: Tag of the branch to push on docker hub
Type: string
Possible Values: "Dev" | "master"
```

#### Connect to the Azure Virtual Machine
```yml
## To Connect the workflow on the Azure Virtual Machine, we use the appleboy/ssh-action@master, allowing to perform a ssh connection to an Azure VM

        name: executing remote ssh commands for deployment using ssh_key
        uses: appleboy/ssh-action@master
        with:
          host: ${{ secrets.SSH_HOST_DEV }}
          username: ${{ secrets.SSH_USERNAME_DEV }}
          key: ${{ secrets.SSH_KEY }}
          port: ${{ secrets.SSH_PORT_DEV }}

## Then, we can perform a script directly on the connected VM
## The section script is following the different variables setted previously (host, username, key, etc...)

          script: |
      ## Go to the project repository
           cd /home/backadmin/SafeTel-Back/
      ## Docker pull the last version of the dedicated branch
            git pull origin $RVbranch
      ## Go to the automatic deployment repository
            cd devOps/cd/
      ## Pull & Relaunch the dedicated Docker service
            docker-compose pull $RVdockerService
            docker-compose up -d --force-recreate --no-deps --build $RVdockerService
```

> Right Values Details:
```
RVbranch:
Definition: a github branch
Type: string
Possible Values: "DEV" | "master"

RVdockerService:
Definition: the name of a service available in the docker-compose
Type: string
Possible Values: "magi_dev" | "magi_prod"
```
---
## Docker

Docker is the software used for the deployment of the server. We are currently using a docker-compose with 3 services:
- [magi_dev](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Deployment:-automatic-deployment#magi_dev)
- [magi_prod](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Deployment:-automatic-deployment#magi_prod)
- [clean_db](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Deployment:-automatic-deployment#clean_db)


#### magi_dev

It's the service responsible to launch the DEV version of Magi

```yml
    magi_dev:
        image:
            safetel/safetel-back:$RVdockerHubImageTag
        ports:
            - $RVport:$RVport
        restart:
            on-failure
        environment:
            - SERVER_PORT=$RVport
        env_file: ../dev-config.env
```

> Right Values Details:
```
RVdockerHubImageTag:
Definition: the tag of the docker hub image
Type: string>
Possible Values: "dev" | "prod"

RVport:
Definition: the opened port of the server
Type: string
```

#### magi_prod

It's the service responsible to launch the PROD version of Magi

```yml
    magi_prod:
        image:
            safetel/safetel-back:$RVdockerHubImageTag
        ports:
            - $RVport:$RVport
        restart:
            on-failure
        environment:
            - SERVER_PORT=$RVport
        env_file: ../prod-config.env
```

> Right Values Details:
```
RVdockerHubImageTag:
Definition: the tag of the docker hub image
Type: string
Possible Values: "dev" | "prod"

RVport:
Definition: the opened port of the server
Type: string
```

#### clean_db

It's the service responsible to launch the cleaning of the database (only DEV)

```yml
    clean_db:
        build:
            context: ../../tools/Amane/
            dockerfile: ./Dockerfile
        restart:
            on-failure
        env_file: ../$RVenvFile
```

> Right Values Details:
```
RVenvFile:
Definition: env file that will define on which database the service will work
Type: string
```