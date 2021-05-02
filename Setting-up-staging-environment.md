## How the pipeline works

1. Developers make changes to the main branch on Github.
2. Github Actions [workflow](https://github.com/ohtu2021-kvantti/WebMark/blob/main/.github/workflows/python-package.yml) starts which builds and uploads Docker images to [Docker Hub](https://hub.docker.com/).
3. [Watchtower](https://github.com/containrrr/watchtower) container running on staging server listens for new Docker images. It will pull the uploaded images when it detects changes and restarts containers.
4. The changes are now visible on the staging server.

## Setting up the pipeline

1. Ask instructors for permissions to access the staging server. 
2. Login to the staging server according to the instructions you should have been provided with. This includes running a login script.
3. Make sure that files `docker-compose.yml` in `/quantmark` and `quantmark.subfolder.conf` in `/nginx/config/nginx/proxy-confs` exist.
4. If the files do not exist, you should add them again. Contents of `docker-compose.yml` can be found [here](https://github.com/ohtu2021-kvantti/WebMark/blob/main/docker-compose-staging.yml) and the contents of `quantmark.subfolder.conf` were
```nginx
location /quantmark {
	proxy_pass http://quantmark-web:8000;
        proxy_set_header Host $host;
}
```
5. Create a [Docker Hub](https://hub.docker.com/) account and create an access token. An access token can be created by logging in to Docker Hub and clicking on your username in the top right corner and selecting **Account Settings** > **Security** > **New Access Token**.
6. Provide DOCKERHUB_USERNAME and DOCKERHUB_TOKEN as Github Secrets [here](https://github.com/ohtu2021-kvantti/WebMark/settings/secrets/actions). The secrets cannot be read after they have been set so they are safe from your fellow developers!
    - DOCKERHUB_USERNAME is your Docker Hub username
    - DOCKERHUB_TOKEN is the access token you created
7. All done!
