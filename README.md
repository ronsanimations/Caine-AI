# CAINE AI ASSISTANT

Caine is a personal AI assistant application built in Python.
It combines online AI providers with local offline AI models to create a flexible assistant that can continue working even when internet services are unavailable.

Caine is designed to feel like a desktop AI companion while giving users control over their AI provider, models, and features.

# FEATURES

* ChatGPT-style desktop interface

* Custom Caine personality and identity

* Multiple AI providers:

  * Google Gemini
  * Groq
  * Ollama Local AI

* Automatic fallback system:

  * If Gemini is unavailable, Caine switches to local AI
  * If Groq is unavailable, Caine switches to local AI
  * Works offline with Ollama

* Local AI support:

  * Phi-3 Mini
  * Qwen 2.5
  * DeepSeek Coder
  * Llama models

* Chat management:

  * Multiple conversations
  * Rename chats
  * Delete chats
  * Chat history

* Developer features:

  * Copy responses
  * Code viewer
  * Plugin support

* Automatic system checks:

  * Internet detection
  * Ollama detection
  * Model checking
  * Plugin loading

# REQUIREMENTS

Python:
Python 3.10 or newer recommended

Required Python packages:

```
requests
google-genai
pillow
```

# LOCAL AI REQUIREMENTS

To use offline AI:

Install Ollama:

https://ollama.com/download

Recommended models:

```
ollama pull phi3:mini
ollama pull qwen2.5:3b
ollama pull deepseek-coder:6.7b
ollama pull llama3.2:3b
```
# PLUGIN SYSTEM

Caine supports custom plugins.

Create a Python file inside:

```
plugins/
```

Caine automatically loads plugins when starting.

# AI PROVIDER SYSTEM

Available providers:

Gemini:
Online AI powered by Google

Groq:
Fast online AI inference

Ollama:
Local AI running on your computer

The provider can be changed from the Caine interface.

# TROUBLESHOOTING

Problem:
"Ollama is not installed"

Solution:
Install Ollama from:
https://ollama.com/download

Models are missing

Solution:

Run:

```
ollama pull MODEL_NAME
```

# ROADMAP

Planned features:

* Voice input and output
* Better memory system
* User profiles
* More plugins
* Improved code assistance
* Custom Caine animations
* Installer package
* Settings menu

# LICENSE

This project is currently provided for personal and educational use.

Check the repository license before redistributing.

# ABOUT CAINE

Caine is an experimental AI assistant project focused on combining:

* Local AI
* Cloud AI
* Desktop applications
* Custom personalities
* User-controlled AI systems

The goal is to create an assistant that is flexible, customizable, and able to keep working in different environments.
