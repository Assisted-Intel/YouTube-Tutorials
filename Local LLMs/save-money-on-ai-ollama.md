# Save Money on AI: How to Run Local Models with Ollama

**Video:** [Watch on YouTube](https://youtu.be/H59bge3X7Xw)

**Full tutorial with screenshots on Assisted Intel:** [Save Money on AI: Run Local Models with Ollama (No Limits or Subscriptions)](https://assistedintel.com/save-money-on-ai-run-local-models-with-ollama-no-limits-or-subscriptions/)

*As an Amazon Associate I earn from qualifying purchases. This post contains affiliate links.*

AI is incredibly useful, but the popular paid services all come with limits. Grok has weekly caps. Claude’s Pro plan still times you out after a handful of coding sessions, and the Max plan that feels closer to unlimited runs $100–$200 per month. ChatGPT’s free and Plus tiers also restrict how many long or compute-heavy conversations you can have. Once you hit the wall you either wait or pay more.

There is another option: run open-source models on your own computer with [Ollama](https://ollama.com). After a one-time setup you can chat, write, and experiment all day with no usage timers and no recurring fees. This tutorial walks through the exact steps I used on Windows with a 12 GB GPU.

## Hardware Requirements

You need a decent GPU with dedicated VRAM. I’m using an older NVIDIA RTX 3060 with 12 GB. That is enough for the smaller models we start with. Larger models (30 B+ parameters) need more VRAM or they spill into system RAM and become very slow. 8 GB is tight; 4 GB is generally too little for a smooth experience. Newer cards with more VRAM give you headroom for bigger models and longer context windows.

**Building or upgrading for local models?** A current-generation card like the ASUS GeForce RTX 5060 Ti with GDDR7 is a practical starting point—more VRAM and modern architecture help you run larger models faster without constant shared-memory slowdowns.

[![ASUS GeForce RTX 5060 Ti GDDR7](https://m.media-amazon.com/images/I/81kYKB0Aj5L._AC_SL500_.jpg)](https://link.amazon/B0iRWqepz)

[See the ASUS RTX 5060 Ti on Amazon](https://link.amazon/B0iRWqepz)

## Step 1: Download and Install Ollama

Go to the official Ollama website.

![Go to Ollama website](https://photos.smugmug.com/photos/i-7BtRBCV/0/NMVH9rnGzr82Snfx3XFnTBGbCM8wc3jcQD2m8gp2V/M/i-7BtRBCV-M.png)

Click Download and choose the manual installer if you prefer not to use the command line.

![Download Ollama manually](https://photos.smugmug.com/photos/i-MwBD8zP/0/NJbPr76MVFj9w6FxmXxRWfBLZ93Q8zdbdn6PjFGbc/M/i-MwBD8zP-M.png)

Locate the downloaded file and double-click it to start the installer.

![Locate and run the installer](https://photos.smugmug.com/photos/i-RRMsVXq/0/K3MFbxgzpWBzqwv8d6wjjgp9fRpbTtsV3v6CcC3sz/M/i-RRMsVXq-M.png)

Let the installer finish. It sets up Ollama as a local repository for models.

![Ollama installing](https://photos.smugmug.com/photos/i-x6Knnqf/0/MpJrSCbPxPdVXtDL2HcRBf9MGX6zQqKXqLCFstRc5/M/i-x6Knnqf-M.png)

You will see the welcome screen when it is ready. An account is optional; you can use everything locally without one.

![Ollama welcome screen](https://photos.smugmug.com/photos/i-TTWVzsP/0/NXf8KNfMtzxxd7mCXnn2RhqxJ4qss4PdkpRwV7ZCB/M/i-TTWVzsP-M.png)

## Step 2: Choose and Pull a Starter Model

A good first model for 12 GB of VRAM is Google’s Gemma 4 E4B (effective 4 billion parameters). Smaller models like this are fast, fit comfortably, and still handle everyday questions, writing, and light reasoning well. Larger models are available later once you know your hardware limits.

![Gemma 4 on Ollama](https://photos.smugmug.com/photos/i-CvRLQnc/0/M5vmDcSvmZ4P3fTPZwpxQLzhnKgq2dLh6x6HtJ9Ft/M/i-CvRLQnc-M.png)

You can see the different size options. We want the E4B variant.

![Gemma 4 model options](https://photos.smugmug.com/photos/i-5DdN5WK/0/KckCbZTt3zvgPNbzF6MnJRjdvnV8THjJ5z3PsWjMT/M/i-5DdN5WK-M.png)

![Selecting Gemma 4 E4B](https://photos.smugmug.com/photos/i-S6rKVBd/0/NRBJbdPp8DNBgdDgrph96hj58TzDR4ZG3xkrnKKM6/M/i-S6rKVBd-M.png)

Open Command Prompt or PowerShell and run:

```bash
ollama pull gemma4:e4b
```

This downloads the model without launching it immediately. The file is roughly 6.5 GB; plan for a bit more temporary space during install. On an SSD it finishes reasonably quickly; a mechanical drive takes longer.

![ollama pull gemma4:e4b command](https://photos.smugmug.com/photos/i-fSBQWm4/0/NRjGRhW7pBxrbbnsr24vRvPLZ8PGxtCmscHn7c65t/M/i-fSBQWm4-M.png)

Verify it installed:

```bash
ollama list
```

You should see gemma4:e4b listed. To remove a model later use `ollama rm gemma4:e4b` (it deletes immediately).

## Step 3: Start Chatting

Open the Ollama app, go to the Chat section, and select the model you just downloaded.

![Ollama chat interface](https://photos.smugmug.com/photos/i-SK5bWtQ/0/LpGbs5gHzwFL3pDQKvSBLmQ6TLXKXPkxfW8RZX9Lp/M/i-SK5bWtQ-M.png)

![Selecting the downloaded Gemma 4 model](https://photos.smugmug.com/photos/i-ZdmtH6c/0/Kkv4CHrV3FjWbFPtQPcmNkTdpjgV6RRZbdF7SQcZf/M/i-ZdmtH6c-M.png)

The first message loads the model into VRAM (this takes a moment). After that responses are quick. On Windows 10 you may need to switch Task Manager’s GPU view to CUDA to see actual inference load; Windows 11 shows it under the 3D graph.

![Ollama working and responding](https://photos.smugmug.com/photos/i-p33JGLm/0/KXDw7T65N4q582hFgJ25c8cjJrptMNHkP4RKz3Zpr/M/i-p33JGLm-M.png)

Try simple questions, math, or short writing tasks. Everything runs locally—no internet required after the model is downloaded. Context grows with the conversation, so longer chats use more VRAM, but the smaller E4B model leaves room for practical use.

## Useful Commands

- `ollama pull gemma4:e4b` — download a model
- `ollama list` — see installed models
- `ollama run gemma4:e4b` — start a chat in the terminal
- `ollama rm gemma4:e4b` — remove a model

## Why This Saves Money

Once the model is local you can use it as much as you want. No weekly reset, no two-hour cooldown, no surprise token bills when you feed it a long document. For everyday tasks, outlines, simple coding help, and research the smaller models are often enough. When you need more capability you can pull larger models or fall back to a paid frontier service for the heavy jobs only.

In future videos I’ll cover tool use, agents, and getting even more out of local setups. For now you have a working, unlimited local AI assistant. Subscribe to the channel and check back on Assisted Intel for the next tutorials.
