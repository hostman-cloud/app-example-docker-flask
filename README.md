![Docker Logo](https://st.hostman.com/cloud-static/apps-logo/docker.svg)

# Dockerfile + Flask

An example Flask application that can be deployed to **Hostman Cloud Apps** using a Dockerfile with no configuration.

:tada: [Demo](https://hostman-cloud-app-example-docker-flask-7557.hostman.dev/)

:rocket: [Create your App](https://hostman.cloud/my/apps/create)

:books: [Hostman Cloud Apps Documentation](https://hostman.com/docs/app-platform/)

## <a name="dev"></a>Running the project locally

```bash
# build the docker image
docker build -t hostman-dockerfile-flask-app:latest .

# run the container on port 3478
docker run -d -p 3478:3478 hostman-dockerfile-flask-app
```
