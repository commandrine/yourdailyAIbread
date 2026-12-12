Your Daily AI Bread
Beyond reading. Towards understanding.

Your Daily AI Bread is a locally hosted, AI-assisted Bible study and interactive learning platform designed to help users explore Scripture, deepen their understanding and develop biblical knowledge at their own pace.

It combines NVIDIA-hosted AI models with offline Bible quizzes, local learning progress and downloadable study notes. The application is designed for personal use on Ubuntu, with privacy-conscious credential management and HTTPS enabled by default.

Current release: v0.1.3 RC2 (port 3777) — working development prototype.
Features
AI-assisted Bible study
- Ask questions about Scripture, biblical history and theological concepts.
- Discover available NVIDIA NIM models dynamically and select a model for inference.
- Configure output token limits and view response time and token usage.
- Receive responses in British English, with instructions to distinguish biblical text, historical evidence and theological interpretation.
- Export the question and answer as PDF, Word, Markdown or plain text, with optional model and response statistics.
Interactive Bible quizzes
- 30 curated questions across Beginner, Intermediate and Expert difficulty levels, with a Mixed option.
- Quick (5), Standard (10), Extended (up to 20), Daily Challenge and Revision modes, subject to the available question pool.
- Randomised question selection and answer order, with a consistent daily challenge for each difficulty.
- Scripture references and explanations after each answer.
- Local experience points (XP), accuracy, answer history and a basic achievement.
- Offline quiz functionality without an NVIDIA API key.
Architecture
Component	Technology
Application interface	Streamlit / Python
AI inference	NVIDIA NIM via OpenAI-compatible SDK
Learning progress	SQLite
Credential storage	Session memory; optional OS Secret Service via Python keyring
Local HTTPS	mkcert and Streamlit TLS
Document exports	python-docx, ReportLab, Markdown and plain text
Deployment	Standalone Bash installer and Python virtual environment


The application runs locally; AI questions are sent to NVIDIA for processing. Quiz attempts are stored locally in data/quiz.sqlite3. No local language model or full Scripture database is included in this release.
Installation
Requirements
- Ubuntu desktop or Ubuntu VM with Bash, Python 3 and sudo access for package installation.
- Internet access for installation and AI inference.
- An NVIDIA API key for AI study (optional for offline quizzes).
- A web browser; an SSH client if accessing a VM remotely.
Set up the application
Download setup-daily-ai-bread-v0.1.3-rc2-port3777.sh from this repository or its release assets, then run it as your normal user (not root):
cd ~/Downloads
bash setup-daily-ai-bread-v0.1.3-rc2-port3777.sh
The installer installs system dependencies, creates a Python virtual environment, deploys the application, provisions local TLS certificates and runs basic regression tests. No Docker or API key is required during installation.
cd ~/projects/your-daily-ai-bread
bash start.sh
Open https://localhost:3777 in your browser.
Configure AI access
1. Obtain an API key from NVIDIA Build.
2. Open AI Connection Settings, enter the key and select Test Connection.
3. Select an available model and use Test selected model to verify inference access.
4. Enter a Bible study question and select Explore Scripture.
Keys are session-only by default. Optionally select Remember API key securely on this device if a compatible OS Secret Service is available. Model catalogue access does not guarantee inference access; provider limits and model availability may vary.
HTTPS and VM access
The application listens on 127.0.0.1 and uses HTTPS by default. The installer uses mkcert to create a local certificate for localhost and loopback addresses.

For an Ubuntu VM, establish an SSH tunnel from the computer running your browser:
ssh -N -L 3777:127.0.0.1:3777 username@VM_IP
Then open https://localhost:3777 on that computer.

If the browser does not trust the VM's local CA, copy only its public certificate:
scp username@VM_IP:~/projects/your-daily-ai-bread/tls/browser-trust-ca.pem ~/Downloads/
Compare the SHA-256 fingerprint with the original on the VM through a trusted channel before importing:
openssl x509 -in ~/Downloads/browser-trust-ca.pem -noout -fingerprint -sha256
On an Ubuntu browser host, the verified CA can be added to the system trust store:
sudo cp ~/Downloads/browser-trust-ca.pem /usr/local/share/ca-certificates/daily-ai-bread-ca.crt
sudo update-ca-certificates
Restart the browser; some browsers require a separate certificate import. Never copy the CA private key. Trusting a CA grants broad certificate-signing trust; only trust a CA you control and remove that trust when no longer required.

To renew or reprovision certificates, stop the application and run bash configure-tls.sh.
Application management
Run these commands from ~/projects/your-daily-ai-bread:
Command	Purpose
bash start.sh	Start the application in the foreground
bash stop.sh	Stop the application and verify port release
bash restart.sh	Stop and relaunch in the foreground
bash status.sh	Check application status
bash configure-tls.sh	Provision or renew TLS certificates


Check the listening port before or after shutdown:
ss -ltnp 'sport = :3777'
No LISTEN entry means there is no TCP listener on that port. For VM deployments, check inside the VM; the SSH tunnel may still listen on the browser host.
Custom port
Stop the application and edit runtime.conf:
PORT=3777
Choose an available port from 1024 to 65535 and restart. Update the browser URL and SSH tunnel accordingly. The installer preserves an existing port configuration on upgrade. For local troubleshooting only, HTTP can be explicitly enabled with DAILY_AI_BREAD_HTTPS=0 bash start.sh.
Upgrading
Stop the existing application and run the new installer in place. Back up the learning database while the app is stopped if you wish to retain progress. Do not delete the project directory. Existing quiz data, runtime configuration and saved OS credentials are retained by the current installer. Legacy plaintext .env credentials require explicit migration or removal through the UI.
Security and privacy
- Localhost-only binding, HTTPS by default and disabled Streamlit usage statistics.
- Masked API key entry; session-only storage by default and optional Secret Service storage where available.
- Separate controls to clear the active key or remove a saved key.
- Fixed official NVIDIA endpoint (https://integrate.api.nvidia.com/v1), TLS verification and no automatic redirects.
- Sanitised connection errors and active-key redaction in study results and exports.
- Study exports are generated in memory for download rather than automatically written to server files.
- No plaintext API key is required or written by the installer. Legacy plaintext entries are removed only with user consent; removal is not secure disk erasure.
This is a single-user development prototype, not a hardened public web service. HTTPS does not protect against a compromised host, and session memory is not guaranteed to be securely erased. Questions are processed by NVIDIA; avoid submitting sensitive personal information. Review exports before sharing.

Do not commit .env, .env.*, .venv/, tls/, data/, logs, runtime configuration or private keys to GitHub. The installer creates ignore rules for local runtime files, but review staged changes before publishing.
Testing
The installer runs basic automated checks. To repeat the regression tests:
cd ~/projects/your-daily-ai-bread
.venv/bin/python -m unittest test_release -v
Manual acceptance testing should cover HTTPS trust, NVIDIA authentication and inference, credential clearing and persistence, all export formats, quiz randomisation and progress persistence, and graceful shutdown. The current build has been reported working on Ubuntu; this is not a comprehensive security audit or compatibility certification.
Current limitations
- AI responses are not yet grounded in a local Scripture database and may contain inaccurate references or interpretations. Verify them independently against Scripture.
- The initial quiz bank contains 30 questions; longer quizzes are limited by the available pool.
- PDF and Word exports preserve text but do not reproduce all Markdown styling; PDF font coverage is limited.
- Secure credential persistence depends on an available OS Secret Service; headless systems may require session-only use.
- Model availability, latency and usage limits depend on NVIDIA.
Roadmap
Planned milestone	Focus
v0.1.4	Expanded curated question bank
v0.1.5	Enhanced gamification and learning dashboard
v0.2.0	Local searchable Bible database
v0.3.0	Scripture-grounded AI responses using retrieval-augmented generation (RAG)
v0.3.1	Scripture-grounded intelligent quizzes
v0.4.0	Structured study and devotional programmes
v0.5.0	Visual Bible exploration: timelines, maps and genealogies
v0.6.0	Portable deployment and distribution


These are proposed milestones, not committed release dates.
Responsible use
Your Daily AI Bread is intended to support, not replace, personal Scripture reading, prayer, thoughtful reflection or guidance from trusted Christian communities. Quiz scores measure biblical knowledge, not faith or spiritual maturity.
Licence
A project licence has not yet been specified. Refer to the repository's licence terms once published.
