# Configure environment variables for your workstation

This runbook should be performed by the User.

1. Clone the GitHub project to your workstation.

2. Create a `.env` file with the following variables.
  * `OPENAI_API_KEY`: Your ChatGPT API key.
  * `DOCKER`: The `docker` CLI to run a container.
  * `DOCKER_IMAGE`: The image for a Python LLM-enabled CLI (**[fabric](https://github.com/danielmiessler/fabric)**) to automate summarization of a transcript.
    * Linux/amd64: `dennislwm/playscribe:latest`
    * macOS/arm64: `ghcr.io/dennislwm/playscribe:arm64-v1.4.0`

```sh
OPENAI_API_KEY=<your-api-key>
DOCKER=docker
DOCKER_IMAGE=ghcr.io/dennislwm/playscribe:arm64-v1.4.0
```

# Configure CI variables for GitHub Actions

This runbook should be performed by the DevSecOps.

1. Open a web browser > Navigate to the GitHub project > Settings > Secrets and variables > Actions > Secrets > Click **New repository secret**
  * `OPENAI_API_KEY`: Your ChatGPT API key.
  * `DOCKER`: `docker`
  * `DOCKER_IMAGE`: `dennislwm/playscribe:latest`
