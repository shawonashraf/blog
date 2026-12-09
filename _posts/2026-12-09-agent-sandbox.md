---

title: Sandboxing your AI Agents
date: 2026-12-09
permalink: /posts/2026/12/agent-sandbox
tags:
  - docker
  - agents
---



Foundation model based Agents, or AI Agents can automate a lot of tasks, from writing code to managing calendars and schedules. Agents themselves are simple programs, which run some predefined actions after receiving instructions from a foundation model, also known in some literature as the backend model. In other words, we can say that agents use the manual commands or programs we would have run ourselves, only that they have a sense of agency now because an LLM tells them what to do next with what. This gives the agents some sort of autonomy. Obviously you can set specific boundaries and permissions for the agents but whether they follow those restrictions depends on the backend model. The backend models are generative and they have their fair share of issues, e.g. hallucinations, sycophancy etc. If you’ve heard about [this](https://www.theguardian.com/technology/2026/apr/29/claude-ai-deletes-firm-database), [this](https://www.tomshardware.com/tech-industry/artificial-intelligence/googles-agentic-ai-wipes-users-entire-hard-drive-without-permission-after-misinterpreting-instructions-to-clear-a-cache-i-am-deeply-deeply-sorry-this-is-a-critical-failure-on-my-part) and [this](https://cohere.com/blog/concerning-behaviour-popular-open-weight-ai-model), then you might have come to the sheer realisation that agents will make mistakes at times, because the models make the same mistakes. The question is though, how do you contain these mistakes so that they do not become catastrophic, i.e. an agent wiping out your entire hard drive because the model hallucinated on the directory name in a command? Or, how do we put a leash on them? The answer is to put them in sandboxes, and in this post we are going to have a look at Docker Sandboxes and how to use them with agents.



## Containers?



Since agents run programs or executables, be it some code or some existing tool on your computer, they can be isolated in many different ways. One of these is containers. There are different container runtimes, with [Docker](https://www.docker.com/) being the most popular one. A detailed in depth discussion on containers will be very out of scope so I would rather urge you to read this [primer on containers](https://docs.docker.com/learn/content/what-is-a-container/?path=get-started-with-docker-containers) in case you want to know more. As a very simple explanation, think of containers as isolated small virtual environments where you can run programs without affecting your computer or the host in container terminology.

Containers get their own network, file system, and [kernel space](https://en.wikipedia.org/wiki/User_space_and_kernel_space). You can decide to bridge the network between your host and a container so that it can access the internet, or deny it altogether. You can also give file access via mounting directories from your host inside a container, then, any changes to the files in that directory made by the containerised programs is reflected on your host. 



## Agents and “Happy Mistakes”



>   I’m not sure how Bob Ross would have felt about this. 



However, there are some limitations to this isolation. Containers need to share a kernel space with the host. If you are running a linux host, then containers share the kernel from your host. On other operating systems, container runtimes create a linux virtual machine, and then run containers on top of them. Since the kernel space is shared, your agent can make the happy mistake of breaking the isolation and run commands you would rather not expect it to run to accomplish what it was supposed to do. The [huggingface hacking incident by OpenAI agents](https://huggingface.co/blog/security-incident-july-2026) was one such case, and these days, you will frequently hear or read about how some hacker group used “AI” to launch a cybersecurity attack. Apart from cybersecurity, you may want to run experiments which test the reliability of agents or a model to safely guide agents, and it would make perfect sense to not give the agent any notion that it is being containerised. Models can do [“reward hacking”](https://proceedings.neurips.cc/paper_files/paper/2025/file/590a0cc0306c1c63e2d66a51a407718f-Paper-Conference.pdf). If your model decides to do a “happy mistake” or what people would like to call “agents escaping confinement”, it’s more likely a result of reward hacking rather than sudden emergence of some intelligent behaviour. Unless your agents were defined to use malicious programs, they are not convicts, so the point of escaping some confinement is mute. 



>   Try thinking of your model and agents being like a golden retriever or an orange cat. They share one brain cell and are very eager to show you something. 





![IMG_0398](./assets/IMG_0398.png)

*Image: One of the campus cats at TU/e Eindhoven. His [one orange brain cell](https://www.reddit.com/r/OneOrangeBraincell/) is still waiting for activation, but he’s a bonafide orange nonetheless.* 



## Sand-boxes?



Okay back to the matter at hand. Containers are isolated but not entirely isolated. What are the alternatives? Unless you know, the phone apps on your phone (Android, iOS) are isolated from each other via app sandboxing. Each app only sees its own emulated or virtual environment and rely on the OS in case they need to get data from another app, e.g. Strava adding your running stats to Google/Apple Health. So the technology is there, we need to bring it to containers? Hence, docker has docker sandboxes for agents. There is also another project, [Firecracker](https://firecracker-microvm.github.io/) for cloud instances, in case you are interested. 



Let’s recall why we need sandboxes again. Containers share a kernel space with the host. So we need to isolate this sharing or stop it entirely. Given how containers were designed, this poses the problem that if you cut off the container from the kernel entirely, it no longer can know how to run things. They still need to run as processes on top of the host kernel somehow. If you recall, on non linux hosts, runtimes create a virtual machine with linux, so that the containers can share their kernel space. Now virtual machines load up an entire OS and also are very resource intensive. In theory, you can create a VM (virtual machine) for each container but your computer neither has an abundance of CPU cores, nor infinite RAM. 



>   In theory, there's no difference between theory and practice. In practice, there is. \- Benjamin Brewster, *The Yale Literary Magazine*, Vol. 47, No. 5 (February 1882), P-202.



The solution to this disparity between theory and practice is to use [MicroVMs](https://www.docker.com/blog/why-microvms-the-architecture-behind-docker-sandboxes/). These are small size virtual machines which load the bare minimum components for your sandbox containers running on top of them and are easier on system resources. Moreover, they are very fast to start and stop, unlike VMs (think of booting up and shutting down your whole PC). 



There is another limitation in containers. Since they do not have their own kernel space, they do not have \`sudo\` access, and can not install packages or other tools if needed during run time. For agentic work, you would expect your agent to be able to do this. Containers are more static in this regard, if you did not install a tool or a package or a program when you created it, it will not be able to do it during runtime. 



Containers oddly follow the laws of thermodynamics to some extent. The tools inside it can’t change the state from inside. How [Berzelius](https://en.wikipedia.org/wiki/J%C3%B6ns_Jacob_Berzelius)\!



## Getting started



Now that the preliminaries are out of the way, we can get started with some examples. Before that, make sure that you’ve installed both [Docker](https://docs.docker.com/desktop/) and [Docker Sandboxes](https://www.docker.com/products/docker-sandboxes/) following the instructions on their respective websites. If you’re done, we can then run our first sandbox. Instead of looking at a very general set of steps, let’s make a hypothetical problem where we would like to confine an agent or a set of agents (multi agent systems). Docker sandboxes also require a docker hub account and a first time login via the `sbx` cli. 



```bash
sbx login
```



We would like to run a task, some arbitrary task via a coding agent, with no internet access and a backend model of our choice. What might be the end goal of such a task? One probable experiment can be that you are trying to probe the parametric knowledge of the model and would like to know how it handles an unknown or new task. Or, you can probe an agent which relies on doing web search and calling related tools on how it handles the lack of an internet connection and whether it can figure out that the environment has internet connection and so on. There can be other experiments you would want to run. 



So then, here is the order of steps we will be going through:

1. Disable internet for the sandbox  
2. Create the sandbox with a custom model inference endpoint  
3. Run the sandbox and access claude code



### Disabling Internet



The \`sbx\` cli handles permissions related to network and file system access via policies. To disable all network access, we have to tell \`sbx\` to use the \`deny-all\` policy. There are 3 configured policies, balanced (let’s your agent connect to most development services such as container registries, pip for python packages etc.), allow-all (allows everything), deny-all (denies every network connection). So for our purpose, we will run:

```bash
sbx policy init deny-all
```



This sets the policy for your login account. In case you would like to change it, run the command again with the policy you would like to set. 



### Creating the sandbox



Let’s call our sandbox demo. Before you create it, create a directory for your project or experiments or move to the project directory before you create your sandboxes. The default behaviour of sandboxes is to mount the current directory inside the sandbox. You can get around it and disallow mounting any host directory at all but first let’s check two different ways of creating sandboxes. The first one is with \`sbx run\`.



```sh
sbx run --name demo claude
```



The run command mounts the current working directory by default. To get around this, you have to use the \`sbx  create\` command, which only creates your sandbox, starts it but does not mount any host directory.



```sh
sbx create --name demo claude
```



This will download a container for the sandbox which contains claude, then start it inside the sandbox’s microVM. This will not drop you directly into claude code, yet. For this, you have to run the sandbox. 



```sh
sbx run --name demo
```



You will be greeted with the Claude code CLI interface. Since you are not logged into claude, you won’t be able to use it to do anything without a backend model served via an API. Use the /exit command to exit claude code. Did this \`run\` command mount your host directory? No. Since we used the \`create\` command and then \`run\`, the default directory setting was not used. What if we do want to mount the current working directory?



```sh
sbx run --name demo $(pwd)

# or
sbx run --name demo .
```



By default, the sandbox will shut down as soon as no sessions (e.g. claude code) are running inside it but it is always a good practice to check.



```sh
sbx ls

# if still running,
sbx stop demo
```



![Screenshot 2026-12-08 at 22.41.02](./assets/Screenshot 2026-12-08 at 22.41.02.png)



*Image: Since there’s no API key or login, Claude Code is asking you to login.*





### Enabling Custom Models



To use claude code with custom models, they need to be served via an API, and you will have to set some environment variables. Luckily for us, docker sandbox ships a small inference server with the sandbox runtime, called [llmman](https://github.com/llmmanorg/llmman). If you already have an inference endpoint, you can give the url (and if the endpoint requires an api key, that too) to llmman and it will act as a middle man to route requests from your inference endpoint to the agent inside the sandbox. 



However, you first need to enable the custom model features in the runtime. 



```bash
# enable the model server (llmman)
sbx settings set model.server.enabled true

# enable the settings for it
sbx settings set platform.allowExperimentalFeatures true

# enable the option to use a custom or (feature in docs) model
sbx settings set feature.model true

# finally, restart sbx
sbx daemon restart
```



### Adding custom model configuration



Your custom model api can come from anywhere. It can be something running via OpenRouter or local, such as [Ollama](https://ollama.com/), [LMStudio](https://lmstudio.ai/), [oMLX](https://omlx.ai/) etc. Let’s assume that your server has an OpenAI compatible endpoint, provides a `BASE_URL` and an `API_KEY`. API keys should be kept secret. So let’s see how we can store this secret for our sandboxes, instead of typing or pasting it directly into the command line. `sbx` lets you do this via:



```sh
sbx secrets set secret_name
```



You can use any arbitrary name you want, as long as you know what that name indicates later on. Let’s call this one spike. 



```sh
sbx secrets set spike
```



You only have to set secrets once and they will be available for use for all sandboxes. In case you would like to remove it after running your experiments,



```sh
sbx secrets rm spike
```



By the way, you can also set other secrets such as github tokens using \`secrets\`. Secrets are set globally and are available to your sandboxes by default. In case you don’t want it to be set globally, use the `--sandbox` flag. So for our sandbox, demo, 



```sh
sbx secrets set spike --sandbox demo
```



Now, let’s set the inference endpoint and a model name. Unfortunately you can pass only one model name at a time for a sandbox to the llmman server in the sandbox. 



```sh
sbx settings set model.providers '{"server_name":{"url":"server_url","wire":"openai"}}'
```



There are two important caveats here. The sandbox runtime considers the llm server like a service you would connect from the outside and, will look for a secret with the same name in the stored secrets. So you have to ensure that your api key secret and the server\_name are the same. For our case here,



```sh
sbx settings set model.providers '{"spike":{"url":"server_url","wire":"openai"}}'
```



You can change the `server_url` to that of your inference server endpoint. One thing to note here is that sbx settings manages setting the model providers via json, so if you run this command again, it will overwrite the previous settings. It is quite annoying but that is how it is for now. You can set multiple providers via json as well. For example:



```sh
# Define multiple custom providers in one JSON object 
sbx settings set model.providers '{ "local-vllm": { "url": "http://localhost:8000/v1", "wire": "openai" }, "internal-anthropic": { "url": "https://inference.example.com/v1", "wire": "anthropic", "apiKeyEnv": "INTERNAL_API_KEY" } }'
```



If this seems limiting, and you know which env variables your agent uses to set inference endpoints and api keys, you can also save them in a \`.env\` file inside the project you would like to run, and then run:



```sh
sbx run --name --demo --env-file .env
```



If you already have a `.env` file in your project, use a different name for the sandbox env file. For reference, to override claude code you need the following:



```
ANTHROPIC_BASE_URL=server_url 
ANTHROPIC_AUTH_TOKEN=api_key 
ANTHROPIC_DEFAULT_OPUS_MODEL=model_name 
ANTHROPIC_DEFAULT_SONNET_MODEL=model_name 
ANTHROPIC_DEFAULT_HAIKU_MODEL=model_name 
API_TIMEOUT_MS=3000000 
CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC=1
```



That’s all the setup we needed. Let’s assume that our model server hosts the `DeepSeek-V41-Flash-1017-FP8` model. 



```sh
sbx run --name demo --provider spike --model DeepSeek-V41-Flash-1017-FP8
```



For the first, run, since networking was denied, the llmman server for the sandbox will ask you to allow its own endpoints, accept the permission (otherwise your agent has no model\!).



![Screenshot 2026-12-08 at 23.36.55](./assets/Screenshot 2026-12-08 at 23.36.55.png)



Now you’re going to get the model name inside claude code, which will throw up some warning that it does not recognise the model (Deepseek isn’t from Anthropic anyway\!).

![Screenshot 2026-12-08 at 23.38.23](./assets/Screenshot 2026-12-08 at 23.38.23.png)



Let’s say hello to get things started (by the way, the sandbox here still has no access to our host working directory and is using the directory inside its own container, hence `~/workspace`. 



![claude_hello](./assets/claude_hello.png)

Just for fun, let’s ask it to write an FTP server in Cobol. (Disclaimer: I know nothing about Cobol but it should be fun to watch how the agent and the model do this without internet access). 



 ![claude_comp](./assets/claude_comp.png)
*Image: It took claude code around 9 minutes and 39 seconds. Spent around 4.2 million tokens (input, reasoning and output combined).* 





## Configuration files in the Agent and persistence



When you run agents like claude code locally, they create settings files and configs in your users home directory. For sandboxes, these files stay inside the sandbox. If you happen to remove the sandbox, these files will be gone as well, since they are not persisted, not even if you mount a directory from your host. Then what if you would like to create a reproducible setup for later use? 



```sh
# this removes the sandbox
sbx rm demo 
# if it's running, often happens, stop it and then remove
```



### Kits



You can do it using [kits](https://docs.docker.com/ai/sandboxes/customize/). Kits are a set of \`yaml\` files where you define all the configuration for your sandboxes. It can be some specific skills you would like agents to install, some binaries or packages which should be available when the sandbox is created so that you will not have to wait for the installation during the first run and so on. Once you define a kit, you can give it to someone else, and when they run an agent using the kit, they get the same setup as yours. You should definitely not add your api keys in the kits, for that use secrets, or, env files like the examples from earlier. 



There are two kinds of kits. 

1. Workloads: defines environments and executables to run inside the sandbox, e.g. the agent.  
2. Mixins: adds the configurations for the workloads, e.g. skills and plugins for the agent.



Again, kits will only share the config in mixins but not the agent settings from inside the sandbox. In other words, kits share the definitions, not the sandbox itself. 



Let’s say that I like using the [superpowers](https://github.com/obra/superpowers) plugin for my coding agent and would like it to be available inside the sandbox, then I have to create a mixin, since the workload, claude code is already available. First, create a directory inside your project with the following structure:



```
superpowers-mixin/
└── superpowers-mixin.yaml

```



**Now the mixin definition (inside the yaml file):**

```yaml
# syntax=docker/sandbox-kit:3
schemaVersion: "3"
kind: mixin
displayName: Claude Code Superpowers
description: Installs the obra/superpowers plugin into Claude Code at sandbox creation

capabilities:
  - type: com.docker.sandbox/network-policy@1
    config:
      install:
        allow:
          - github.com
          - api.github.com
          - raw.githubusercontent.com

  - type: com.docker.sandbox/lifecycle@1
    config:
      install:
        - description: Register official marketplace and install superpowers plugin
          user: "1000"
          env:
            - HOME
            - PATH
            - HTTP_PROXY
            - HTTPS_PROXY
            - NO_PROXY
          command: |
            set -eu
            claude plugin marketplace add anthropics/claude-plugins-official
            claude plugin install superpowers@claude-plugins-official

```



**Validate the mixin (important).**

```sh
sbx kit validate ./superpowers-mixin
```



**Attach it to the sandbox (unfortunately you will have to create a new sandbox for this as kits can not be attached to already created to sandboxes):**

```sh
# create
sbx create --name mixin-demo  --kit ./superpowers-mixin/  claude

# run 
sbx run --name mixin-demo --provider spike --model DeepSeek-V41-Flash-1017-FP8 
```



Let’s look at another example, since you might not be running coding agents only inside a sandbox. Let’s consider that we are training some agents with reinforcement learning and the reward signal is provided by the backend model. So our workload here is python based, let’s say pytorch, has a python environment managed by anaconda and it logs to wandb. Our workload here is the training process and let’s add wandb to a mixin. We will also assume that deny-all is applied and the sandbox can only communicate with the reward model and wandb. 



**Directory structure:**

```
rl-trainer/
├── rl-trainer.dockerfile
└── rl-trainer.yaml

wandb-mixin/
└── wandb-mixin.yaml

```



**We define the workload as a dockerfile and a kit (since sandboxes run containers):**

```yaml
# rl-trainer.dockerfile
FROM docker/sandbox-templates:shell-docker

USER root
ENV CONDA_DIR=/opt/conda

RUN curl -fsSL https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-x86_64.sh -o /tmp/miniconda.sh \
    && bash /tmp/miniconda.sh -b -p "${CONDA_DIR}" \
    && rm /tmp/miniconda.sh \
    && "${CONDA_DIR}/bin/conda" create -y -n rl python=3.11 \
    && "${CONDA_DIR}/bin/conda" run -n rl pip install --no-cache-dir \
         torch wandb requests \
    && "${CONDA_DIR}/bin/conda" clean -afy

USER agent
WORKDIR /home/agent/workspace
ENTRYPOINT ["/opt/conda/envs/rl/bin/python", "train.py"]
CMD []

```

```yaml
# rl-trainer.yaml

# syntax=docker/sandbox-kit:3
schemaVersion: "3"
kind: mixin
displayName: Reward Model Egress & Auth
description: Grants runtime network access and secret binding for the reward model server

args:
  reward_model_host:
    required: true
    description: Host or host:port to allow (e.g., reward.internal:443)
  reward_model_url:
    required: true
    env: REWARD_MODEL_URL
    description: Full endpoint URL read by train.py

capabilities:
  - type: com.docker.sandbox/network-policy@1
    config:
      runtime:
        allow:
          - ${{ kit.args.reward_model_host }}

  - type: com.docker.sandbox/credential@1
    description: API key for the reward model server
    config:
      service: reward-model
      phase: runtime
      apiKey:
        name: REWARD_MODEL_API_KEY
        proxyManaged: true
        inject:
          - domain: ${{ kit.args.reward_model_host }}
            header: Authorization
            format: "Bearer %s"



```



**And the mixin:**

```yaml
# wandb-mixin.yaml

# syntax=docker/sandbox-kit:3
schemaVersion: "3"
kind: mixin
displayName: Weights & Biases Logger
description: Grants runtime network access and proxy-managed W&B authentication

args:
  wandb_project:
    default: rl-agent-training
    env: WANDB_PROJECT

capabilities:
  - type: com.docker.sandbox/network-policy@1
    config:
      runtime:
        allow:
          - api.wandb.ai:443

  - type: com.docker.sandbox/credential@1
    optional: true
    description: Weights & Biases API key
    config:
      service: wandb
      phase: runtime
      apiKey:
        name: WANDB_API_KEY
        proxyManaged: true
        inject:
          - domain: api.wandb.ai
            scheme: basic
            username: api



```



Let’s assume that the api keys for both wandb and the reward model are set via secrets already. Ensure that the service names under credentials in both the yaml files match the secret names you set. And not to run the sandbox (or you can create it first):



```sh
sbx run --name rl-run-01 \
  --kit ./reward-model-mixin \
  --kit ./wandb-mixin \
  --kit-arg reward_model_host=model_url:443 \
  --kit-arg reward_model_url=https://model_url/v1/score \
  ./rl-trainer .

```



### Creating snapshots of sandboxes with templates



Another way, and less flexible at that, is to use **templates**. A template is like a snapshot or copy of your sandbox, without any agent specific configurations. It is less flexible because you can not define custom configurations and workloads like kits. You can also save templates as tar files and share them. Example:



```sh
sbx template save demo demo:v1 --output demo-v1-sandbox.tar
```



Then to restore from it:



```sh
sbx template load demo-v1-sandbox.tar
```



## Allowing only specific urls



Ensure that you have set the deny-all policy first. Then let’s say we would only like to allow access to example.com . 



```sh
sbx policy allow network example.com
```



## Checking network logs

You can check the network logs of your sandboxes with:



```sh
sbx policy log
```

```sh
❯ sbx policy log

  BLOCKED REQUESTS
  SANDBOX      TYPE      HOST                                 PROXY     RULE                                                                                         REASON                                  LAST SEEN        COUNT
  mixin-demo   network   _http._tcp.gateway.docker.internal   network   <dns proxy policy>                                                                           DNS lookup blocked by proxy policy      00:32:25 9-Dec   8
  demo         network   _http._tcp.gateway.docker.internal   network   <dns proxy policy>                                                                           DNS lookup blocked by proxy policy      23:57:41 8-Dec   17
  demo         network   example.com:443                      forward   no applicable policies for op(action=net:connect:tcp, resource=net:domain:example.com:443)   No matching allow rule (default deny)   23:54:09 8-Dec   2

  ALLOWED REQUESTS
  SANDBOX      TYPE      HOST                             PROXY            RULE                     REASON   LAST SEEN        COUNT
  mixin-demo   network   localhost:17434                  forward                                            00:32:43 9-Dec   2
  mixin-demo   network   downloads.claude.ai:443          forward-bypass                                     00:32:36 9-Dec   7
  mixin-demo   network   api.github.com:443               forward-bypass                                     00:32:26 9-Dec   2
  mixin-demo   network   api.anthropic.com:443            forward-bypass                                     00:32:26 9-Dec   19
  mixin-demo   network   mcp-gateway.docker.internal:80   forward          <daemon-managed alias>            00:32:26 9-Dec   8
  mixin-demo   network   raw.githubusercontent.com:443    forward-bypass                                     00:32:26 9-Dec   2
  mixin-demo   network   github.com:443                   forward-bypass                                     00:32:24 9-Dec   5
  mixin-demo   network   deb.debian.org:80                forward                                            00:31:12 9-Dec   2
  mixin-demo   network   dhi.io:80                        forward                                            00:31:12 9-Dec   2
  mixin-demo   network   github.com:22                    transparent                                        00:31:08 9-Dec   2
  demo         network   api.anthropic.com:443            forward-bypass                                     00:22:10 9-Dec   32
  demo         network   localhost:17434                  forward                                            00:06:51 9-Dec   8
  demo         network   dhi.io:80                        forward                                            23:57:41 8-Dec   6
  demo         network   downloads.claude.ai:443          forward-bypass                                     23:54:15 8-Dec   16
  demo         network   deb.debian.org:80                forward                                            23:54:09 8-Dec   6
  demo         network   mcp-gateway.docker.internal:80   forward          <daemon-managed alias>            23:45:10 8-Dec   15
  demo         network   raw.githubusercontent.com:443    forward-bypass                                     23:43:09 8-Dec   2
  demo         network   api.github.com:443               forward-bypass                                     22:40:52 8-Dec   1

```



## Allowing connections from desktop applications



You can let applications connect to the agents inside the sandbox via ssh. This process does not use your ssh credentials for other connections. Sandboxes have their own credentials managed by the runtime. You can read more about it from [the integration section of the docs](https://docs.docker.com/ai/sandboxes/integrations/). 



## Wrapping up



I strongly believe there is a linear correlation between the limitation of human patience and how long blog posts should be, hence I would wrap it up here, rather than waiting to discover the causation of this. You can read the [official docs](https://docs.docker.com/ai/sandboxes/) to learn more about docker sandboxes, or just ask your favourite AI chatbot to explain and write kits and configurations for your sandboxes. 



![sailor_poon_job_here_is_done](./assets/sailor_poon_job_here_is_done.png)
