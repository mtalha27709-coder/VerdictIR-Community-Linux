<div align="center">

<img src="assets/hero-linux.png" width="100%" alt="VerdictIR Community for Linux. Is this alert real? Here is the proof.">

<br><br>

[![Release](https://img.shields.io/github/v/release/mtalha27709-coder/VerdictIR-Community-Linux?style=for-the-badge&label=release&color=E07365&labelColor=0D2123)](https://github.com/mtalha27709-coder/VerdictIR-Community-Linux/releases/latest)
[![Install test](https://img.shields.io/github/actions/workflow/status/mtalha27709-coder/VerdictIR-Community-Linux/release.yml?style=for-the-badge&label=install%20test&labelColor=0D2123)](https://github.com/mtalha27709-coder/VerdictIR-Community-Linux/actions/workflows/release.yml)
![Platform](https://img.shields.io/badge/platform-Linux-508B8B?style=for-the-badge&labelColor=0D2123)
![Agent](https://img.shields.io/badge/agent-read--only-7FBDB9?style=for-the-badge&labelColor=0D2123)
![Price](https://img.shields.io/badge/community-free-E8CBA9?style=for-the-badge&labelColor=0D2123)

### [⬇ Download for Linux](https://github.com/mtalha27709-coder/VerdictIR-Community-Linux/releases/latest/download/VerdictIR-Community-Setup-Linux.run)

[Install](#install) · [Connect](#connect-your-machines-and-alerts) · [Screenshots](#screenshots) · [How it works](#how-it-works) · [Security](#security-and-privacy) · [Need the Windows version?](https://github.com/mtalha27709-coder/VerdictIR-Community-Windows)

</div>

<br>

**VerdictIR takes the alerts of Wazuh and Splunk, filters out repeats and noise, and checks the rest on the machine itself. Every alert it checks gets a verdict, a severity and a clear explanation with evidence.**

| Verdict | What it means |
|---|---|
| 🟢 **False positive** | The log or the machine shows an ordinary event, with no warning sign linked to it. |
| 🔴 **True positive** | An attack, a malicious command or a known weakness was found. |
| 🟡 **Needs review** | Not proven either way, with the reason. |

<img src="assets/overview.png" width="100%" alt="Overview page: incoming alerts, filtered alerts and verified alerts">

## What it does

| | |
|---|---|
| 🔎 **Evidence, not guesses** | See the program, its parent, the user, the file hash and the warning signs behind each verdict. |
| 🧭 **The whole story** | What happened before, the command itself, what followed, and what to do next. |
| 🌳 **Attack stories** | Agents watch their machines. Linked suspicious steps become one attack tree with a score and MITRE ATT&CK techniques. |
| 🔁 **Less noise** | Repeats and proven-harmless alerts leave the main list. Nothing is deleted, and the reason is always shown. |
| 📄 **Log file check** | Upload a log from Linux, Windows, AWS, Azure, Google Cloud, Cloudflare, Zeek, a firewall or a web server. |
| ✅ **Trusted activity** | Mark a known backup or scanner as safe once. If anything about it changes, the alert comes back. |
| 👥 **Users and roles** | Own accounts, sign-in codes by email, and an audit log. |
| 🛡️ **Read-only agent** | It never blocks, changes or deletes anything it checks. |
| 🏠 **Your data stays with you** | No telemetry, no cloud account. Data goes only to your own server. |

## Requirements

| | |
|---|---|
| **System** | Linux with systemd, such as Ubuntu 24.04, Debian 12 or Kali |
| **Python** | 3.11 or newer, with `venv` |
| **Rights** | A normal user account. Do not use `sudo` for the setup |
| **Internet** | Needed during the installation, for Python packages from pypi.org |
| **Alert source** | Wazuh or Splunk for live alerts. To try it, upload a log file |

## Install

### 1. Get the needed packages

```bash
sudo apt install python3-venv python3-tk
```

`python3-tk` is only for the setup window. Without it, the same steps appear in the terminal.

### 2. Download

```bash
curl -fLO https://github.com/mtalha27709-coder/VerdictIR-Community-Linux/releases/latest/download/VerdictIR-Community-Setup-Linux.run
curl -fLO https://github.com/mtalha27709-coder/VerdictIR-Community-Linux/releases/latest/download/SHA256SUMS.txt
```

### 3. Check the file (recommended)

```bash
sha256sum -c SHA256SUMS.txt
```

It must answer `OK`.

### 4. Install

```bash
sh VerdictIR-Community-Setup-Linux.run
```

Accept the license and choose **Install**. For a server without a screen, add `--text`.

### 5. Sign in for the first time

1. The setup shows a one-time password at the end. It is shown only once, so copy it.
2. Open `http://127.0.0.1:8440` and sign in as `admin`.
3. Set your own password. VerdictIR then offers to set up email and sign-in codes (2FA). You can do this later.

On a server without a screen, open a tunnel from your own computer first, then use the same address there:

```bash
ssh -L 8440:127.0.0.1:8440 user@server
```

VerdictIR runs as a service of your user. See how it is doing with:

```bash
systemctl --user status verdictir
journalctl --user -u verdictir
```

## Connect your machines and alerts

Open **Connect** in the dashboard and follow its three steps. Every command there already contains your own address and code. A step shows a tick when it really works.

<img src="assets/connect.png" width="100%" alt="The Connect page with its three steps">

1. **Let other computers reach this server.** This opens port 8443 with HTTPS.
2. **Connect a machine.** Choose Linux or Windows, create a connect code, and run the shown commands on that machine. This part needs administrator or root rights there, because the agent runs as a service.
3. **Connect an alert source.** Choose Wazuh, Splunk or another tool, and copy the shown settings.

The agents for Linux and Windows are inside VerdictIR. You do not need to download them separately.

> [!IMPORTANT]
> Do not open the port to the internet. From outside your network, use a VPN.

**No Wazuh or Splunk yet?** Open **Uploaded logs** and choose a log file, up to 20 MB. You see the result of a test before anything is imported.

## Screenshots

**One alert, with its evidence, risk score and next steps**

<img src="assets/alert.png" width="100%" alt="A true positive alert: a decoded command that opened a reverse shell, with evidence and next steps">

**One attack story, from the opened document to the outgoing connection**

<img src="assets/attack-story.png" width="100%" alt="An attack tree with six linked steps and a risk score of 100">

<table>
  <tr>
    <td width="50%"><b>All alerts</b><br><img src="assets/alerts.png" alt="List of alerts with severity, verdict and repeats"></td>
    <td width="50%"><b>Uploaded logs</b><br><img src="assets/uploaded-logs.png" alt="Upload of a log file"></td>
  </tr>
  <tr>
    <td width="50%"><b>Trusted activity</b><br><img src="assets/trusted.png" alt="Activities that an analyst trusted"></td>
    <td width="50%"><b>Sign in</b><br><img src="assets/sign-in.png" alt="Sign-in page"></td>
  </tr>
</table>

The screenshots show sample data.

## How it works

```mermaid
flowchart LR
    W["Wazuh, Splunk"] -- "alerts" --> D["1. Detect"]
    E["Other tools"] -- "events, checked by rules" --> D
    D --> N["2. Filter: repeats and noise"]
    N --> V{"3. Verify"}
    V <-- "read-only questions, evidence" --> A["Agent on the machine"]
    V --> F["🟢 False positive"]
    V --> T["🔴 True positive"]
    V --> R["🟡 Needs review"]
```

## Community and Enterprise

| | Community (this one) | Enterprise |
|---|---|---|
| Price | free | [ask me](https://www.linkedin.com/in/muhammad-talha-8617053b0/) |
| Machines with an agent | up to 5 | no limit |
| Alerts, evidence and stories are kept | 30 days | 365 days |
| Reports with cover, logo and signatures | no | yes |
| Everything else on this page | yes | yes |

## Update, reset, remove

<details>
<summary><b>Update to a new version</b></summary>
<br>

Run the new setup and choose to keep your data. Accounts, agents and connections keep working. Your data is in `~/.local/share/verdictir/server`.

</details>

<details>
<summary><b>Forgot the admin password</b></summary>
<br>

Run `~/.local/share/verdictir/app/bin/proofence reset-admin`.

</details>

<details>
<summary><b>Remove VerdictIR</b></summary>
<br>

```bash
sh ~/.local/share/verdictir/uninstall.sh
```

Your data stays. Add `--delete-data` to remove it too.

</details>

## Security and privacy

- No default passwords. Every installation creates its own keys and its own one-time password.
- The agent makes only outgoing connections, checks the exact certificate of the server, and accepts only signed, read-only tasks.
- Passwords and tokens in commands are masked on the machine and again on the server.
- No telemetry.

More in [security](SECURITY.md) and [privacy](PRIVACY.md).

## Good to know

- Each release is installed, started and removed on a clean Ubuntu 24.04 machine of GitHub before it is published. The badge above shows the result. Other distributions have not been tested yet.
- Watching for attack stories needs Sysmon on Windows for files and connections. It has been tested with recorded and sample events, not yet on many real machines.
- The Splunk connection has been tested with simulated calls, not yet inside a real Splunk.
- The rules are a small own set. Unknown kinds of alerts go to **Needs review**.
- A verdict helps a person decide. It does not guarantee that a computer is safe.

Found a problem? [Open an issue](https://github.com/mtalha27709-coder/VerdictIR-Community-Linux/issues). Please leave out real addresses, names and passwords.

## License

Copyright (c) 2026 Muhammad Talha. All rights reserved. VerdictIR Community is free to install and use, for yourself or inside your organization. It is not open source: you may not copy, share, sell or change it without written permission. Read the [license](LICENSE.txt) and the [third-party notices](THIRD_PARTY_NOTICES.md).

---

<div align="center">
<img src="assets/logo.svg" width="40" alt="VerdictIR logo"><br>
<b>VerdictIR</b> by <a href="https://www.linkedin.com/in/muhammad-talha-8617053b0/">Muhammad Talha</a><br>
<sub>Wazuh is a trademark of Wazuh, Inc. Splunk is a trademark of Splunk LLC. VerdictIR is an independent project.</sub>
</div>
