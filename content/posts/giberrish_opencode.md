+++
title = 'Giberrish Opencode'
date = 2026-11-28T09:23:40Z
draft = false
description = "Step-by-step guide to fixing gibberish display when running Opencode as Container."
tags = ["docker", "opencode", "ascii-code", "ansi"]
+++

# Goal
To restore Opencode into full terminal and remove the giberrish characters when mouse is moved.

# Cause
Missing terminal definition for both colors and mouse cause macOS to terminal to dump raw ANSI/mouse escape codes into the box.

# Steps
Wrong way to start Opencode docker container:

`docker run -it --name opencode ghcr.io/anomalyco/opencode:2.0.0`
![Gibberish Opencode](images/giber_opencode.jpg)

Correct way to start Opencode docker container:

`docker run -it --name opencode -e TERM=xterm-256color ghcr.io/anomalyco/opencode:2.0.0`
![Nicely formatted Opencode](images/niceformat_opencode.png)
