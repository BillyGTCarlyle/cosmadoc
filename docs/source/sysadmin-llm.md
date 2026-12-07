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

