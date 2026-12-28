# Security

Report a vulnerability privately to [Muhammad Talha](https://www.linkedin.com/in/muhammad-talha-8617053b0/). Do not open a public issue.

## How VerdictIR protects itself

- The agent makes only outgoing HTTPS connections and pins the server's certificate.
- If the server moves, the agent asks the local network (UDP 8443) where it is. The server answers only a caller that knows its certificate fingerprint, and the agent sends its token only after it has checked that certificate.
- It accepts two read-only task types. Each task is signed (Ed25519), tied to one machine, expires, and works once.
- It never runs a command sent by the server. For log alerts the server may name files, packages, accounts, ports or an address to look up; the agent checks each name and uses fixed, read-only system tools.
- Wazuh requests carry an HMAC signature and a timestamp that is valid for 5 minutes.
- Connect codes work once, for 24 hours. The server stores only hashes of passwords, tokens and codes.
- Passwords are hashed with Argon2id. Ten wrong attempts lock an account for 15 minutes.
- The dashboard is reachable through the network port over HTTPS, with an account. An admin can turn this off on the Connect page. Opening the network and turning this on are possible only on the server computer.
- A password reset code goes only to the address that the user confirmed before. It works once, for 10 minutes, and the answer never tells whether the username and email were right.
- An uploaded log file is untrusted. Its name, size, first bytes, encoding and structure are checked before anything is read from it. It is never written to disk, unpacked or run. Only admins and analysts can upload, 30 times an hour, and each upload or refusal is in the audit log with a checksum. Deleting an uploaded file is for admins and its uploader, and is in the audit log too.
- Passwords and tokens in commands and alerts are masked on the machine and again on the server.

## Known limits

- An attacker with root or administrator rights on a machine can change its logs and the agent. VerdictIR then sees what the attacker leaves.
- The server's data folder holds the signing key. Whoever can read it can sign tasks. Protect and back up that folder.
- The watching agent only reports. It never stops a program. If the server is away for long, the agent keeps the newest 5000 suspicious events and drops older ones.
- The upload check is not a virus scanner, and an uploaded log proves only what its author wrote into it.
- The built-in rules cover common log types and a small set of process, file, autostart and network activity.
- The programs are not code-signed yet.
