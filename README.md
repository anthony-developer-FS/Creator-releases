# Creator

**Creator is a home for your creative projects and the AI agents that help you build them.**

Chat with Claude Code, Codex or OpenCode using your own account, show them pictures, talk instead of typing, and see everything they make: web pages you can click through, images you can zoom into and documents you can read, each next to the prompt that made it. Creator runs on your computer and keeps every project in a normal folder that you own.

[**Download the latest version**](https://github.com/anthony-developer-FS/Creator-releases/releases/latest) for Windows or Mac.

---

## What you can do with Creator

### Keep your projects in one place
- Every project is a folder on your computer, in **Documents › Creator Projects** unless you choose somewhere else. Its chats, files and images all live inside, so you can back it up, move it or share it like any other folder.
- The home screen shows your latest projects as cards, with a picture, a short description and tags for the kinds of files inside, such as web pages, images or 3D models.
- The **Projects** tab lists every project, with search.

### Work with AI agents you already use
- Creator works with **Claude Code**, **Codex** and **OpenCode**. It starts the agent you've installed and uses **your own sign-in**, so you keep your own plan, and Creator never sees your password.
- Chats open in their own window on the left side of your screen, and Creator moves to the right, so the agent stays in view while you use other apps.
- Watch each step the agent takes, such as files it reads, creates or changes and commands it runs, and stop it at any time.
- **Show it pictures:** attach images with the paperclip or drag them in.
- **Talk instead of typing:** press the microphone and your words appear as text, ready to check and send. This needs an OpenAI API key.
- You can also chat with Claude models using an Anthropic API key.

### See what your agents made
- Every prompt leaves a card under **Made by your agents** with the first lines of your prompt, which agent answered, and what kind of thing it made.
- Click a card to open a preview with the full prompt and the result:
  - **Web pages and apps run**, so you can click their buttons and use them.
  - **Images** zoom and pan.
  - **Documents** and PDFs scroll.
  - **Video and sound** play.
  - **3D models** can be turned, zoomed and moved around, with spin, wireframe and a floor grid.
- Cards for 3D models show a picture of the model itself.
- Apps that need starting, like a game with its own small server, get a **Run app** button that starts them right in the preview. This needs Node.js.
- Previews run in a locked-down space that can only see that project's files.

### Make images
- Describe a picture and Creator makes it and saves it in your project. It uses your **Codex sign-in** (your ChatGPT plan) or an **OpenAI API key**.

### Stay up to date
- Creator updates itself. After each update, a **What's new** window explains the new features in plain words.
- New to Creator? A short tour on first launch shows you where everything is.

---

## Install

### Windows
1. Download **Creator-Setup-x.y.z.exe** from the [latest release](https://github.com/anthony-developer-FS/Creator-releases/releases/latest).
2. Open it. Windows may show **"Windows protected your PC"** because Creator isn't code-signed yet. Choose **More info**, then **Run anyway**.
3. Creator installs and opens. You'll find it in the Start menu.

### Mac (Apple silicon: M1 or newer)
1. Download **Creator-x.y.z-arm64.dmg** from the [latest release](https://github.com/anthony-developer-FS/Creator-releases/releases/latest).
2. Open it and drag **Creator** into **Applications**.
3. The first time you open it, macOS may say it can't check the app because Creator isn't code-signed yet. Open **System Settings › Privacy & Security**, scroll down, and choose **Open Anyway** next to the message about Creator. You only need to do this once.

### Set up your AI
Open **AI providers** in Creator to see which agents are installed and signed in. If one isn't installed, Creator links to its install guide:
- [Claude Code](https://code.claude.com/docs/en/setup)
- [Codex](https://developers.openai.com/codex/cli)
- [OpenCode](https://opencode.ai/docs/)

You can also add an **Anthropic** or **OpenAI** API key there. Keys are stored with your computer's secure storage and are only sent to their own company.

---

## Updates

On **Windows**, Creator checks for updates when it starts and every few hours. Press **Restart to update** when a new version is ready. You can also use **Check for updates** at the bottom of the window.

On **Mac**, Creator tells you when a new version is out and opens this page. Download the new `.dmg` and replace the app in Applications. Your projects aren't touched. This will be automatic once Creator is code-signed.

Each [release](https://github.com/anthony-developer-FS/Creator-releases/releases) lists what's new, in plain words.

---

## Your files and privacy

- Creator has no account and no cloud of its own. Your projects stay in their folders on your computer.
- Your agents use your own sign-in with their own company, the same as when you use them in a terminal.
- By default, agents may change files only in the project's folder, and anything that would need your yes is refused. You can give them **full access** in Settings after a warning.
- Uninstalling Creator (Settings › Uninstall) leaves your projects where they are.

---

## Need help?

Open an [issue on this page](https://github.com/anthony-developer-FS/Creator-releases/issues) and describe what happened. A screenshot helps.
