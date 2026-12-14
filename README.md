# ⚡ muse-ai — HOWTO Guides by Cyclones92

```
 ██████╗██╗   ██╗ ██████╗██╗      ██████╗ ███╗   ██╗███████╗███████╗ █████╗ ██████╗
██╔════╝╚██╗ ██╔╝██╔════╝██║     ██╔═══██╗████╗  ██║██╔════╝██╔════╝██╔══██╗╚════██║
██║      ╚████╔╝ ██║     ██║     ██║   ██║██╔██╗ ██║█████╗  ███████╗╚██████║ █████╔╝
██║       ╚██╔╝  ██║     ██║     ██║   ██║██║╚██╗██║██╔══╝  ╚════██║ ╚═══██║██╔═══╝
╚██████╗   ██║   ╚██████╗███████╗╚██████╔╝██║ ╚████║███████╗███████║ █████╔╝███████╗
 ╚═════╝   ╚═╝    ╚═════╝╚══════╝ ╚═════╝ ╚═╝  ╚═══╝╚══════╝╚══════╝ ╚═════╝ ╚══════╝
```

**Guides, blueprints, and paste-ready prompts from the lab.** Homelab, Linux, Windows, networking, security, automation — and a growing stack of Muse / AI builds you can steal and make your own. 🌪️

> Every guide runs on example gear — `example.com`, `192.0.2.x`, and a trusty sidekick named `Cyclones92`. Swap in your own values and ride.

## 🗂️ The map

```
guides/
  muse-ai/      # Muse Spaces, prompts & AI workflows 🤖
  linux/        # Linux setup, services, troubleshooting 🐧
  windows/      # Windows setup & administration 🪟
  networking/   # DNS, VPN, firewalls 🌐
  security/     # Hardening & best practices 🔐
  homelab/      # Self-hosted everything 🏠
  automation/   # Scripts, cron & scheduled magic ⏰
templates/
  howto-template.md   # The launchpad for every new guide 🚀
```

New topic? New folder under `guides/`. One topic, one folder, no mercy for clutter.

## 📚 Guides

| Guide | Category | What's inside |
|-------|----------|---------------|
| [Build Specs: Everything We're Working On + Usage](guides/muse-ai/build-specs-everything-were-working-on-and-usage.md) | Muse / AI 🤖 | Two Space blueprints — a static snapshot dashboard + a fullstack usage tracker, with paste-ready Prompts A & B |
| [Build Specs: All My Spaces + Daily Posts](guides/muse-ai/build-specs-all-my-spaces-and-daily-posts.md) | Muse / AI 🤖 | Two more blueprints — a hub where every card opens in a new tab, and a digest ledger that embeds HTML *inside* the Space, with paste-ready Prompts C & D |
| [How to Build Wonton Work](guides/muse-ai/howto-wonton-work.md) | Muse / AI 🤖 | Run a crew of dumpling bot jobs — Instructions / Memory / Skills, a shared Skill library, draft → Deploy, and one numbered list per run, with paste-ready Prompt E 🥟 |
| [How to Build a Local RAG Over Your Own Notes](guides/muse-ai/howto-local-rag-over-your-notes.md) | Muse / AI 🤖 | Chunk, embed, and query your own Markdown notes fully locally — answers that cite the source note, and "not in my notes" when it isn't 🔍 |
| [How to Log Every Job — Usage Snapshots for All Automations](guides/automation/howto-log-every-job-usage-snapshots.md) | Automation ⏰ | Wrap every cron, refresh, and ad-hoc task in before/after usage snapshots under one run ID — honest 0% deltas included 📊 |
| [How to Back Up Large Files to the Cloud in Split Parts](guides/automation/howto-split-part-cloud-backups.md) | Automation ⏰ | Split a ~1 GB backup into parts, update them in place, verify every part's size — no more silently stale "backups" 💾 |
| [Build Spec: Tabbed Start Page](guides/muse-ai/build-spec-tabbed-start-page.md) | Muse / AI 🤖 | All your link pages as tabs in one Space — movable blocks, and link counts verified against the source 🧭 |
| [Build Spec: RSS News Feed From Your OPML](guides/muse-ai/build-spec-rss-news-feed-from-opml.md) | Muse / AI 🤖 | Turn your OPML export into a daily news Space — last 24h only, your groups, junk filtered, dead feeds labeled 📰 |
| [Build Spec: Web-Tools Toolbox](guides/muse-ai/build-spec-web-tools-toolbox.md) | Muse / AI 🤖 | One static Space with JSON, JWT, regex, hash, CIDR, QR and more — client-side only, nothing you paste leaves the page 🧰 |
| [Build Spec: Ask Q&A Over Your Own News Feed](guides/muse-ai/build-spec-ask-qa-news-feed.md) | Muse / AI 🤖 | An Ask button on every article — questions filed in context, researched answers delivered back to the card, sourced or "couldn't verify" ❓ |
| [How to Build a Local LLM Test Lab](guides/homelab/howto-local-llm-test-lab.md) | Homelab 🏠 | A known-answer benchmark battery for local models — auto-scored, dated scorecards, and a runner that tests the model actually loaded 🧪 |
| [How to Export All Your AI Chats](guides/muse-ai/howto-export-all-ai-chats.md) | Muse / AI 🤖 | Your own complete chat archive — incremental exports driven by a watermark, with a usage guard that pauses the backfill near your cap 💾 |
| [How to Prototype in a Space, Then Ship It Standalone](guides/muse-ai/howto-prototype-in-a-space-ship-standalone.md) | Muse / AI 🤖 | Prototype with sample data in a Space, freeze the design, then hand over a standalone package anyone can run 🚀 |
| [How to Run a Post-Quantum Readiness Audit](guides/security/howto-post-quantum-readiness-audit.md) | Security 🔐 | Test what your TLS and SSH actually negotiate — PQ-ready vs classical-only per host, with a verdict and next action for each 🔐 |
| [Prompt: Forget a Topic — Full Delete & Forget](guides/muse-ai/prompt-forget-a-topic.md) | Muse / AI 🤖 | Make your assistant truly forget a topic — plan first, exact-yes gate, kill the jobs that would recreate it, verify with a fresh search 🧹 |
| [Prompt AI for Better Output](guides/muse-ai/prompt-ai-for-better-output.md) | Muse / AI 🤖 | The 5-part prompt anatomy (Role, Task, Context, Constraints, Format), a copy-verbatim master template, and repair phrases that rescue bad answers 🎯 |
| [Prompt: Sanitize Before You Share](guides/muse-ai/prompt-sanitize-before-you-share.md) | Muse / AI 🤖 | Scrub names, emails, IPs, and secrets out of a document before it goes public — with a change report, never a silent edit 🧼 |
| [Prompt: Verify Before You Claim It's Done](guides/muse-ai/prompt-verify-before-you-claim-done.md) | Muse / AI 🤖 | A standing rule that flips AI work to prove-it-first: real checks, result before explanation, estimates labeled ✅ |
| [Prompt: Draft-Only Messages](guides/muse-ai/prompt-draft-only-messages.md) | Muse / AI 🤖 | Nothing sends without your exact approval of the final wording — and the send gets verified in the actual thread ✉️ |
| [Prompt: The Weekly System Audit](guides/muse-ai/prompt-weekly-system-audit.md) | Muse / AI 🤖 | A weekly police-job audit for your AI setup: stuck jobs, backups, permissions, data flows — verdict on top, fixes split into Fixed vs. Needs your OK 🛡️ |
| [Prompt: Privacy-Gated Summaries](guides/muse-ai/prompt-privacy-gated-summaries.md) | Muse / AI 🤖 | Scan before you summarize: category hit-counts only, flagged items never read or summarized, clean items only 🔒 |
| [Prompt: Daily Honest Notes](guides/muse-ai/prompt-daily-honest-notes.md) | Muse / AI 🤖 | A short honest daily note from your AI — what's working, what's slipping — with an immutability rule: past days are never edited 📓 |
| [Prompt: Build a Per-Channel Writing-Voice Profile](guides/muse-ai/prompt-per-channel-writing-voice-profile.md) | Muse / AI 🤖 | Study your real sent texts, emails, and professional messages separately — and draft in the voice that matches the channel ✍️ |
| [Prompt: Recurring Briefing Liveness Pass + Episode Memory](guides/muse-ai/prompt-recurring-briefing-liveness-pass.md) | Muse / AI 🤖 | Re-verify every briefing item is still live before each episode, and remember what past episodes covered — no stale news 🔁 |
| [Prompt: Make Pause / Done Actually Stop the Assistant](guides/muse-ai/prompt-pause-done-stop-the-assistant.md) | Muse / AI 🤖 | Pause and Done as real operations: hunt down every job and reminder tied to a project, change them, and verify — no zombie pings ⏸️ |
| [Template: Standing Instructions](guides/muse-ai/template-standing-instructions.md) | Muse / AI 🤖 | Give your AI a personality doc + an operating-rules doc, so it works your way every session 🧭 |
| [How to set up SSH key login](guides/linux/ssh-key-login.example.md) | Linux 🐧 | Ditch the password, keep the keys — a quick example guide in the house format |
| [How to Sync a Second-Brain Notes Vault Both Ways](guides/homelab/howto-bidirectional-second-brain-sync.md) | Homelab 🏠 | Two-way sync of a Markdown vault between PC and server — three-way merge, deletions propagate, conflicts kept as copies, watcher with review-and-ack 🔄 |
| [How to Build a Tiny Android Chat Client for Your Local LLM](guides/homelab/howto-android-chat-client-local-llm.md) | Homelab 🏠 | A minimal phone client for your own model server — streaming answers, a calm thinking indicator, one-tap model loading 📱 |
| [Prompt: Never Copy Last Week's Report](guides/muse-ai/prompt-never-copy-last-weeks-report.md) | Muse / AI 🤖 | A freshness rule for recurring reports — re-verify live every run, last report is a checklist only, unchecked means UNVERIFIED 📋 |
| [Prompt: Fix Garbled Names in Transcript Summaries](guides/muse-ai/prompt-fix-garbled-names-transcripts.md) | Muse / AI 🤖 | A verification pass on names and attributions in AI transcript summaries — garbles flagged, never silently trusted 🗣️ |
| [Prompt: Photo to Printable Build Blueprint](guides/muse-ai/prompt-photo-to-build-blueprint.md) | Muse / AI 🤖 | One photo of a wooden build becomes a printable sheet — diagram, cut list, tools, steps, scaling notes 📸 |
| [Prompt: Color-Coded Inbox Summarizer](guides/muse-ai/prompt-color-coded-inbox-summarizer.md) | Muse / AI 🤖 | Every thread color-coded — flagged, needs-reply, ticket, FYI — with detailed summaries and paginated batches 🎨 |
| [How to Build a Needs-a-Response Triage Sheet](guides/muse-ai/howto-needs-a-response-triage-sheet.md) | Muse / AI 🤖 | One consolidated sheet of everything awaiting your response — swept from every channel, closable in one sitting 📋 |

## ✍️ Writing a guide?

Grab `templates/howto-template.md`, drop it in the right folder, name it `how-to-do-the-thing.md` (kebab-case or it didn't happen), and link it in the table above.

## License

MIT — see [LICENSE](LICENSE). Take it, build on it, ship something cool. ⚡
