Welcome to the xxelab wiki!

I'm baking these containers and pushing them to the insecureapps DockerHub so we can spin them up easily within Docker compose without having to rebuild.

Build command:

```bash
export DOCKER_DEFAULT_PLATFORM=linux/amd64

docker build -t insecureapps/xxelab:latest .
docker push insecureapps/xxelab:latest
```