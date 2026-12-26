# NanoCode

Lightweight local bridge for browser vibe coding (**DeepSeek**, **ChatGPT (BETA)**, **Claude (BETA)**).
Turns free web AI chats into an autonomous coding agent with local PC access — **no API keys or token billing required**.

## Features
- **Zero API keys**: works directly in your browser.
- **Mel / Turbo modes**:
  - **Mel mode**: asks for confirmation (`Allow` / `Deny`) before running each command.
  - **Turbo mode**: executes commands automatically.
- **Liquid Glass UI**: clean frosted-glass interface for both the extension and local Bridge (`http://127.0.0.1:8765/`).
- **One-click Python installer**: `InstallPython.bat` automatically installs Python 3 and adds it to `PATH`.

## Quick Start
1. Download and extract `NanoCode.zip`.
2. If Python 3 is not installed, run **`InstallPython.bat`**.
3. Open `edge://extensions` (or `chrome://extensions`), enable **Developer mode**, click **Load unpacked**, and select the `extension` folder.
4. Run **`Start.bat`** (keep the console window open).
5. Open a new chat in DeepSeek / ChatGPT / Claude and click **Start NanoCode** in the top-right corner.
