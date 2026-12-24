<p align="center">
  <a href="https://github.com/gimorra"><picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/gimorra/.github/main/profile/gimorra-logo-dark.png" />
    <img alt="Gimorra" src="./gimorra-logo-light.png" height="64" />
  </picture></a>
</p>

<h3 align="center">Autonomous offensive security agent</h3>

<br />

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/gimorra/.github/main/profile/gimorra-scan-dark.gif" />
    <img alt="An illustrative gimorra scan in six scenes: the scope guard strikes out a denied host, recon passes union onto one attack-surface table, a master agent dispatches four specialist children, probers hunt four asserted premises and refute two, the exploit engine fires eleven exploits and lands five (RCE, SSRF, IDOR, auth bypass and privilege escalation), and the run comes back as one folder with those findings." src="./gimorra-scan-light.gif" width="900" />
  </picture>
</p>

Point it at a target and it runs the engagement end to end: **recon → scan → propose PoC → prove → report**.

- **Auto-detects the target**: URL, host, domain, IP, CIDR, repo, or a prose brief.
- **One dial for aggressiveness**: `passive · lite · balanced · aggressive`.
- **Steerable**: hand it a brief (`-p "focus on IDOR"`), a target list, an API spec, or captured proxy traffic.
- **Proves its own findings**: every candidate is replayed non-destructively before it lands.
- **Source audit too**: point it at a repo instead of (or alongside) a live target.
- **Reads back**: findings, markdown/HTML reports, and a hash-chained chain of custody.

```bash
gimorra scan acme.test
gimorra scan acme.test -p "focus on IDOR and broken access control" --intensity aggressive
gimorra findings <id> -f md
```

Gimorra is crafted with ♥ by [@j3ssie](https://github.com/j3ssie)
