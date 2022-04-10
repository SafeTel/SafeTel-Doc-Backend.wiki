# Deployment: Automatic Deployment

You can find here the documentation of the following concepts:
- [Github Action](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Deployment%3A-automatic-deployment#github-action)
- [Docker Dedicated to the Automatic Deployment](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Deployment%3A-automatic-deployment#docker)

---

## Github Action

The automatic deployment is handle using github action. The steps are the following:

For every push on a principle branch (Master/Dev):
- Upload the last version of the server on Docker Hub
- Connect to the Azure Virtual Machine
- Go to the project repository
- Docker pull the last version of the dedicated branch
- Go to the automatic deployment repository
- Relaunch the dedicated Docker service

The following can be find inside the files in the repository: .github/workflows

Example:

Let's take an example using a push on Dev:

### Upload the last version of the server on Docker Hub

```yml

## To Upload the last version of a server, you first need to connect the client to docker using this github action built-ins:
        name: Login to Docker Hub
        uses: docker/login-action@v1
        with:
          username: ${{ secrets.DOCKER_HUB_USERNAME }}
          password: ${{ secrets.DOCKER_HUB_ACCESS_TOKEN }}

## This action will create and boot a builder that can be used in the following steps of your workflow if you're using buildx. By default, the ## docker-container builder driver will be used to be able to build multi-platform images and export cache thanks to the BuildKit container.
## [Documentation](https://github.com/docker/setup-buildx-action)

        name: Set up Docker Buildx
        uses: docker/setup-buildx-action@v1

# The code responsible to upload the last version of the server on Docker hub:
##
        name: Build and push
        uses: docker/build-push-action@v2
        with:
          context: .
          file: ./Dockerfile
          push: true
          tags: ${{ secrets.DOCKER_HUB_USERNAME }}/safetel-back:dev
##


```

## Docker

