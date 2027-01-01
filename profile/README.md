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
    <source media="(prefers-color-scheme: dark)" type="image/avif" srcset="https://raw.githubusercontent.com/gimorra/.github/main/profile/gimorra-scan-dark.avif" />
    <source media="(prefers-color-scheme: light)" type="image/avif" srcset="https://raw.githubusercontent.com/gimorra/.github/main/profile/gimorra-scan-light.avif" />
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/gimorra/.github/main/profile/gimorra-scan-dark.gif" />
    <img alt="An illustrative gimorra scan in seven scenes: the scope guard strikes out a denied host, recon passes union onto one attack-surface table, a master agent dispatches four specialist children, the sidecar runs your own hunting prompts beside them, probers hunt four asserted premises and refute two, the exploit engine fires eleven exploits and lands five (RCE, SSRF, IDOR, auth bypass and privilege escalation), and the run comes back as one folder with those findings." src="./gimorra-scan-light.gif" width="900" />
  </picture>
</p>

Give it a target. It comes back with the bug reproduced. One command runs the whole engagement: **recon → scan → propose PoC → deterministically prove → report**.

- **Takes any target**: a URL, host, domain, IP, CIDR range or repository, or a file of them with `-T`.
- **One dial for how hard it pushes**: `--intensity passive | lite | balanced | aggressive`.
- **Steerable**: give it a brief with `--brief`, an API spec with `--spec`, or the source code with `--source`.
- **Or just ask**: `gimorra -p "…"` takes the job in plain words.
- **Proves its own findings**: the agent can only suggest one. Separate code tests it again with a non-destructive proof, and only what passes is marked confirmed.
- **Stays in scope**: your scope becomes rules before any traffic is sent, and every change to the target is written down and undone at the end.
- **Reports you can hand over**: console, Markdown, HTML, JSON and SARIF, with the evidence in one folder.

```bash
gimorra scan acme.test
gimorra scan acme.test --brief "focus on IDOR and broken access control" --intensity aggressive
gimorra -p "pentest api.acme.test, focus on IDOR, be aggressive"
gimorra findings <engagement> -f html
```

<p align="center">
  <a href="https://gimorra.vigolium.com/">Website</a> ·
  <a href="https://docs.vigolium.com/gimorra">Docs</a> ·
  <a href="https://gimorra-demo.vigolium.com/">Live demo</a> ·
  <a href="https://gimorra.vigolium.com/get-a-demo">Request a demo</a>
</p>

Gimorra is crafted with ♥ by [@j3ssie](https://github.com/j3ssie)
