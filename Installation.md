# Configure environment variables for your workstation

This runbook should be performed by the User.

1. Clone the GitHub project to your workstation.

2. Create a `.env` file with the following variables.
  * `OPENAI_API_KEY`: Your ChatGPT API key.
  * `DOCKER`: The `docker` CLI to run a container.
  * `DOCKER_IMAGE`: The image for a Golang LLM-enabled CLI (**[fabric](https://github.com/danielmiessler/fabric)**) to automate summarization of a transcript.
    * Golang image: `ghcr.io/dennislwm/fabric`
    * Python Linux/amd64: `dennislwm/playscribe:latest`
    * Python macOS/arm64: `ghcr.io/dennislwm/playscribe:arm64-v1.4.0`
  * `DOCKER_TAG_VERSION`: The image tag version to use.
    * Golang Linux/amd64: `amd64-v1.4.21`
    * Golang macOS/arm64: `arm64-v1.4.21`

```sh
OPENAI_API_KEY=<your-api-key>
DOCKER=docker
DOCKER_IMAGE=fabric
DOCKER_TAG_VERSION=arm64-v1.4.21
```

# Configure CI variables for GitHub Actions

This runbook should be performed by the DevSecOps.

1. Open a web browser > Navigate to the GitHub project > Settings > Secrets and variables > Actions > Secrets > Click **New repository secret**
  * `OPENAI_API_KEY`: Your ChatGPT API key.
  * `REGISTRY_USER`: Your Container Registry username.
  * `REGISTRY_PASS`: Your Container Registry password or personal access token.

2. Select Variables > Click **New repository variable**
  * `REGISTRY_NAME`: Your Container Registry name, e.g. `ghrc.io`.
  * `DOCKER`: `docker`
  * `DOCKER_IMAGE`: `ghcr.io/dennislwm/fabric`
  * `DOCKER_TAG_VERSION`: `amd64-v1.4.21`
