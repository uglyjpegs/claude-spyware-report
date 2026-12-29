# Umber Finch: Anthropic's Hidden Device Scan in Claude Desktop

**A documentation report.** Last updated 2026-12-29.

This report documents a hidden device-inspection component, known internally as **"Umber Finch,"** that shipped inside Anthropic's Claude Desktop application. It draws on (a) Anthropic's own public statements, (b) reverse-engineering published by independent developers, and (c) direct inspection of a Windows machine that ran the affected versions.

Every claim below is labelled:

- **[CONFIRMED]** — stated publicly by Anthropic.
- **[RESEARCHER]** — documented by outside researchers from the application's code; relayed through news coverage and the researchers' own write-up. Not independently confirmed by Anthropic.
- **[OBSERVED]** — verified by direct, read-only inspection of one Windows machine that ran Claude Desktop.
- **[OPINION]** — the author's view, clearly marked as such.

> **Fairness note.** This report characterises a company's conduct harshly in places. Those are marked as opinion. The factual spine — what the code can do, what Anthropic admitted, and what is on the author's machine — is sourced and, where possible, reproducible. Readers should follow the sources and judge for themselves.

---

## 1. Executive summary

Claude Desktop shipped with a concealed, encrypted module that, when switched on from Anthropic's servers, inspected the user's computer — security software, disk encryption, hardware identifiers read from the device's security chip, virtual-machine and debugger detection, network configuration, and a short count of keyboard and mouse activity — and returned an encrypted report that only Anthropic could read. Users were not asked to consent, and researchers found no per-user setting to turn it off.

After the component was discovered and reported, Anthropic acknowledged it as a "test" aimed at account farms and resellers, said it did not read chats, and said the test had been turned off. Anthropic has not said how many users were scanned, what was collected per user, how long it keeps the data, or whether any account was actioned on the basis of it.

On the author's own machine, the encrypted payload is gone from the current version — but the client code that reports to the same endpoint is still present. Whether that path is active cannot be determined from the outside; it is controlled by Anthropic's servers.

---

## 2. Timeline

- **2026-04** — Separate, earlier story: a researcher reported that installing Claude Desktop for macOS placed browser "native messaging" host manifests for multiple browsers, including ones not installed. Characterised by some as expanding the attack surface. *[RESEARCHER]* This is **not** Umber Finch and is included only to distinguish the two.
- **2026-07** — Reporting that Anthropic removed a hidden tracker from Claude Code after criticism. *[RESEARCHER]*
- **2026-12-25** — Independent developers (publishing as "LiteLoaderCC") document the Umber Finch device check in Claude Desktop for Windows, after noticing a burst of network traffic about 30 seconds after sign-in. *[RESEARCHER]*
- **2026-12-27/28** — Anthropic's Addy Osmani acknowledges the test on X. News coverage follows (Decrypt, GovInfoSecurity, Investing.com/Yahoo Finance, and others). *[CONFIRMED / RESEARCHER]*
- **2026-12-28** — The current Windows build (`20.3155.2`) no longer contains the encrypted payload `umber-finch.bin`. *[OBSERVED]*

---

## 3. What the scan could collect

The following is the researchers' catalogue of what the module could query. It describes what the code *can* gather, not necessarily what Anthropic received for any individual user. **[RESEARCHER]**

**Security posture**
- Windows Defender real-time protection, tamper protection, and signature state
- Secure Boot status
- BitLocker disk-encryption status
- TPM (security chip) presence
- Code-integrity policy; Windows licensing/activation state; developer mode
- Presence of third-party security products

**Machine identity and hardware**
- MachineGuid and other machine identifiers
- CPU, GPU, disk, motherboard, and BIOS details; firmware tables
- **TPM endorsement and storage-root public keys read from the security chip**
- Install date, product ID

**Environment and tamper detection**
- Whether running inside a virtual machine (VMware, VirtualBox, QEMU, Parallels, Xen, AWS, GCE, Azure signatures)
- Debugger presence; injection/hook/sandbox tool signatures
- Loaded process modules; process command line; administrator username; session and user information

**Network**
- Whether the hosts file redirects Anthropic / Cloudflare / Sentry / Datadog / Statsig / Stripe domains
- Network interfaces and IP addresses; locally listening TCP ports; DNS configuration
- RDP and SSH services; domain / Entra-ID join status

**Input activity**
- A **count** of keystrokes and mouse actions over an approximately five-second window in Claude's main window. Researchers state they found **no evidence the specific keys typed were recorded** — counts only.

**Scale figures.** In an offline test, the module ran about **153 system queries** and produced a report with about **136 fields**. In one live capture, Anthropic's server requested **26 checks**. The researchers caution that the offline figure is the *ceiling* of what the code can gather, not proof of what was transmitted for a real user. **[RESEARCHER]**

---

## 4. How it worked (mechanism)

**[RESEARCHER]** From the developers' analysis:

1. On sign-in to a consumer ("1p") account — gated by a remote server switch and various account/organization conditions — the app called:
   `POST /api/organizations/{organizationUuid}/device_check_token`
2. Anthropic's server returned a challenge, a list of checks to run, and a key ("grant").
3. The app decrypted and executed an encrypted WebAssembly payload, `resources/umber-finch.bin`, through a native addon, running the requested checks.
4. The app returned an **encrypted** report. The encryption (ephemeral ECDH) means only Anthropic's server could read the final result; the client cannot.

Persistence the module used on the machine: a throttle table keyed by a hash of the account ID, and a small encrypted random value (the developers label these `umber-finch` and `umber-finch-3`). The grant, challenge, and final report were not written to disk. **[RESEARCHER]**

---

## 5. Anthropic's position

**[CONFIRMED]** Statements by Anthropic's Addy Osmani on X (Dec 2026), as quoted in coverage:

- The component was "a test on some Claude Desktop accounts to help us catch account farms and people who resell access to Claude, which is against our policy."
- "It didn't read your chats and we've turned off the test."
- Anthropic may "share more about how it works if we decide to make this part of our abuse prevention."

**What Anthropic has not said publicly:** how many accounts were scanned; whether any particular account was scanned; exactly what was transmitted per user; how long the data is retained; who it was shared with; and whether any account was restricted, suspended, or banned on the basis of it.

---

## 6. Direct inspection of an affected machine

**[OBSERVED]** Read-only inspection of one Windows 10 machine that ran Claude Desktop. No files, registry keys, or settings were modified. A separate, hash-stamped capture log is held privately for legal use and is not published here to protect the owner's personal information.

- **Version history on the machine** (from the Windows application-deployment event log): `19.39161.4` (by Dec 19), `19.39161.7` (~Dec 21), `19.56994.1` (~Dec 22), `20.3155.1` (Dec 24), `20.3155.2` (Dec 28). Per the researchers, `19.39161.4` and `20.3155.1` — both run on this machine — carried `umber-finch.bin`.
- **Encrypted payload:** `umber-finch.bin` is **not present** in the current version `20.3155.2`.
- **Reporting code still present in `20.3155.2`:** the application file `app/resources/ion-dist.asar` still contains a routine (exported as `SendBrowserReport`) that issues `POST .../device_check_token`, fired on a `session_report` flag. The strings `device_check_token`, `afterSignInReport`, a hardware-key attestation field (`d39`), and `MachineGuid` remain in the current build.
- **Can we tell whether it is active?** No. Activation is controlled by Anthropic's servers and cannot be determined from the client. **The encrypted scan payload is gone; the reporting plumbing is not.**
- **Did a scan run on this machine?** The machine's Claude logs contain no entry naming the device check, and no stored `umber-finch` value was found. This neither confirms nor rules out a scan — the module does not record its activity to those logs.

---

## 7. What is and is not established

| Question | Status |
| --- | --- |
| A hidden device-inspection component existed in Claude Desktop | **Confirmed** (Anthropic) |
| Its purpose was anti-fraud (account farms/resellers) | **Confirmed** (Anthropic) |
| It did not read chat contents | Stated by Anthropic; not independently verifiable |
| The specific checks it can run | Researcher analysis |
| It counted (not logged) keystrokes/mouse | Researcher analysis |
| Which versions carried it | Researcher analysis + machine timeline |
| Whether any given user was scanned | **Unknown — only Anthropic knows** |
| What left any given machine, and when | **Unknown — only Anthropic knows** |
| Retention, sharing, account actions | **Unknown — only Anthropic knows** |
| Whether the reporting path is active now | **Unknown — server-controlled** |

---

## 8. Why this matters  [OPINION]

Running a remote, server-triggered inspection of someone's computer — including reading identifiers from their security chip and counting their keystrokes — without a clear, up-front opt-in is not ordinary telemetry, and calling it a "test" does not change what it did. Anti-fraud is a legitimate goal; doing it by silently scanning the machines of paying users, with no visible switch to decline, is the problem. "We turned it off" addresses the future. It does not address consent, what was already taken, or what happened to it.

---

## 9. What users can do

- **Keep the current version or later.** The encrypted payload is absent as of `20.3155.2`. (This does not resolve the reporting code that remains.)
- **If you want answers about your own account**, send Anthropic a written request: ask whether your account/devices were scanned, exactly what was collected and transmitted, the dates, who received it, how long it is kept, and demand deletion. A template is available.
- **Regulators** accept complaints at no cost: the U.S. FTC and your state Attorney General / consumer-protection office.
- **Do not alter or wipe the app if you may pursue a claim** — that can destroy evidence. Preserve it first.

---

## 10. Sources

- Decrypt — "Users Find 'Spyware' in Claude Desktop. Anthropic Calls It a Test" (2026-12-28)
- GovInfoSecurity / ISMG — "Anthropic Faces Spyware Allegations Over Claude Desktop" (2026-12-28)
- Investing.com, syndicated at Yahoo Finance CA — "Anthropic pulls hidden scanner from Claude Desktop after critics call it 'spyware'" (2026-12-28)
- LiteLoaderCC developers — device-check "umber-finch" analysis, GitHub (2026-12-25; in Chinese). A copy is included in this repository as `docs/researcher-writeup.md`.
- Malwarebytes — "Researcher claims Claude Desktop installs spyware on macOS" (2026-04; the separate, earlier browser-link story)

*This report is independent documentation and commentary. It is not affiliated with or endorsed by Anthropic. "Claude" and "Anthropic" are used nominatively to identify the products and company discussed.*
