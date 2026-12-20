# Closed-server / open-client precedents: licensing and trust implications for Marrow

Resolves [#347](https://github.com/marrow-software/marrow/issues/347) (part of #344; blocks #350).
Method: primary sources only (vendor docs, repos, license files, published audit/transparency pages), fetched 2026-12-20. Where a source did not say something, that is recorded as "not stated" rather than inferred. Nothing here is legal advice.

## 1. What each product publishes vs. keeps private

| Product | Clients | Server | Server license / status |
|---|---|---|---|
| **Proton** | Public: WebClients monorepo (GPL-3.0 per its README), ios-mail, android-mail, proton-bridge, plus crypto libs (go-crypto BSD-3, go-proton-api MIT) ([github.com/ProtonMail](https://github.com/ProtonMail), [WebClients](https://github.com/ProtonMail/WebClients)) | No server/backend repo visible in the org listing (only 10 of 187 repos were shown, so this is "not seen", not "confirmed absent"). Proton's own claim is scoped to "all our apps" being open source ([proton.me/community/open-source](https://proton.me/community/open-source)); that page says nothing about server code. | Closed (inferred from the above; not explicitly stated by Proton in sources read) |
| **Bitwarden** | GPL-3.0: Desktop, Web, Browser, Mobile, CLI | AGPL-3.0 for everything outside `/bitwarden_license`; `/bitwarden_license` (Commercial.Core, SSO) is "source available" under the Bitwarden License, production use requires a paid subscription ([LICENSE_FAQ.md](https://raw.githubusercontent.com/bitwarden/server/main/LICENSE_FAQ.md), [bitwarden/server](https://github.com/bitwarden/server)) | **Open core**: server public, enterprise modules source-available. FAQ says it follows the Elastic/Confluent model. |
| **Standard Notes** | AGPL-3.0 app monorepo ([standardnotes/app](https://github.com/standardnotes/app)) | Public "fully self-hostable" server monorepo, GPL-3.0 ([standardnotes/server](https://github.com/standardnotes/server)) | Fully open |
| **Notesnook** | GPL-3.0 clients ([streetwriters/notesnook](https://github.com/streetwriters/notesnook)); XChaCha20-Poly1305 + Argon2 via libsodium | Public sync server, AGPL-3.0; self-hosting "possible, but without support", docs still a to-do ([notesnook-sync-server](https://github.com/streetwriters/notesnook-sync-server)) | Fully open, self-host unsupported |
| **Signal** (extra) | Open | Public, AGPL-3.0, copyright Signal Messenger LLC; README claims no verifiability story ([Signal-Server](https://github.com/signalapp/Signal-Server)) | Fully open |

Takeaway: of the four named comparables, **only Proton is closed-server**; Bitwarden, Standard Notes, Notesnook and Signal all publish the server. The "closed server + open clients" pattern is Proton's, and Proton's trust story rests on something other than server code (see §2). I did not find a fifth comparable in a primary source during this pass; Tuta, Obsidian Sync, Skiff, Cryptpad etc. are not covered and could be a follow-up.

## 2. How trust is earned

- **Proton**: open clients plus third-party audits (reports linked per product: Mail, Calendar, Drive, VPN, Pass) ([community/open-source](https://proton.me/community/open-source)). The Pass audit by Cure53 explicitly covered apps, extensions **and the API** ([Pass blog](https://proton.me/blog/pass-open-source-security-audit), via search snippet; page itself not fetched). So audit scope can cover closed server surface under NDA while publishing the report. Also a **transparency report** with per-year counts of legal orders received/contested/complied (Mail 2025: 9,301 / 988 / 8,313) and jurisdiction statement (Swiss law, Art. 271) ([proton.me/legal/transparency](https://proton.me/legal/transparency)). Reproducible builds: **not stated** in the WebClients README or the open-source page.
- **Bitwarden**: annual third-party audits, every dated item 2018-2025 has a published report; firms include Cure53, IOActive, Mandiant, Unit 42, Fracture Labs, ETH Zurich cryptography group; SOC 2 Type 2/3, HIPAA, ISO 27001 claimed without linked reports ([is-bitwarden-audited](https://bitwarden.com/help/is-bitwarden-audited/)). Server-side being open adds source-level review, but the audits are the strongest signal.
- **Notesnook**: claims zero-knowledge crypto, offers a self-verification tool ([Vericrypt](https://vericrypt.notesnook.com), linked from the README); no third-party audit cited in the README fetched.
- **Standard Notes**: README stresses public source + self-hosting; no audit mentioned on the repo page (I could not load their audit help page, 404; so audit status is **unverified** here).
- **Signal**: open server, but README makes no claim that the deployed server equals the published code.

Pattern: for E2EE products, the *client* is what must be verifiable, because it holds the keys. Server openness mainly buys self-hosting and availability transparency, not confidentiality. Closed-server trust is carried by (a) open, audited clients, (b) published audit reports that include the API, (c) transparency reporting. None of the sources read mentions reproducible web-client builds; for browser-delivered clients the server can serve altered JS, which is the residual risk of any "server delivers the client" design.

## 3. License choices and CLA implications

- Copyleft on clients (GPL-3.0) is the norm (Proton, Bitwarden, Notesnook); AGPL where server is public (Bitwarden, Notesnook, Signal; Standard Notes uses AGPL for app, GPL for server).
- Bitwarden shows the **open-core split inside one repo** (AGPL + source-available directory) and requires a **CLA** for PRs (cla-assistant, to `bitwarden/clients`; agreement contents not read) ([contributing.bitwarden.com](https://contributing.bitwarden.com/contributing/)). I did not find CLA statements in the Proton WebClients README, Signal-Server README, or Notesnook repo page (absence in a README is weak evidence).
- **Marrow today**: Apache-2.0 repo, CLA v1.1 with §2a relicensing grant *conditioned on Marrow always also licensing contributions under Apache-2.0* (CLAUDE.md, `CLA.md`, `CONTRIBUTING.md`).
  - Apache-2.0 is permissive: code already published stays Apache forever for anyone who has it. A closed server cannot retroactively close existing releases.
  - The CLA condition ("never remove the Apache track") **conflicts with a closed server** if the closed server contains *contributor-authored* code. A private server fork that ships only proprietary terms would violate §2a's condition for those contributions. Options: (1) write the new server only from Sean's own code / first-party contributors with no external contributions accepted into it; (2) amend CLA (a change contributors must re-sign, and one that undercuts the #260 promise in CONTRIBUTING.md); (3) keep server contributions Apache and use the Bitwarden/Elastic pattern (public AGPL core + source-available commercial directory).
  - Moving from Apache to AGPL for new code is possible for the copyright holder on their own code, but contributors keep copyright under this CLA; relicensing their code requires §2a, which only grants Apache-plus-other.
  - Any change should note §2a is still not lawyer-reviewed (#281).

## 4. Keeping server code private while using AI coding assistants

From Anthropic's own docs (the assistant in use on this project):
- Claude Code sends all prompts and model outputs, which include any file contents it reads, to the model provider over TLS ([data-usage](https://code.claude.com/docs/en/data-usage)). Source code leaves the machine whenever it is read by the agent.
- Training: consumer plans (Free/Pro/Max/Ultra) may be used for training if the setting is on (5-year retention if allowed, 30 days otherwise); commercial (Team, Enterprise, API) are not trained on by default, 30-day retention ([data-usage](https://code.claude.com/docs/en/data-usage)).
- **ZDR** exists only for qualified Claude for Enterprise accounts, enabled per organization by Anthropic's account team; it is not included in standard Enterprise; sessions from non-ZDR logins are not covered; retention can still occur for law/misuse (up to 2 years for flagged policy violations); cloud sessions, Remote Control, `/feedback` and Artifacts are disabled under ZDR; third-party MCP/integration data is outside ZDR ([zero-data-retention](https://code.claude.com/docs/en/zero-data-retention)).
- Local transcripts are stored in plaintext under `~/.claude/projects/` for 30 days by default (`cleanupPeriodDays`) ([data-usage](https://code.claude.com/docs/en/data-usage)).
- Optional telemetry/feedback paths (`/feedback` sends transcripts, retained 5 years; survey transcript share 6 months) can be disabled by env vars like `DISABLE_TELEMETRY`, `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC`, `DISABLE_FEEDBACK_COMMAND` ([data-usage](https://code.claude.com/docs/en/data-usage)).

Implication: "private server code" and "AI assistant reads it" are only compatible if one accepts the provider's retention terms (commercial 30-day, or ZDR via enterprise). Otherwise, keep the closed code out of the assistant's working tree. I did not research other vendors (Copilot, Cursor etc.); only Anthropic's docs were read.

## 5. Implications for Marrow

1. **Precedent is thin for closed-server.** Only Proton among the researched set; Bitwarden, Standard Notes, Notesnook and Signal all publish servers. A closed Marrow server would sit with Proton, not the open-first peers, and Marrow's current positioning (self-hosted, open source, restore guarantee) is closer to Bitwarden/Standard Notes.
2. **Trust must come from the client + audits + transparency.** To credibly claim "server sees nothing" with a closed server: open, GPL/AGPL/Apache client with the crypto; third-party audit whose scope includes the API, with the report published; a transparency report; and a stated answer to the web-client delivery problem (no source found on reproducible builds).
3. **Open-core is the lowest-friction alternative**: public AGPL server core plus a source-available directory for hosted/commercial features (Bitwarden's model), which also keeps the restore-guarantee/self-host story intact.
4. **Licensing/CLA conflict is real.** §2a's "always also Apache" condition is incompatible with moving contributor-authored code into a proprietary-only server. Decide before accepting external server contributions: restrict the server to first-party code, or amend the CLA, or go open-core. The Apache code already published cannot be recalled.
5. **Dev-time exposure** (matches the coordinator's "no real data reaches AI tools" and "closed server code" answers): the assistant sees source it reads. Use a commercial/ZDR tier or keep the closed server repo out of agent contexts; ZDR requires Anthropic enablement and disables cloud sessions/feedback; set telemetry opt-outs.
6. **Solo-first scope** keeps key distribution out of the first version, which reduces what needs auditing in the server surface for v1.

## Gaps / not verified
- Proton reproducible builds and explicit statement on server being closed: not found in sources read.
- Standard Notes audit page (404) and Bitwarden CLA text: not read.
- Other vendors' AI-assistant data terms: not researched.
- Proton Pass audit page read only via search result summary.
