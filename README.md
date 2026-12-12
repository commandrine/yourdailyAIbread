# Your Daily AI Bread

**Beyond reading. Towards understanding.**

Your Daily AI Bread is a locally hosted, AI-assisted Bible study
and interactive learning platform designed to help users explore
Scripture, deepen their understanding and develop biblical
knowledge at their own pace.

The platform combines NVIDIA-hosted AI models with offline Bible
quizzes, gamified learning, downloadable study notes and
security-conscious application design.

**Current release:** v0.1.3 RC2

## Features

### AI-assisted Bible study

- Explore Scripture, biblical history and theological concepts.
- Dynamic discovery and selection of NVIDIA NIM models.
- Configurable output token limits.
- Response time and token usage statistics.
- British English responses.
- Export questions and answers in PDF, Word, Markdown and plain
  text formats.
- Optional AI model and response metadata in exports.

### Interactive Bible quizzes

- Beginner, Intermediate, Expert and Mixed difficulty levels.
- 30 curated Bible questions.
- Quick, Standard and Extended quizzes.
- Daily Challenge and Revision modes.
- Randomised questions and answer positions.
- Scripture references and answer explanations.
- Experience points (XP), accuracy and learning history.
- Offline functionality without an API key.

### Security and privacy

- HTTPS enabled by default.
- Localhost-only network binding.
- Session-only API key management by default.
- Optional secure credential storage using OS Secret Service.
- Masked API key entry.
- API key clearing and removal controls.
- Fixed official NVIDIA API endpoint with TLS verification.
- Sanitised API error messages.
- API credential redaction in study responses and exports.
- Local storage of quiz progress.
- Disabled Streamlit usage statistics.

## Technology stack

| Component | Technology |
| --- | --- |
| Application interface | Streamlit |
| Programming language | Python |
| AI inference | NVIDIA NIM |
| API integration | OpenAI-compatible SDK |
| Local database | SQLite |
| Credential management | Python keyring / Secret Service |
| HTTPS | mkcert / TLS |
| Document exports | python-docx / ReportLab |
| Deployment | Bash / Python virtual environment |

## Installation

### Requirements

- Ubuntu desktop or Ubuntu virtual machine.
- Internet connectivity for installation and AI inference.
- Sudo access for system dependency installation.
- NVIDIA API key for AI-assisted Bible study.
- A modern web browser.

An NVIDIA API key is not required for installation or offline
Bible quizzes. Docker is not required.

### Step 1: Download the installer

Download the following standalone installation script from
this repository:

`setup-daily-ai-bread-v0.1.3-rc2.sh`

### Step 2: Install

Run the installer as a normal user:

```bash
cd ~/Downloads
bash setup-daily-ai-bread-v0.1.3-rc2.sh
```

The installer handles:

- System dependency installation.
- Python virtual environment creation.
- Application deployment.
- Python dependency installation.
- Local HTTPS certificate provisioning.
- Basic automated regression tests.

The application is installed in:

```text
~/projects/your-daily-ai-bread/
```

### Step 3: Launch

```bash
cd ~/projects/your-daily-ai-bread
bash start.sh
```

Open the application in your browser:

https://localhost:3777

### Step 4: Configure AI access

1. Obtain an API key from [NVIDIA Build](https://build.nvidia.com/).
2. Open AI Connection Settings.
3. Enter your NVIDIA API key.
4. Test the connection.
5. Select an available AI model.
6. Start exploring Scripture.

API keys are retained in session memory by default. Optional
secure persistence is available on supported systems.

## HTTPS implementation

The application uses mkcert to provision locally trusted TLS
certificates and enables HTTPS by default.

| Setting | Default |
| --- | --- |
| Protocol | HTTPS |
| Listening address | 127.0.0.1 |
| Listening port | 3777 |
| Application URL | https://localhost:3777 |

The application is not directly exposed to external network
interfaces.

### Accessing an Ubuntu VM

If the application is installed inside a virtual machine,
establish an SSH tunnel from the computer running your browser:

```bash
ssh -N -L 3777:127.0.0.1:3777 username@VM_IP
```

Access the application at:

https://localhost:3777

### Certificate trust for remote access

If the browser does not trust the certificate authority
generated inside the VM, copy its public CA certificate to
the computer running the browser:

```bash
scp username@VM_IP:~/projects/your-daily-ai-bread/tls/browser-trust-ca.pem ~/Downloads/
```

Verify the certificate fingerprint against the original
certificate on the VM through a trusted channel:

```bash
openssl x509 -in ~/Downloads/browser-trust-ca.pem \
  -noout -fingerprint -sha256
```

On an Ubuntu browser host, install the verified certificate:

```bash
sudo cp ~/Downloads/browser-trust-ca.pem \
  /usr/local/share/ca-certificates/daily-ai-bread-ca.crt

sudo update-ca-certificates
```

Restart the browser. Some browsers may require a separate
certificate import.

Only trust a certificate authority that you control.
Never transfer or disclose the CA private key.

## Application management

Run the following commands from the application directory:

| Command | Function |
| --- | --- |
| `bash start.sh` | Start the application |
| `bash stop.sh` | Gracefully stop the application |
| `bash restart.sh` | Restart the application |
| `bash status.sh` | Check application status |
| `bash configure-tls.sh` | Provision or renew TLS certificates |

The application includes port-conflict detection and
port-release verification during shutdown.

To manually verify the listening port:

```bash
ss -ltnp 'sport = :3777'
```

No LISTEN entry indicates that there is no TCP listener
on port 3777.

For VM deployments, perform this check inside the VM.
The SSH tunnel may still occupy the port on the browser host.

### Customising the listening port

Stop the application and edit the runtime configuration:

```bash
nano ~/projects/your-daily-ai-bread/runtime.conf
```

The default configuration is:

```ini
PORT=3777
```

Change the port to an available port between 1024 and 65535,
then restart the application.

Update the browser URL and SSH tunnel accordingly.

## Upgrading

Stop the application before running a newer installer.

```bash
cd ~/projects/your-daily-ai-bread
bash stop.sh
```

Run the new installer without deleting the existing
application directory.

The upgrade process is designed to preserve:

- Quiz history and learning progress.
- Experience points and achievements.
- Runtime configuration.
- Existing TLS certificates.
- Securely stored API credentials.

Back up the learning database while the application is stopped
before performing an upgrade.

## Data storage and privacy

Quiz history and learning progress are stored locally in:

```text
data/quiz.sqlite3
```

AI-assisted study questions are sent to NVIDIA for processing.
The platform does not perform AI inference locally.

Study exports are generated locally for download rather than
automatically saved to application server files.

Users should avoid submitting sensitive personal information
to external AI services and review exported content before
sharing it.

### Secure API key management

The application supports two credential management modes:

**Session-only mode (default)**

API credentials are retained in application session memory
and are not intentionally persisted to disk.

**Secure persistence mode (optional)**

API credentials are stored using a compatible operating
system Secret Service through Python keyring.

If secure credential storage is unavailable, users can
continue using session-only mode.

The installer does not require or write plaintext API keys.
Legacy plaintext credentials require explicit migration
or removal through the application interface.

### Security considerations

Your Daily AI Bread is a single-user development prototype,
not a hardened public-facing web service.

HTTPS and secure credential management reduce certain risks
but do not protect against a compromised operating system.

Session memory is not guaranteed to be securely erased.

Do not commit API credentials, private TLS keys, local
databases or sensitive runtime configuration to GitHub.

## Testing

The installer performs basic automated regression tests.

To run the tests manually:

```bash
cd ~/projects/your-daily-ai-bread
.venv/bin/python -m unittest test_release -v
```

Manual acceptance testing should cover:

- Installation and application startup.
- HTTPS connectivity and certificate trust.
- NVIDIA authentication and model inference.
- Secure API key management.
- Question and answer exports.
- Quiz scoring and randomisation.
- Learning progress persistence.
- Graceful shutdown and port release.

The current release has been tested on Ubuntu but has not
undergone a comprehensive security audit.

## Current limitations

- AI responses are not yet grounded in a local Scripture
  database.
- AI-generated interpretations and references may be inaccurate
  and should be independently verified.
- The initial quiz bank contains 30 questions.
- PDF and Word exports do not reproduce all Markdown formatting.
- Secure credential persistence depends on operating system
  support.
- AI model availability, response time and usage limits
  depend on NVIDIA.

## Responsible use

Your Daily AI Bread is intended to complement, not replace,
personal Scripture reading, prayer, thoughtful reflection
and guidance from trusted Christian communities.

AI-generated responses should be independently verified
against Scripture.

Quiz scores measure biblical knowledge, not faith or
spiritual maturity.

## Licence

A project licence has not yet been specified.

---

**Your Daily AI Bread**

*Beyond reading. Towards understanding.*
