# Sparcle

**Private enterprise AI that runs inside your own perimeter.**

Your people are already using AI on their most sensitive work. Today the closest option is
whatever cloud assistant is one tab away, and confidential data, source code, and customer
records go with it. Sparcle builds the governed alternative: an agent platform and an answer
engine that deploy on your infrastructure, use your own models and keys, and leave the
boundary decision to you.

Two products, one architecture:

| Product | What it is | Deployment |
|---|---|---|
| **Boltex by Sparcle** | Governed local-first workspace across macOS, Windows, Linux, iOS, Android, Chromebooks, browser extensions, CLI, MCP, Agent Gateway, and Skills (formerly Bolt) | Free local desktop (invite-only Mobile Early Access via TestFlight &amp; Google Play internal track), or self-hosted: Docker Compose, Kubernetes, on-prem, or VPC |
| **Aeira** | ACL-aware enterprise search and answer engine (the sovereign data plane) | Self-hosted: AWS, Azure, GCP, on-prem, or restricted-network (scoped in review) |

Sparcle does not host your data. Every tier of both products is self-hosted.

## See it in 90 seconds

[![Boltex and Aeira in 90 seconds. Click to watch.](https://sparcle.app/images/enterprise-film-poster.jpg)](https://sparcle.app/#video=film)

*Boltex and Aeira in 90 seconds. The image opens the video on sparcle.app. More demos, the
product pages and downloads are on [sparcle.app](https://sparcle.app/).*

---

## Boltex by Sparcle

*Extensible and governed agentic workspace across desktop, mobile, browser extensions, CLI, MCP, and Skills (formerly Bolt). The agent your security team will actually let you ship.*

Boltex by Sparcle unifies work across email, calendar, tasks, docs, tickets, and code on **macOS, Windows, Linux, iOS, Android, and Chromebooks** (invite-only Mobile Early Access via Apple TestFlight and Google Play internal track), plus **Chrome and Firefox browser extensions** (Safari coming soon), **`bolt-cli`**, **`bolt-mcp`**, the **Agent Gateway**, and **`.boltpack` Apps &amp; Skills**. It is agentic when a task needs judgment and instant, deterministic, and token-free when it does not. Users build their own Apps and bring anything to the launcher; admins provision and govern org-wide capabilities through one MCP-native manifest; the organization keeps all of it inside its own perimeter, identity-bound and audited.

- **Every surface, same local-first posture.** Native desktop apps for macOS, Windows, and Linux; Boltex Mobile for iOS, Android, and Chromebooks (Early Access via TestFlight and Google Play, offline-first with E2EE sync through your own Google Drive or OneDrive and direct LAN pairing); governed browser extensions for Chrome and Firefox (Safari coming soon); plus `bolt-cli` and `bolt-mcp` for terminals and coding agents. The built-in governed browser ships on macOS and Windows today; the built-in browser and browser extension AI-site screening are not yet available on Linux.
- **Inside your perimeter, day one.** Run the free desktop build locally with no server, or self-host for teams on AWS, Azure, GCP, or on-prem (restricted-network deployments are scoped in a deployment review). Identity integrates with SAML, OIDC, JWT, and your existing IdP.
- **BYO LLM, no token markup.** OpenAI, Anthropic, Bedrock, Vertex, Ollama, NVIDIA NIM, or
  your own fine-tuned model, hot-swappable on your own keys. Recognition, decoding, lookups,
  and authorized tool calls run deterministically with zero LLM tokens.
- **Masked at the model boundary.** Detected identifiers are tokenized before a prompt leaves
  your boundary. Point Boltex at a self-hosted model and the rest stays inside it.
- **Governed extensibility.** Integrations, launcher recognition, and what agents may call are
  one MCP-native YAML manifest. Admin Apps win conflicts, entitlements are enforced
  server-side, calls are audited, and Apps never run arbitrary code.
- **Open integrations.** Built on the Model Context Protocol (HTTP transports), with
  connectors for Jira, Confluence, Salesforce, GitHub, Notion, Zendesk, and a growing roster.
- **Surfaces what matters.** The One Thing priority engine (patent pending) reads across
  email, calendar, tasks, and messages and names the single most important thing to do now,
  with a human-readable reason.

**Pricing (effective January 1, 2027).** Free forever (`$0`) for individuals (Desktop + Mobile, no account required). Self-hosted Enterprise starts at **$5.99/seat/month** per governed pillar or **$9.99/seat/month** for two-pillar pairs (Browser + Vault or AI + Agents, 10-seat minimum). Complete suites (all 5 pillars): **Boltex Authorize $24.99/seat/month** (10-seat min), **Boltex Backbone $49/seat/month** (25-seat min), **Boltex Certify Custom** (50-seat min). Annual billing; Launcher, Community `.boltpack` Apps, and Boltex Mobile are included free with every paid plan, with zero token markup (BYO-LLM).

Details: [sparcle.app/boltex](https://sparcle.app/boltex/) ·
[mobile](https://sparcle.app/mobile/) ·
[compare](https://sparcle.app/compare/) ·
[pricing](https://sparcle.app/pricing/) ·
[download](https://sparcle.app/download/)

## Why developers and security teams standardize on one workspace

- **Reclaim RAM and CPU for your agents and builds.** Coding agents, containers, compilers, IDEs,
  and local models already compete for laptop memory and CPU. Stacking separate Electron apps,
  menu-bar daemons, clipboard managers, snippet expanders, screenshot/OCR tools, notes apps,
  JSON/JWT/regex/diff utilities, vault helpers, and browser extensions burns memory and background
  cycles before an agent starts a single task. Boltex consolidates 2+ dozen everyday tools into one
  native local-first desktop app with 80+ instant offline deterministic utilities (no LLM calls, no
  extra Electron sprawl), keeping more RAM and CPU headroom free for coding agents and local work.
- **Replace 2+ dozen apps in one shot, curbing Shadow AI and Shadow IT.** Every scattered utility,
  personal browser extension, and ad-hoc web decoder on a developer machine is an ungoverned data
  path. Folding them into one governed surface shrinks vendor and extension sprawl at once:
  everyday decode, format, validate, and redact work stays offline on-device (removing the habit
  of pasting secrets into public chatbots), while browser AI sites (macOS and Windows) and
  coding-agent CLIs in Boltex Enterprise (Claude Code, Gemini CLI on API-key and Google sign-in,
  and Codex, buffered and streaming) pass through pre-model PII and secret masking and, in
  organization deployments, a tamper-evident audit trail.
- **Cut multi-vendor license and token spend.** Replace stacked per-seat bills across enterprise
  browsers, AI gateways, enterprise search, and dozens of point tools with one self-hosted
  deployment (starting at $5.99/seat/month per pillar, $9.99 pairs, or $24.99 Authorize with Aeira
  Catalog, Launcher, Community `.boltpack` Apps, and Mobile included free), bring-your-own LLM with
  zero token markup, and offline deterministic execution that resolves routine developer tasks with
  zero model calls.
- **Governed execution at the endpoint, not another chatbot.** Pair Boltex's local boundary
  (Agent Gateway, governed browser, vault fill, and local recall) with Aeira's ACL-aware retrieval
  so one policy and evidence trail follows both humans and agents.

## Aeira

*The sovereign answer engine. Defensible answers your CISO will actually approve.*

Aeira organizes an organization's knowledge and turns it into answers that survive an audit:
filtered to the caller's identity, cited to their source, reproducible, and provably erasable.

- **Identity-bound access control.** Every query is filtered to what the calling identity is
  entitled to see (region, department, sensitivity, role) from your existing IdP. The agent
  never sees what the user cannot.
- **Provable erasure.** Cryptographic erasure rather than row deletion, designed to support
  GDPR Right to be Forgotten and HIPAA restriction obligations with auditor-acceptable proof.
- **Inside your perimeter.** Indexing, search, embedding, and retrieval run inside your perimeter.
  Aeira makes no outbound model calls; generation, when you want it, runs on your own model.
- **Stable API across tiers.** Applications written against Catalog scale to Federated without
  integration rewrites.

**Tiers.** Catalog (free with every Boltex plan) → Dynamic $999/month (to 10K records) →
Enhanced $4,999/month (to 100K records) → Federated, custom annual contracts (restricted-network
scoped in review, multi-region, dedicated cluster isolation). Customers run their own compute and storage.

Details: [sparcle.app/aeira](https://sparcle.app/aeira/)

---

## Who it is for

Built for regulated teams (defense, federal, finance, healthcare, legal) and for any
organization that wants its IP and customer data to stay inside the firewall. Deployable for
HIPAA, GDPR, DPDPA, SOX, and ITAR programs; compliance policy packs are configurable rather
than automatic, and an architecture review covers what applies to your environment.

- [Solutions by industry](https://sparcle.app/solutions)
- [Architecture](https://sparcle.app/architecture) and [security](https://sparcle.app/security)
- [Trust center](https://sparcle.app/trust): where the model runs, subprocessors, network
  allowlist, incident response, vulnerability disclosure, download verification
- [Docs](https://sparcle.app/docs) and the [pilot program](https://sparcle.app/pilot)

Architecture briefs, security posture documentation, and patent claim summaries are shared
under NDA during pilot evaluation.

## Contact

- Sales and pilots: **bolt@sparcle.app** (security issues: **security@sparcle.app**)
- Vulnerability disclosure: [sparcle.app/trust/vulnerability-disclosure](https://sparcle.app/trust/vulnerability-disclosure)

---

## About this repository

This repository publishes Boltex by Sparcle (formerly Bolt). Every installer, the CLI binaries, the checksum manifest and
its signature are released here, and the installers people run point at exactly these URLs.

It is deliberately public and will stay that way. A private repository does not serve release
assets to an anonymous download: the URL returns 404 without a token, which would break
`curl | sh`, Homebrew, winget, and the update check compiled into every copy of Boltex already
installed. The website source moved to a private repository; the artifacts stay here, because
artifacts are what a download needs to be public.

Proprietary; see [LICENSE](LICENSE) and [NOTICE.txt](NOTICE.txt).

## Verify a download

A checksum proves a file arrived intact. It does not prove who made it, since anyone able to
replace an installer could replace the checksum list in the same action. So the checksum
manifest itself is signed, and the public key is published on our own domain rather than
beside the file it signs, which means forging a download requires compromising both.

```sh
curl -LO https://sparcle.app/releases/latest/SHA256SUMS
curl -LO https://sparcle.app/releases/latest/SHA256SUMS.minisig

# proves origin. If this fails, stop: the checksums cannot be trusted either.
minisign -Vm SHA256SUMS -P 'RWR074VTKBGzGWsQbnByhGrH9pQG5uHOJSgqL8rs5Zu4GQAxZ1C+JIza'

# only once the signature verifies
shasum -a 256 --ignore-missing -c SHA256SUMS
```

Each release also carries `VIRUSTOTAL.md`, a report link per installer, so you can read roughly
seventy independent scanners instead of taking our word for it.

Full instructions, including what we do not yet claim about Apple notarization and Windows
SmartScreen: [sparcle.app/trust/verify-download](https://sparcle.app/trust/verify-download/).

## Report a bug

Found something broken? [Open an issue](https://github.com/SparcleHQ/sparcle.app/issues/new/choose).
Bug reports and feature requests for Boltex and Aeira are tracked here, in public.

**Security vulnerabilities do not go in an issue.** Email <security@sparcle.app>; the policy,
including our response commitments and safe harbor for good-faith research, is at
[sparcle.app/trust/vulnerability-disclosure](https://sparcle.app/trust/vulnerability-disclosure/).
See [SECURITY.md](SECURITY.md).

Anything specific to your own deployment (self-hosting, licensing, procurement) goes to
<bolt@sparcle.app> rather than a public issue.
