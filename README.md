## hey, i'm [Sachin](https://cyfun.dev/about/) — aka CyFun 👋

<p align="center">
  <a href="https://cyfun.dev" target="blank">
    <img align="center" src="https://img.shields.io/badge/cyfun.dev-0A66C2?style=for-the-badge&logo=hugo&logoColor=white" alt="cyfun.dev" />
  </a>
  <a href="https://hachyderm.io/@cyfun" target="blank">
    <img align="center" src="https://img.shields.io/badge/Mastodon-6364FF?style=for-the-badge&logo=Mastodon&logoColor=white" alt="Mastodon" />
  </a>
  <a href="https://x.com/cy5un" target="blank">
    <img align="center" src="https://img.shields.io/badge/-X-000000?style=for-the-badge&logo=x&logoColor=white" alt="X" />
  </a>
  <a href="https://linkedin.com/in/sachinkumardhaka" target="blank">
    <img align="center" src="https://img.shields.io/badge/-LinkedIn-2867B2?style=for-the-badge&logo=Linkedin&logoColor=white" alt="LinkedIn" />
  </a>
  <a href="https://discord.com/users/346443596641075200" target="blank">
    <img align="center" src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" />
  </a>
  <a href="https://tryhackme.com/p/Skthehacker" target="blank">
    <img align="center" src="https://img.shields.io/badge/TryHackMe-212C42.svg?style=for-the-badge&logo=TryHackMe&logoColor=white" alt="TryHackMe" />
  </a>
  <a href="https://app.hackthebox.com/profile/617382" target="blank">
    <img align="center" src="https://img.shields.io/badge/HackTheBox-111927?style=for-the-badge&logo=Hack%20The%20Box&logoColor=9FEF00" alt="HackTheBox" />
  </a>
</p>

Founding platform engineer at **Kryptsec**, which means I do three jobs:

- 🧭 **product architect**: deciding how the platform fits together end to end. Labs, learners, AI mentors, CTF events, agent access over MCP, and what to build next.
- 🔓 **security research**: breaking our own stuff before players do. Container escapes, isolation and authz bugs, prompt injection, plus designing vulnerable AI boxes that are actually fun to pop.
- 🏗️ **infra**: the cyber range itself, with VM and container labs on Kubernetes and everything that keeps them alive in prod.

Before this I hunted phishing kits at **iZOOlogic**. BTech, MNIT Jaipur '24. After hours it's kernel stuff, mostly eBPF, looking for the spots where the hardening doesn't actually apply.

### stuff i've shipped

- 🎤 **Black Hat USA 2026**: [When BPF Blinding Goes Dark: Smuggling Raw Gadgets into the Linux Kernel](https://blackhat.com/us-26/briefings/schedule/index.html#when-bpf-blinding-goes-dark-smuggling-raw-gadgets-into-the-linux-kernel-52484)
- 🐛 **CVE-2026-23417**: stores to BPF arena memory skipped constant blinding, so your bytes landed in JIT'd kernel code even with hardening on. Found it, wrote the fix. [NVD](https://nvd.nist.gov/vuln/detail/cve-2026-23417) · [patch](https://git.kernel.org/stable/c/2321a9596d2260310267622e0ad8fbfa6f95378f)
- 🎣 **210K phishing URLs**: reverse engineered a China-based phishing kit going after 24 Indian banks and used Markov chains to map its infrastructure. [write-up](https://izoologic.com/industry-news-update/how-reverse-engineering-markov-chains-exposed-a-china-based-phishing-empire-targeting-24-indian-banks/)
- 📱 **CVE-2025-32324**: teardown of an Android `ActivityManagerShellCommand` auth bypass that leads to LaunchAnyWhere. Not my find, just my deep dive. [analysis](https://cyfun.dev/research/cve-2025-32324/)

### lately writing about

- [The Terminal Could Delete Its Own Firewall](https://cyfun.dev/blog/terminal-could-delete-its-own-firewall/): player terminal kept `NET_ADMIN` and could `nft flush` its own fence
- [A Safer Model Made Our CTF Box Unsolvable](https://cyfun.dev/blog/safer-model-made-ctf-box-unsolvable/): the model you pick is part of the challenge design
- [Our Dev Cleanup Job Deleted 28 Production Labs](https://cyfun.dev/blog/dev-cleanup-job-deleted-production-labs/): a janitor that read "no row in my DB" as permission to delete
- [Never Let Git Read a .git Your Coding Agent Wrote](https://cyfun.dev/blog/never-let-git-read-agent-dot-git/) *(side project)*: `core.fsmonitor` turns an agent's repo into code exec

### what i'm into

- **eBPF internals**: JIT, verifier, constant blinding, and where they break
- **EDR internals**: how detection engines see you, and how they miss you
- **AI security labs**: prompt-injection boxes that are actually solvable, where the model choice is part of the challenge
- **threat intel**: phishing kits, C2 hunting, connecting IOCs back to the people behind them
- **old habits**: binary exploitation, pwn.college, 100+ CTFs across HTB, THM and competitions ([writeups](https://cyfun.dev/writeups/))

### old projects still here

[completely-fair-scheduler](https://github.com/S4CH/completely-fair-scheduler) (weighted fair queuing in Rust) · [CyShell](https://github.com/S4CH/CyShell) (a bash-ish shell in C on raw syscalls) · [sddlfinder.sys](https://github.com/S4CH/sddlfinder.sys) (kernel driver that pulls SDDL strings)

Everything else is at **[cyfun.dev](https://cyfun.dev)**.
