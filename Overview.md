# Workflow

This project uses several methods and products to optimize your workflow.

* Uses a version control system (**GitHub**) to track your changes and collaborate with others.
* Uses a diagram as code tool (**Mermaid**) to draw any system design or diagram.
* Uses a Golang LLM-enabled CLI (**[fabric](https://github.com/danielmiessler/fabric)**) to automate summarization of a transcript.
* Uses a cloud LLM (**ChatGPT**) to provide an LLM API function.
* Uses a cloud API (**Jina Reader**) to convert the content from a URL into clean, LLM-friendly text.
* Uses a build tool (**Makefile**) to automate your build tasks.
* Uses a containerization platform (**Docker**) to run your application in any environment.
* Uses a distroless container image (**[distroless](https://github.com/GoogleContainerTools/distroless)**) to minimize an image size and attack vector.
* Uses a continuous integration pipeline (**GitHub Actions**) to process a backend server using ephemeral runners.
* Uses an artifactory (**ghcr.io**) to store and pull your image.
* Uses a cloud workflow automation and integration tool (**Pipedream**) to integrate the different services.
* Uses a cloud message application (**Telegram**) as a chat messaging service.
* Uses a cloud messaging bot (**Telegram Bot**) for a summarization as a service.

# Security

* A verification step that checks the `username` with a list of allowed Telegram users in the Pipedream workflow.

# High Level Overview of System

This is a high level overview of the system design and resources:

1. The User sends a command with web page URL, i.e. `/<command> <URL>`, to a Telegram Bot that will trigger an automation workflow.

2. The workflow updates the file content of this GitHub project, which will trigger a CI pipeline.

3. The CI pipeline runs the application and saves the summary in a file `examples/result.txt`.

4. After a delayed step, the workflow automatically reads, and truncates the file content of the summary.

5. The workflow then replies the User with a message containing the truncated summary and a link.

```mermaid
%%{ init: { 'theme': 'dark' } }%%
flowchart TD
  user01["Sends a command with URL"]
  user02["Receives a message with truncated summary and link"]
  subgraph User
    start("Start Telegram Bot")-->user01-->user02-->finish("End Telegram Bot")
  end

  flow_step01["Telegram Bot Command Received"]
  flow_step03["GitHub Update File Content"]
  flow_step05["GitHub Get File Content"]
  flow_step07["Telegram Bot Reply Message"]
  subgraph Pipedream Workflow
    user01-->flow_step01
    flow_step01-->step02["Verification"]-->flow_step03-->step04("Workflow Delay")-->flow_step05-->step06("Python Truncate Summary")-->flow_step07
    flow_step07-->user02
  end

  subgraph GitHub CI Actions
    flow_step03-->job03["Pull custom Docker image"]-->job04["Run application and save summary"]-->flow_step05
  end
```