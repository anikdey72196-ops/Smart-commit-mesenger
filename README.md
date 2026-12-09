# Smart Commit Messenger 🚀

An AI-powered Git workflow automation & collaborative merging agent that generates Conventional Commit messages from your code changes, scans for accidental secret leaks, manages branches, merges teammate commits, and pushes to GitHub—all with **zero third-party runtime dependencies**.

---

## 🌟 Key Features

- 📦 **Zero Third-Party Runtime Dependencies**: Built 100% with the Python Standard Library (`urllib.request`, `subprocess`, `argparse`, `threading`, `csv`, `json`, `re`). No `pip install` required!
- 🌿 **Branch Flexibility & Switching**: Prompts about branches on every run—stay on your current branch, switch to another local/remote branch, create a new feature branch on the fly, or push to a different target remote branch.
- 🤝 **Collaborative Merging Agent**: Automatically checks for incoming commits pushed by teammates on GitHub, displays them, and merges them cleanly with automatic stashing (`git stash`) of your work in progress.
- 🔀 **Branch-to-Branch Merging**: Launch the merging agent directly (`smartcommit -m`) to merge a teammate's branch or any remote branch into your current working branch.
- 🧠 **AI Merge Conflict Assistant**: If a merge conflict occurs, your local Ollama model inspects the conflict markers and explains what your branch changed vs. what your teammate changed, with step-by-step resolution advice.
- 🔒 **Pre-Commit Security & Secret Guardrails**: Automatically scans your diff for sensitive files (`.env`, private keys), hardcoded API keys (AWS, GitHub, OpenAI, Google/Gemini, Slack), and stray debuggers (`console.log`, `debugger`, `pdb`) before committing.
- 🎯 **Multiple Commit Message Choices**: Generates 3 distinct Conventional Commit options (short, scoped, action-oriented) matched to your repository's recent commit history—pick one, edit it, or write your own.
- 🧠 **Local & Private AI**: Runs locally using [Ollama](https://ollama.com/) (e.g., `qwen2.5-coder:7b` or `gpt-oss:20b-cloud`), keeping your code private.
- ⚡ **One-Command Workflow**: Replaces `git add`, `git commit`, `git merge`, and `git push` with a single command: `smartcommit`.
- 📁 **Auto-Detects Untracked Files**: Automatically stages brand-new files with `git add .`.
- 🔗 **Auto Upstream Setup**: Automatically links new local branches to GitHub on first push (`git push -u origin <branch>`).
- 📜 **Commit Logging**: Saves all commit history locally into `commit_history.csv` (with CSV formula-injection sanitization).

---

## 📋 Prerequisites

Before setting up the project, make sure you have the following installed:

1. **Git**: [Download Git](https://git-scm.com/downloads)
2. **Python 3.8+**: [Download Python](https://www.python.org/downloads/)  
   *(⚠️ **Important during Windows installation**: Check **"Add Python to PATH"**!)*
3. **Ollama**: [Download Ollama](https://ollama.com/download)  
   *(Allows you to run AI models locally on your CPU/GPU).*

---

## ⚙️ Step-by-Step Setup Guide

### Step 1: Download & Run a Local AI Model
Open your terminal and pull a free, 100% offline local model:

```bash
ollama pull qwen2.5-coder:7b
```
*(For lower RAM/VRAM machines, use `ollama pull qwen2.5-coder:3b` or `ollama pull qwen2.5-coder:1.5b`. If you don't have Ollama, then you can replace that with a Gemini API key [from Google AI Studio])*

---

### Step 2: Clone the Repository
```bash
git clone https://github.com/anikdey72196-ops/Smart-commit-mesenger.git
cd "Smart commit mesenger"
```

---

### Step 3: Verify Zero-Dependency Setup
No `pip install` is needed. Verify everything works:
```bash
python Logic/code.py --help
```

---

### Step 4: Create Environment File (`.env`)
Copy `.env.example` to `.env`:

**Windows:**
```cmd
copy .env.example .env
```

**macOS / Linux:**
```bash
cp .env.example .env
```

Update `.env` with your preferred model and settings:
```env
OLLAMA_MODEL=qwen2.5-coder:7b
OLLAMA_HOST=http://127.0.0.1:11434
OLLAMA_NUM_PREDICT=1024
OLLAMA_TIMEOUT=60
```

---

## 🌐 Access `smartcommit` from ANY Folder

### Option A: Windows (System PATH - Recommended)
1. Press `Win + R`, type `sysdm.cpl`, and press **Enter**.
2. Go to the **Advanced** tab -> **Environment Variables**.
3. Under **User variables**, select `Path` and click **Edit**.
4. Click **New** and paste the full folder path where `smartcommit.bat` lives (e.g., `C:\Users\YourName\Documents\Smart commit mesenger`).
5. Click **OK** and restart your terminal. You can now run `smartcommit` in **any** Git repository!

### Option B: Windows (PowerShell Profile)
Open PowerShell and run `notepad $PROFILE`, then add:
```powershell
function smartcommit { & "C:\path\to\Smart commit mesenger\venv\Scripts\python.exe" "C:\path\to\Smart commit mesenger\Logic\code.py" $args }
```

### Option C: macOS / Linux (Bash / Zsh Alias)
Add this to `~/.zshrc` or `~/.bashrc`:
```bash
alias smartcommit='python3 "/path/to/Smart commit mesenger/Logic/code.py"'
```
Then run `source ~/.zshrc` or `source ~/.bashrc`.

---

## 🎯 How to Use

1. Open your terminal in **any** Git-managed project directory.
2. Make your code changes or create new files.
3. Run:
   ```bash
   smartcommit
   ```
4. **Teammate Sync & Branch Prompt**:
   - If teammates pushed new commits to the remote, `smartcommit` notifies you and offers to merge them first.
   - It shows your active branch and lets you keep it, `(s)witch` branches, create a `(n)ew` branch, or `(m)erge` another branch.
5. **Security Scan & AI Commit Options**:
   - Scans your diff for secrets or debug statements.
   - Displays diff stats and generates 3 Conventional Commit options:
     ```text
     ✨ AI Suggested Commit Messages:
       [1] feat(auth): add JWT token validation for user login
       [2] feat: implement secure user authentication
       [3] refactor: clean up login verification logic
       [e] Edit / Enter custom message
       [c] Cancel commit
     ```
6. **Target Branch & Push**:
   - Choose `1`, `2`, `3`, `e` (custom), or `c` (cancel).
   - Confirm whether to push to your current branch, specify `(o)ther` remote branch, or `(s)kip` pushing.
   - If a teammate pushed while you were committing, `smartcommit` catches the collision, offers to merge their commits, and retries the push.

### CLI Flags
- `smartcommit -y` / `--yes` : Skip confirmations and auto-select the first commit option.
- `smartcommit --dry-run` : Show generated commit messages without committing or pushing.
- `smartcommit -b <branch>` / `--branch <branch>` : Switch to an existing branch before committing.
- `smartcommit -B <branch>` / `--new-branch <branch>` : Create and switch to a new branch before committing.
- `smartcommit -m [branch]` / `--merge [branch]` : Launch the **Merging Agent** to merge a branch into your current branch.
- `smartcommit --sync` / `--pull` : Sync and merge incoming teammate commits from remote.
- `smartcommit --no-sync` / `--skip-sync` : Skip checking remote for teammate commits.
- `smartcommit --target-branch <branch>` : Push commits to a specific remote branch.
- `smartcommit --no-verify` / `--skip-security` : Bypass the pre-commit security and secret scan.

---

## ❓ Troubleshooting

- **`smartcommit` is not recognized as a command**:
  Ensure you added the `Smart commit mesenger` directory to your system `PATH` or shell profile, and restart your terminal.
- **Connection refused / Ollama not responding**:
  Make sure Ollama is running (`ollama serve` or in your system tray). On Windows, if `OLLAMA_HOST` is set to `0.0.0.0`, use `http://127.0.0.1:11434` in `.env`.
- **HTTP 402 Payment Required**:
  Cloud models like `gpt-oss:20b-cloud` require Ollama Cloud credits. Switch to a free local model such as `qwen2.5-coder:7b` in `.env`.
- **`.git/index.lock` Permission Denied (Windows / OneDrive)**:
  Cloud sync tools (OneDrive) or editor Git extensions can briefly lock `.git/index`. `smartcommit` automatically retries up to 3 times; if it persists, pause OneDrive syncing or remove stale `.git/index.lock`.
- **Not a git repository**:
  Run `git init` first in the project directory where you want to commit.

---

## 📜 License
MIT License. Feel free to fork, customize, and share!
