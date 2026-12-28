# Privacy

VerdictIR has no telemetry. Data goes only from your machines and your Wazuh manager to your own server.

- **Sent by the agent**: activity related to one alert, such as commands, file paths, user names, connections and file hashes. File contents are never sent; scripts are checked on the machine and only the names of warning signs are sent. For log alerts it also sends the facts that were asked for: the package state and hash of a named file, the owner program of a port, the number of an account, and counts of failed and successful sign-ins.
- **Sent while watching** (agent 0.7 and newer): the agent looks at all program starts, file changes and connections on the machine itself. Only suspicious events, the steps that led to them and what the same programs did next are sent. The rest never leaves the machine. An admin can turn this off for all machines on the **Attack stories** page.
- **Kept on the machine**: which destinations it contacted in the last weeks, so a new one can be noticed. The server only learns whether a destination is new.
- **Masked**: passwords, tokens, private keys and login details in web addresses. Masking uses patterns, so an unusual format can be missed.
- **Kept**: 30 days for alerts, evidence and attack stories, 365 days in the Enterprise edition. An uploaded log file is not kept, only its name, size, checksum, uploader, counts and alerts, until someone deletes them or the same time is over. Trusted activity, users and audit log stay until you remove the data folder.
- **Data folder**: `%LOCALAPPDATA%\VerdictIR\server` on Windows, `~/.local/share/verdictir/server` on Linux. Installations from before the new name keep `Proofence\server` and `~/.local/share/proofence`.
