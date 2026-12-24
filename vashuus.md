# Vashuus Notes

> **What is this file?** Personal notes where I document why I decided to build or fork a project, the real problem behind it, and what I learned along the way.

---

## Why I built IChatty

The idea for **IChatty** started when I discovered [Garlic LLM](https://github.com/leonardo-alegria/garlic-llm), an open-source project that lets you run local AI models directly on a PS4 Slim.

Once I set it up on my console, I ran into an obvious limitation: the model runs completely offline, without internet access. However, Garlic LLM exposes an OpenAI-compatible API over the local network and includes a basic web interface so you can talk to it from a PC.

That sparked my curiosity. Instead of just chatting with an isolated model, I wanted to build my own client on my PC to:
- **Connect to that local API** and give the model access to real tools—like searching the web, querying GitHub/Wikipedia/arXiv, and reading local files.
- **Experiment with systems and tool-calling** from a lightweight, self-contained interface without heavy dependencies.
- **Build natively on Linux**, since **Fedora** is my daily driver (which is also why the data directory still keeps the `ps4-ai` name from my early tests).

## What I learned

Building this wasn't smooth sailing—I ran into plenty of issues along the way, especially around handling streaming responses, tool-calling loops, and keeping workspace commands safe. Every single bug forced me to understand how the pieces actually talk to each other under the hood, which ended up being the best part of the experiment.

— **Vashuus ;D**
