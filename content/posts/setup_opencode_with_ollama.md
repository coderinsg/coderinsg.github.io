+++
title = 'Setup_Opencode_Container_with_Ollama'
date = 2026-11-28T05:28:47Z
draft = false
+++

# Goal

A container running opencode will perform local inferencing by using the model served by local Ollama on macbook m5.

# Steps
1. Check Ollama for the model name and ensure it's running.
2. Configure opencode to use the provider and model.
3. Run opencode to verify

## 1. Check Ollama
Run `ollama ps` to check if Ollama is running and get the model name
Result:
```
~ % ollama ps 
NAME                            ID              SIZE     PROCESSOR    CONTEXT    RUNNER    UNTIL              
inkling-2-mini:26b-a5b-nvfp4    d183b1321cb5    22 GB    100% GPU     32768      mlx       3 minutes from now    
```
In this case, model is `inkling-2-mini:26b-a5b-nvfp4` and it's running.

## 2. Configure opencode
Check the `CONTAINER ID` that runs opencode with the command `docker ps -a`.
```
~ % docker ps -a
CONTAINER ID   IMAGE                              COMMAND                  CREATED          STATUS                      PORTS     NAMES
1035765ed03c   ghcr.io/anomalyco/opencode:2.0.0   "opencode"               40 minutes ago   Up 38 minutes                         opencode
```
The container is running and CONTAINER ID is `1035765ed03c`.

Enter into the container through `docker exec -it 1035 /bin/sh`

Create the following `opencode.json` at `/root/.config/opencode/`
```
{
  "$schema": "https://opencode.ai/config.json",
  "provider": {
    "ollama": {
      "npm": "@ai-sdk/openai-compatible",
      "name": "Ollama (local)",
      "options": {
        "baseURL": "http://host.docker.internal:11434/v1"
      },
      "models": {
        "inkling-2-mini:26b-a5b-nvfp4": {
          "name": "inkling-2-mini",
          "tools": true
        }
      }
    }
  }
}
```

Then start `opencode`. Select the model using `/model` command; `inkling-2-mini` model should appear at the bottom.
