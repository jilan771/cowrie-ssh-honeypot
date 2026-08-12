# Cowrie SSH Honeypot — Deployment, Attack Simulation & Log Analysis

Deployed the [Cowrie](https://github.com/cowrie/cowrie) medium-interaction SSH honeypot on **Kali Linux** (and replicated it on **Ubuntu**) from source, disguised it as a realistic production server, then attacked it from a separate machine and analysed exactly what a honeypot does and does **not** capture. A hands-on look at attacker behaviour logging, deception, and detection boundaries from a SOC perspective.

> **Lab / educational project.** Every attack shown here was run against my own honeypot on an **isolated virtual network** (private `192.168.64.x` addresses). Never scan or brute-force systems you don't own.

---

## What this project demonstrates

- Installing Cowrie the **source (git-clone) way** — virtualenv, dependencies, editable `pip install`
- Making a honeypot **believable** by customising the fake hostname
- **Verifying** capture with a manual SSH session and replaying it with `playlog`
- Simulating real attacks: **Nmap** recon + **Hydra** SSH brute-force with `rockyou.txt`
- Reading Cowrie's logs to understand **what gets logged and what doesn't**
- Real-world **troubleshooting** on both Kali and Ubuntu

---

## What is Cowrie?

Cowrie is a **medium-interaction honeypot**: it emulates a Linux shell over SSH so an attacker thinks they've broken into a real box. In reality every keystroke, credential, and command is logged and the "shell" is a sandbox. It's used by defenders and researchers to study attacker behaviour and harvest credential/tooling intel.

---

## Lab setup

| Role | Host | Purpose |
|------|------|---------|
| Honeypot | Kali Linux → replicated on Ubuntu VM | Runs Cowrie, listens on port **2222** |
| Attacker | Separate Kali Linux | Runs Nmap + Hydra against the honeypot |
| Network | Isolated host-only (`192.168.64.0/24`) | Keeps all traffic in the lab |

---

## Deployment (source install)

```bash
# 1. Dependencies
sudo apt update
sudo apt install -y git python3-venv python3-pip libssl-dev libffi-dev build-essential

# 2. Clone Cowrie
git clone https://github.com/cowrie/cowrie.git
cd cowrie

# 3. Isolated Python virtual environment
python3 -m venv cowrie-env
source cowrie-env/bin/activate

# 4. Install Cowrie itself (editable) + dependencies
pip install --upgrade pip
pip install -e .

# 5. Configuration file (note the updated path inside src/)
cp src/cowrie/data/etc/cowrie.cfg.dist cowrie.cfg
```

### Making it look like a real server

Cowrie's default hostname is `svr04`, which screams "honeypot". I edited `cowrie.cfg` to use a production-sounding hostname so the emulated shell prompt reads like a real box:

```ini
[honeypot]
hostname = web-07
```

### Start it

```bash
bin/cowrie start
# Confirm it's listening
ss -tlnp | grep 2222
```

Cowrie listens on **2222** by default (unprivileged) so it can run without root.

---

## Verification — proving capture works

Logged into the honeypot manually from the attacker box and ran a few commands. The prompt shows the fake `web-07` hostname, and a full fake `/etc/passwd` (including a decoy user `phil`) is served — all convincingly real to an attacker.

```bash
ssh root@192.168.64.2 -p 2222
# password: anything — Cowrie accepts fake creds
root@web-07:~# pwd
root@web-07:~# ls
root@web-07:~# whoami
root@web-07:~# uname -a
root@web-07:~# cat /etc/passwd
```

![Manual SSH session captured](cowrie-ssh-honeypot/screenshots/02-manual-ssh-session.png)

Every command in that session was written to Cowrie's log with a timestamp, session ID, and source IP:

![Cowrie log of the session](cowrie-ssh-honeypot/screenshots/03-cowrie-log-session.jpeg)

### Replaying the session with `playlog`

Cowrie records each TTY session so you can replay it keystroke-by-keystroke in real time — great for incident review:

```bash
bin/playlog var/lib/cowrie/tty/<session-hash>
```

![playlog replay](cowrie-ssh-honeypot/screenshots/06-playlog-replay.jpeg)

🎥 **Watch the full replay:** [`videos/playlog-replay.mp4`](cowrie-ssh-honeypot/videos/playlog-replay.mp4) — a 39-second screen recording of the captured session being replayed keystroke-by-keystroke.

---

## Attack simulation

### 1. Reconnaissance — Nmap

```bash
nmap 192.168.64.2 -O -sV -sC
```

Nmap identifies port **2222/tcp** as `OpenSSH 9.2p1 Debian` — the banner Cowrie presents.

![Nmap scan](cowrie-ssh-honeypot/screenshots/01-nmap-scan.jpeg)

> **Key finding:** the passive Nmap scan itself does **not** appear in Cowrie's logs. Cowrie logs *SSH interactions* (connections, login attempts, commands) — not raw port scans. Reconnaissance that never opens an SSH session flies under the honeypot's radar. Good to know where the detection boundary sits.

### 2. Brute-force — Hydra

```bash
hydra -l root -P /usr/share/wordlists/rockyou.txt ssh://192.168.64.2:2222
```

Hydra reports **15 "valid" passwords found**. Cowrie deliberately **accepts many passwords as successful** to lure the attacker deeper into the fake shell — so these "successes" are the honeypot working as designed, not a real compromise.

![Hydra brute-force](cowrie-ssh-honeypot/screenshots/04-hydra-bruteforce.jpeg)

Every one of the 1,000+ attempts was individually logged with timestamp, session ID, source IP, the exact `user/password` tried, and a `succeeded`/`failed` status:

```bash
grep "login" var/log/cowrie/cowrie.log
```

![Login attempts in the log](cowrie-ssh-honeypot/screenshots/05-login-attempts-log.jpeg)

📄 **Raw evidence:** the complete Cowrie log from this run is committed at [`logs/cowrie.log`](cowrie-ssh-honeypot/logs/cowrie.log) — 258 lines including the honeypot startup, every connection, and all login attempts with their real session IDs, timestamps, and source IPs.

---

## What I learned

- **Honeypots are about deception, not defence.** The value is intelligence: which usernames, passwords, and commands attackers try.
- **Detection has boundaries.** Cowrie captures interactive SSH activity but not passive recon — so a honeypot is one sensor, not a complete monitoring solution.
- **Fake success is a feature.** Accepting bad credentials keeps an attacker engaged so you can observe post-login behaviour.
- **Log analysis is the real skill.** The screenshots are nice, but the signal lives in the log: timestamps, session IDs, and credential patterns are what a SOC analyst actually pivots on.

---

## Troubleshooting notes (solved independently)

| Problem | Cause | Fix |
|---------|-------|-----|
| `cowrie.cfg.dist` not found in the old docs path | Config moved under `src/` in newer Cowrie | Located it with `find . -name cowrie.cfg.dist` → `src/cowrie/data/etc/` |
| `bin/cowrie: command/executable missing` | Installed only dependencies, not the package | Ran `pip install -e .` to register Cowrie as an editable package |
| `python3 -m venv` failed on Ubuntu | Missing version-specific `venvX.Y` package | Installed the matching `python3.x-venv` package via `apt` |

CLI tools leaned on throughout: `find`, `grep`, `sed`, `tail`, `ss`.

---

## Tech stack

`Cowrie` · `Python (venv)` · `Kali Linux` · `Ubuntu` · `Nmap` · `Hydra` · `SSH` · `Linux CLI`

---

## Disclaimer

This project was performed entirely in a **personal, isolated lab environment** on machines I own, for **educational purposes**. Do not use these techniques against systems without explicit authorization.
