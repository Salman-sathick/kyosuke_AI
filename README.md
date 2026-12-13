
# Kyōsuke_AI

A private chat app that runs Llama 3.2 entirely on your own computer. No account, no internet needed after setup, and nothing you type leaves your laptop.

Built by RYU as my first vibe-coded project, using Claude to write the code.

![Kyōsuke screenshot](screenshot.png)

## How it works

Kyōsuke is a single web page (`kyosuke-chat.html`). It talks to [Ollama](https://ollama.com), which runs the Llama model locally on your machine.

## How to run it

1. Install Ollama from ollama.com
2. Open PowerShell and run: `ollama pull llama3.2`
3. Allow the page to connect (one time): `setx OLLAMA_ORIGINS "*"`, then quit and restart Ollama
4. Double-click `kyosuke-chat.html`
5. When the dot at the top turns green, start chatting

## Notes

- Tested on a laptop with an Intel i5 and 24 GB RAM, no dedicated GPU. Replies are slow but work.
- Uses the 3B version of Llama 3.2.
