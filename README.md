# Your Daily AI Bread

**Beyond reading. Towards understanding.**

Your Daily AI Bread is a locally hosted, AI-assisted Bible study and interactive learning application designed to help users explore Scripture, deepen their biblical understanding and test their knowledge.

**Current release:** v0.1.3 RC4

## Key Features

- **AI Bible Study** — Explore biblical passages, historical context and theological concepts using NVIDIA-powered AI.
- **Bible Quiz** — Test your knowledge across Beginner, Intermediate and Expert difficulty levels.
- **Interactive Learning** — Earn experience points, track progress, participate in daily challenges and revise previous questions.
- **Study Exports** — Export questions and answers in PDF, Word, Markdown and plain text formats.
- **Model Selection** — Discover and select available NVIDIA AI models.
- **Secure Credential Management** — Session-only API credentials by default, with optional secure persistent storage.
- **Local Hosting** — Runs on your own computer or virtual machine with HTTPS enabled by default.

## Requirements

- Ubuntu Linux
- Internet connection for installation and AI functionality
- Administrator privileges for installing system dependencies
- NVIDIA API key for AI-assisted Bible study

Bible quizzes do not require an NVIDIA API key.

## Installation

Download `setup-daily-ai-bread-v0.1.3-rc4.sh` from this repository and run:

```bash
bash setup-daily-ai-bread-v0.1.3-rc4.sh
```

The standalone installer configures the required dependencies, Python virtual environment, application files and HTTPS certificates.

The default installation directory is:

```text
~/projects/your-daily-ai-bread/
```

## Getting Started

Launch the application:

```bash
cd ~/projects/your-daily-ai-bread
bash start.sh
```

The application starts in the background and automatically opens your browser when a graphical desktop is available.

Alternatively, access it at:

**https://localhost:3777**

### Configure NVIDIA AI

1. Obtain an API key from [NVIDIA Build](https://build.nvidia.com/).
2. Open **NVIDIA AI configuration** in the application.
3. Enter your API key and select **Apply API key**.
4. Select **Refresh model catalogue**.
5. Choose an available AI model and test the selected model.
6. Start exploring Scripture.

To retain your API key across sessions, select **Remember API key securely on this device** before applying it.

## Application Management

Run the following commands from the installation directory:

| Command | Purpose |
|---|---|
| `bash start.sh` | Start the application |
| `bash stop.sh` | Stop the application |
| `bash restart.sh` | Restart the application |
| `bash status.sh` | Check application status |
| `bash start.sh --no-browser` | Start without opening a browser |

### Access from a Remote Virtual Machine

Establish an SSH tunnel from your local computer:

```bash
ssh -N -L 3777:127.0.0.1:3777 username@VM_IP
```

Then open `https://localhost:3777` in your browser.

Your browser may require the virtual machine's public certificate authority certificate to be trusted. Never transfer the private CA key.

## Security and Privacy

Your Daily AI Bread adopts a secure-by-default approach:

- HTTPS enabled by default.
- Application access restricted to localhost by default.
- API credentials retained in session memory unless explicitly saved.
- Persistent credentials stored using the operating system's secure credential store.
- Previously saved credentials are never repopulated into the input field.
- Secure credential storage and deletion verification.
- No plaintext API key storage or insecure storage fallback.
- Local storage of Bible quiz progress.

Although the application is locally hosted, AI-assisted Bible study questions are transmitted to NVIDIA for processing. Avoid submitting sensitive personal or confidential information.

The application is intended for personal use and is not designed for direct exposure to the public internet.

## Upgrading

Stop the existing application and run the latest installer. Do not delete the existing installation directory.

Back up important local data before upgrading.

## Important Notes

Your Daily AI Bread is a development prototype. AI-generated answers are not yet grounded in a local Scripture database and may contain inaccuracies, incorrect references or theological interpretations that differ across Christian traditions.

Always verify biblical references independently.

The application is intended to complement, not replace, personal Scripture reading, prayer and theological study.

---

*Beyond reading. Towards understanding.*
