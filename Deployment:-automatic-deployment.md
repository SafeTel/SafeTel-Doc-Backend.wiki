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
```yml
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

