# Your Daily AI Bread

**Beyond reading. Towards understanding.**

Your Daily AI Bread is a locally hosted, AI-assisted Bible study and interactive learning application designed to help users explore Scripture, deepen their biblical understanding and test their knowledge.

**Current release:** v0.1.3 RC8

## Key Features

- **AI Bible Study** — Explore Scripture, historical context and theological concepts using NVIDIA-hosted AI models.
- **Bible Quiz** — Test your biblical knowledge across Beginner, Intermediate and Expert difficulty levels.
- **Interactive Learning** — Earn experience points, track progress and participate in daily challenges.
- **Study Exports** — Export questions and answers in PDF, Word, Markdown and plain text formats.
- **Dynamic Model Discovery** — Access compatible NVIDIA-hosted AI models, including reasoning models such as Qwen.
- **Adjustable Response Settings** — Configure token allowances, response presets and request timeouts directly from the Bible Study page.
- **Incomplete Response Recovery** — Retry incomplete answers with a higher token allowance.
- **Secure Credential Management** — Session-only credentials by default, with optional secure persistent storage.
- **Local Hosting** — HTTPS enabled by default.

## Requirements

- Ubuntu Linux
- Internet connection for installation and AI functionality
- Administrator privileges for installing dependencies
- NVIDIA API key for AI-assisted Bible study

Bible quizzes do not require an API key.

## Installation

Download `setup-daily-ai-bread-v0.1.3-rc8.sh` from this repository and run:

```bash
bash setup-daily-ai-bread-v0.1.3-rc8.sh
```

The standalone installer configures the application, dependencies and HTTPS certificates.

Upon successful installation, the application automatically starts and opens your browser when a local graphical desktop is available.

**Default installation directory:** `~/projects/your-daily-ai-bread/`

**Application URL:** https://localhost:3777

## Getting Started

### Configure NVIDIA AI

1. Obtain an API key from [NVIDIA Build](https://build.nvidia.com/).
2. Open **NVIDIA AI Configuration**.
3. Enter your API key and select **Apply API key**.
4. Refresh the model catalogue.
5. Select and test an AI model.
6. Navigate to **AI Bible Study**.

Contextual guidance is provided within the application.

### Response Settings

Adjust response settings directly from the AI Bible Study page.

| Preset | Output token allowance |
|---|---:|
| Quick | 4,096 |
| Standard (default) | 8,192 |
| Deep | 16,384 |
| Custom | Up to 32,768 |

The default request timeout is 180 seconds.

Reasoning models may require larger token allowances to produce complete answers. Actual limits depend on the selected model.

## Application Management

Run the following commands from the installation directory:

```bash
cd ~/projects/your-daily-ai-bread
```

| Command | Purpose |
|---|---|
| `bash start.sh` | Start the application |
| `bash stop.sh` | Stop the application |
| `bash restart.sh` | Restart the application |
| `bash status.sh` | Check application status |
| `bash start.sh --no-browser` | Start without opening a browser |

### Remote Virtual Machine Access

Establish an SSH tunnel from your local computer:

```bash
ssh -N -L 3777:127.0.0.1:3777 username@VM_IP
```

Open https://localhost:3777 in your browser.

Your browser may require the virtual machine's public certificate authority certificate to be trusted. Never transfer the private CA key.

## Security and Privacy

- HTTPS and localhost binding enabled by default.
- Session-only API credential management by default.
- Optional persistent credential storage using the operating system's secure credential store.
- Previously saved credentials are never repopulated into the input field.
- No plaintext API key storage or insecure storage fallback.
- Bible quiz progress is stored locally.

Although the application is locally hosted, AI-assisted Bible study questions are transmitted to NVIDIA for processing. Avoid submitting sensitive or confidential information.

The application is intended for personal use and is not designed for direct exposure to the public internet.

## Upgrading

Stop the existing application and run the latest installer. Do not delete the existing installation directory.

Back up important local data before upgrading.

## Important Notes

Your Daily AI Bread is a development prototype. AI-generated answers are not yet grounded in a local Scripture database and may contain inaccuracies or differing theological interpretations.

Always verify biblical references independently.

The application is intended to complement, not replace, personal Scripture reading, prayer and theological study.

---

*Beyond reading. Towards understanding.*
