# Umber Finch — Anthropic's Hidden Device Scanner in Claude Desktop

**Live Interactive Report:** https://claude-spyware-report.vercel.app

Independent, sourced documentation of **"Umber Finch,"** a concealed, encrypted device-inspection module that shipped inside Anthropic's Claude Desktop for Windows—pulling TPM security-chip keys, counting keystrokes, checking antivirus state, and mapping local networks without user consent or opt-out.

![How Umber Finch Ran on Users' Windows Machines](assets/fig1-architecture.png)

## What's in this repository

- **[Live Website (`index.html`)](https://claude-spyware-report.vercel.app)** — Interactive report with a filterable scan-surface explorer, zoomable figures, and a read-only Windows PowerShell self-check.
- **[REPORT.md](REPORT.md)** — Full long-form markdown report with every claim labelled by source (`[CONFIRMED]`, `[RESEARCHER]`, `[OBSERVED]`, `[OPINION]`).
- **[assets/](assets/)** — Referenced report figures (`fig1-architecture.png`, `fig2-version-audit.png`) and social preview card (`og-image.png`).
- **[docs/researcher-writeup.md](docs/researcher-writeup.md)** — Mirror of the independent developers' original LiteLoaderCC teardown (Dec 25, 2026; in Chinese).

![What Was Removed vs. What Still Ships in Build 20.3155.2](assets/fig2-version-audit.png)

---

*Not affiliated with or endorsed by Anthropic. "Claude" and "Anthropic" are used nominatively to identify the products and company discussed. Technical findings are sourced to a public teardown that Anthropic has not disputed; Anthropic's quoted statements are its own.*

> Personal evidence (a hash-stamped machine capture and private legal correspondence) is **intentionally excluded** from this repository and deployment.
