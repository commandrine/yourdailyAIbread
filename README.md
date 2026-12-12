# Your Daily AI Bread

**Beyond reading. Towards understanding.**

Your Daily AI Bread is a locally hosted, AI-assisted Bible study and
interactive learning platform designed to help users explore Scripture,
deepen their understanding and develop biblical knowledge at their own pace.

The platform combines NVIDIA-hosted AI models with offline Bible quizzes,
gamified learning, downloadable study notes and security-conscious
application design.

**Current release:** v0.1.3 RC3

## Features

### AI-assisted Bible study

- Explore Scripture, biblical history and theological concepts.
- Dynamic discovery and selection of NVIDIA NIM models.
- Configurable output token limits.
- Response time and token usage statistics.
- British English responses.
- Export questions and answers in PDF, Word, Markdown and plain text.
- Optional AI model and response metadata in exported documents.

### Interactive Bible quizzes

- Beginner, Intermediate, Expert and Mixed difficulty levels.
- Initial question bank of 30 curated Bible questions.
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
- API credential redaction in responses and exports.
- Local storage of quiz progress.
- Disabled Streamlit usage statistics.

### Application management

- Standalone Ubuntu installation script.
- Background application execution.
- Automatic browser launching on graphical desktops.
- Support for headless and SSH deployments.
- Startup health checks.
- Process identity verification.
- Duplicate instance prevention.
- Configurable listening port.
- Graceful shutdown and port-release verification.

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
- A modern web browser.
- NVIDIA API key for AI-assisted Bible study.

An NVIDIA API key is not required for installation or offline
Bible quizzes. Docker is not required.

### Step 1: Download the installer

Download the standalone installation script from this repository:

[setup-daily-ai-bread-v0.1.3-rc3.sh](./setup-daily-ai-bread-v0.1.3-rc3.sh)

### Step 2: Install the application

Run the installer as a normal user:

```bash
cd ~/Downloads
bash setup-daily-ai-bread-v0.1.3-rc3.sh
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

### Step 3: Launch the application

```bash
cd ~/projects/your-daily-ai-bread
bash start.sh
```

The startup script launches the application in the background,
performs a health check and returns control to the terminal.

On supported graphical desktops, the default browser is
automatically launched.

The application is accessible at:

https://localhost:3777

The terminal does not need to remain open while the application
is running.

To launch without automatically opening a browser:

```bash
bash start.sh --no-browser
```

### Step 4: Configure AI access

1. Obtain an API key from [NVIDIA Build](https://build.nvidia.com/).
2. Open the application's AI connection settings.
3. Enter your NVIDIA API key.
4. Test the connection.
5. Select an available AI model.
6. Start exploring Scripture.

API keys are retained in session memory by default.
Optional secure persistence is available on supported systems.

## HTTPS implementation

Your Daily AI Bread uses mkcert to provision locally trusted TLS
certificates and enables HTTPS by default.

| Setting | Default |
| --- | --- |
| Protocol | HTTPS |
| Listening address | 127.0.0.1 |
| Listening port | 3777 |
| Application URL | https://localhost:3777 |

The application is not directly exposed to external network interfaces.

### Accessing an Ubuntu virtual machine

If the application is installed inside a virtual machine, establish
an SSH tunnel from the computer running your browser:

```bash
ssh -N -L 3777:127.0.0.1:3777 username@VM_IP
```

Replace `username` and `VM_IP` with the appropriate values.

Access the application at:

https://localhost:3777

When launched through SSH, the startup script displays the application
URL instead of attempting to open a browser inside the VM.

### Certificate trust for remote access

If the browser does not trust the certificate authority generated
inside the VM, copy its public CA certificate to the computer running
the browser:

```bash
scp username@VM_IP:~/projects/your-daily-ai-bread/tls/browser-trust-ca.pem ~/Downloads/
```

Verify the certificate's SHA-256 fingerprint against the original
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

Only trust a certificate authority that you control and have verified.
Installing a CA certificate grants broad certificate-signing trust.

Never transfer or disclose the CA private key.

## Application management

Run the following commands from the application directory:

```bash
cd ~/projects/your-daily-ai-bread
```

| Command | Function |
| --- | --- |
| `bash start.sh` | Start in the background and launch the browser |
| `bash start.sh --no-browser` | Start without launching the browser |
| `bash stop.sh` | Gracefully stop the application |
| `bash restart.sh` | Stop and relaunch the application |
| `bash status.sh` | Check application process and port status |
| `bash configure-tls.sh` | Provision or renew TLS certificates |

### Starting the application

The startup mechanism includes:

- Configuration validation.
- HTTPS certificate checks.
- Port availability checks.
- Duplicate instance prevention.
- Background process execution.
- Process identity tracking.
- Application readiness checks.
- Automatic browser launching where supported.

### Stopping the application

```bash
bash stop.sh
```

The shutdown mechanism verifies the application process before
requesting graceful termination.

It also checks whether the configured listening port has been
released and reports unsuccessful shutdown attempts.

The shutdown mechanism is designed to avoid terminating unrelated
applications or other Streamlit instances.

### Verifying port release

To manually check whether port 3777 is occupied:

```bash
ss -ltnp 'sport = :3777'
```

No LISTEN entry indicates that there is no TCP listener on port 3777.

For VM deployments, perform this check inside the VM. An active SSH
tunnel may continue to occupy the port on the browser host.

### Customising the listening port

Stop the application and edit the runtime configuration:

```bash
nano ~/projects/your-daily-ai-bread/runtime.conf
```

The default port setting is:

```ini
PORT=3777
```

Change the port to an available port between 1024 and 65535,
then restart the application.

Update the browser URL and SSH tunnel accordingly.

## Upgrading

Stop the application before running a newer installer:

```bash
cd ~/projects/your-daily-ai-bread
bash stop.sh
```

Run the new installer without deleting the existing application
directory.

The upgrade process is designed to preserve:

- Quiz history and learning progress.
- Experience points and achievements.
- Runtime configuration.
- Existing TLS certificates.
- Securely stored API credentials.

Back up the local learning database while the application is stopped
before performing an upgrade.

Session-only API credentials will need to be entered again after
restarting the application.

## Data storage and privacy

Quiz history and learning progress are stored locally using SQLite.

AI-assisted study questions are sent to NVIDIA for processing.
The platform does not perform AI inference locally.

Study exports are generated locally for download rather than
automatically saved to application server files.

Users should avoid submitting sensitive personal information to
external AI services and review exported content before sharing it.

### Secure API key management

The application supports two credential management modes.

#### Session-only mode (default)

- API credentials are retained in application session memory.
- Credentials are not intentionally persisted to disk.
- Users can clear the active API key.
- Credentials must be entered again in a new application session.

#### Secure persistence mode (optional)

- API credentials are stored using a compatible operating system
  Secret Service through Python keyring.
- Secure persistence requires explicit user consent.
- Saved credentials can be removed through the application interface.
- If secure credential storage is unavailable, users can continue
  using session-only mode.

The installer does not require or write plaintext API keys.

Legacy plaintext credentials require explicit migration or removal
through the application interface.

### Security considerations

Your Daily AI Bread is a single-user development prototype,
not a hardened public-facing web service.

HTTPS and secure credential management reduce certain risks but
do not protect against a compromised operating system.

Session memory is not guaranteed to be securely erased.

Do not commit the following to GitHub:

- API credentials.
- Private TLS keys.
- Certificate authority private keys.
- Local databases containing personal learning history.
- Sensitive runtime configuration.
- Python virtual environments.

## Testing and validation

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
- Background application execution.
- Graceful shutdown and port release.

Application startup and shutdown in RC3 have been successfully
validated on Ubuntu.

The application has not undergone a comprehensive security audit.

## Release history

### v0.1.3 RC3 — Application lifecycle enhancements

- Introduced background application execution.
- Added automatic browser launching on graphical desktops.
- Added startup health checks.
- Improved process identity verification.
- Improved duplicate instance prevention.
- Fixed unreliable application shutdown.
- Improved graceful termination and port-release verification.
- Retained HTTPS and the default listening port of 3777.
- Retained secure API key management, Bible quizzes and study exports.

### v0.1.3 RC2 — Security and usability enhancements

- Enabled HTTPS by default.
- Introduced automatic TLS certificate provisioning.
- Introduced configurable listening ports.
- Adopted port 3777 as the default.
- Improved AI response loading indicators.
- Added PDF, Word, Markdown and plain text study exports.
- Added application management scripts.

### v0.1.3 RC1 — Secure credentials and interactive learning

- Introduced session-only API key management.
- Added optional secure credential persistence.
- Added legacy plaintext credential migration.
- Introduced offline Bible quizzes.
- Added randomised questions and answer positions.
- Introduced experience points and persistent learning history.

### v0.1.1 — AI integration

- Introduced NVIDIA NIM integration.
- Added dynamic AI model discovery.
- Added model selection and configurable output token limits.
- Introduced AI-assisted Bible study.

## Current limitations

- AI responses are not yet grounded in a local Scripture database.
- AI-generated interpretations and references may be inaccurate
  and should be independently verified.
- The initial quiz bank contains 30 questions.
- PDF and Word exports do not reproduce all Markdown formatting.
- Secure credential persistence depends on operating system support.
- AI model availability, response time and usage limits depend on NVIDIA.
- The application is currently designed for Ubuntu deployments.
- Comprehensive security auditing has not yet been performed.

## Responsible use

Your Daily AI Bread is intended to complement, not replace,
personal Scripture reading, prayer, thoughtful reflection
and guidance from trusted Christian communities.

AI-generated responses should be independently verified against
Scripture. The application does not claim divine authority or
replace pastoral guidance.

Quiz scores measure biblical knowledge, not faith or spiritual maturity.

## Licence

A project licence has not yet been specified.

---

**Your Daily AI Bread**

*Beyond reading. Towards understanding.*
