# Set up a Local LLM Service

COSMA operates an experimental [local LLM service](localai.md), providing existing users
with an interface for accessing locally hosted open-weight models.

This page describes how to configure a similar service on your own cluster.

## Introduction

There are now a number of software packages available which enable open-weight LLMs
to be hosted and used locally.  However, a multi-user system, such as an HPC cluster,
has additional requirements which may not be met by every solution.

The COSMA team have been experimenting (and continue to experiment) with different
combinations and configurations of software and hardware for local LLM inference.

This guide assumes the reader has:
- root access to the nodes they will be setting up
- at least one compute node to dedicate to LLM inference (ideally with a GPU)
- a node or virtual machine to dedicate to the web server and model proxy

## Software stack / architecture overview

### llama.cpp

[Llama.cpp](https://github.com/ggml-org/llama.cpp) is an MIT-licensed inference server
written in C/C++.  It provides a simple way to deploy models with an OpenAI-compatible 
API server.  This is what we'll be running on the compute node.

### Open-WebUI

[Open-WebUI](https://github.com/open-webui/open-webui) is an open-source (custom license)
web interface for AI models.  It offers capabilities suited to a multi-user, multi-model
system, such as:
- User management with granular permissions and an audit log
- Model selection, based on configured inference servers
- Per-user API access, for use with CLI tools or coding agents
- Retrieval-Augmented Generation (RAG)

Open-WebUI acts as a single access point for users.  This makes the user experience
feel unified, even if there are multiple different models behind the scenes, and
gives admins a single control panel to manage user access to LLMs.

### In Combination

The current COSMA deployment looks like this:
![architecture](images/owui-architecture.png)

GPU Nodes host different models using llama.cpp, which is configured with an API key per
server.  Users are never given direct access to these servers.
Open-WebUI points to the GPU nodes and detects available models (a single inference server
can serve multiple models).  Users can sign up on the home page, and once approved make use
of the available models through the web interface or API.

On COSMA, users must use an SSH tunnel to connect to the web interface.  Alternatively,
Open-WebUI could be exposed to the internet, but additional security precautions should
be taken in this case.

## Setup

### llama.cpp

Instructions for compiling from source can be found [here](https://github.com/ggml-org/llama.cpp/blob/master/docs/build.md), 
follow the instructions for your specific hardware setup (CPU, CUDA, ROCm, etc) on the node 
you have selected for inference.

Once compiled, a model must be selected.  You can download models from 
[huggingface](huggingface.co) in the .gguf format.  Some models can be quantised, meaning 
their weights are stored in a lower precision.  Lower quantisation models require less 
memory, but can produce less accurate results due to rounding errors.

In this example I use GLM-4.7-Flash, replace the paths depending on where your binary is stored
and where the model file is stored.

```sh
bin/llama-server --model models/GLM-4.7-Flash-UD-Q4_K_XL.gguf --alias "GLM-4.7-Flash" --ctx-size 96000 --temp 1.0 --top-p 0.95 --min-p 0.01 --repeat-penalty 1.0 --api-key API_KEY --port 8001 --host 0.0.0.0
```

Some parameters to note:
- alias sets how users see the name of the model
- ctx-size sets the context size, this is adjustable for some models but not others,
check if your model supports this
- temp sets the [temperature](https://www.ibm.com/think/topics/llm-temperature) of the model
- top-p sets the probability threshold for sampling
- min-p sets a lower bound for tokens (discards low-probability tokens)
- repeat-penalty imposes a penalty for token repetition, 1.0 means no penalty
- api-key sets an API key to use for authentication.  It is recommended you set a key,
otherwise any user with a route to the inference node can send direct prompts.

Often model providers will recommend certain parameters to be set, use these as an initial
guide, then tweak as you see fit.

To test the server is working, send a prompt over http with curl, replacing HOST and PORT
with your own:

```
curl --request POST \
    --url http://HOST:PORT/completion \
    --header "Content-Type: application/json" \
    --header "Authorization: Bearer API_KEY" \
    --data '{"prompt": "The COSMA supercomputer is","n_predict": 128}'
```

If you get a successful response, this step is finished.

### Open-WebUI

The official installation guide for Open-WebUI can be found [here](https://docs.openwebui.com/getting-started/quick-start/).
It is generally more straightforward than building llama.cpp, and has multiple deployment
options.  Choose the option best suited to how your cluster and team work - the COSMA
deployment uses a python virtual environment so that dependencies are transparent and
easy to manage.

Storage for the Open-WebUI server can be set as an environment variable.  Specify where
data should be stored using DATA\_DIR, for example:

```
DATA_DIR=./data open-webui serve
```

Once the server is running, set up an admin user account.

Once logged in, open the settings menu from the bottom left user panel, then select
AI -> Connections

Then under OpenAI API, click the "+" button.

![add-connection](images/owui-add-connection.png)

Insert the details of the inference server you set up in the llama.cpp section, set the
connection type to "Local".

If the connection is successful, the model should become available in the AI -> Models 
section of the settings page.

![add-connection](images/owui-add-connection.png)

This page allows you to customise model parameters and capabilities.  It also allows you
to configure an access list.  This way, users can be added to different groups and granted
access to specific models.  In the example image, the cosma-users group has access to 
GLM-4.7-Flash.
If the access control of a model is set to "Public", a user who is not part of any group can
use this model.

### Customisation

Open-WebUI can be extended in many ways, without touching the core source code.  
Custom functions can be written (in python) which are triggered by events within the interface.
Common examples of events include: 
- User signs up for an account
- User API keys created
- Group members changed
- Model becomes available

[Here](https://github.com/BillyGTCarlyle/open-webui-signup-alert/) is a very basic example of 
how event functions can be used for admin alerting.  Functions can similarly be used to
automate other processes, provided the host machine (and user running the server process)
has the required permissions.


