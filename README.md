# Phoebe

*Called Select until November 2026.*

**A personal operating system, built inside an Obsidian vault, operated by AI agents.**

Phoebe is not a product. It's one person's working life — tasks, calendar, people, media, finances, goals, communications — run through a single Markdown vault of some 43,000 files, with twenty-nine custom plugins as the interface — inside Obsidian on the desktop and phone, and on a private web page from any browser — and AI agents as the engineering team, the operations staff, and the librarian.

This repo contains no code. It's a demonstration: screenshots, recordings, architecture notes, and the real, dated history of how the system was built. The short version of that history is the reason this repo exists — **the application layer, the server runtime, the agent workflow, and most of the subsystems below were built in about three weeks of evenings**, through conversation.

---

## What it does today

Every one of these is a live surface in real use, not a demo:

| Subsystem | What it does |
|---|---|
| **Phoebe Home** | Native homepage led all day by **Morning Home** — the morning brief with one-tap verbs that write real records — plus the app dock, a capture line that understands "did X on Thursday", a daily verse, and a strip that says so whenever the text line is down |
| **Phoebe Tasks + Board** | Task app over plain Markdown checkboxes; a kanban with a **Phoebe Lane** — drag a card there and an agent drafts the work within five minutes |
| **Media Log** | Always-on capture pipeline: share a link from a phone or a browser tab, a server ingests it into a 3,900+ item library built to be *watched* — a lean-back Theater, a phone swipe feed, random Mixes — and, since 3.0, the same four verbs on every save, one AI read per save for tags, a description, and the places it shows on a map, and a ladder of depth the server builds on its own: **Expand**, **Teach me**, **Test this**, **Brief me** |
| **Phoebe Watchlist** | What to watch and hear: a poster-gallery watchlist, a watched log, streaming subscriptions, and a **Tonight** deal of three titles you can actually play right now |
| **Briefing Room** | Ask for a briefing on a news story from any channel, or from a button on any saved post; the server builds a page — fact ledger, timeline, every post and clip embedded, a rumor check — with each build's cost shown in the room |
| **Phoebe Learn** | Every subject being studied becomes a class — one readable note holding syllabus, notebook, timeline, and the media captured for it, fed from every channel — with **Field guides** (reference works that shelve themselves) and a one-tap *Teach me* on any saved video |
| **Comms** | Phoebe has her own mailbox and her own iMessage line — one chat spine that picks up a text in two or three seconds and counts a message delivered only when the bridge confirms it, with a daily delivery self-test, group threads, bounded access tiers for household members (the kids' tier does one thing: a family IOU ledger), a triaged mail gateway, and free-form conversation as the default door |
| **Phoebe's Friends** | Talking to other people's assistants: sealed messages to a friend's assistant through a relay that can't read them, "ask" and "tell" from any channel, every outgoing message approved on its exact text, incoming messages filed as data that can never trigger anything, and one message standard written for many agents |
| **Phoebe Routing** | One channel-agnostic parse-and-route brain behind every channel: the same words do the same thing texted, spoken, typed, or emailed — one model turn reads the thread and hands over what it understood as structured meaning fields, deterministic doors check them against real records, receipts only confirm writes that happened, and mis-routes are pinned as regression fixtures. *Intelligence decides meaning, never word lists* |
| **AI Router** | Every AI call in the ecosystem priced, attributed, and budget-capped — model steering per surface, spend at a glance, a governor with a hard stop |
| **Calendar + People** | Read-only family calendar layer; a CRM that harvests @mentions from notes instead of demanding data entry |
| **Voice** | Spoken morning brief; "Hey Siri, Ask Phoebe" from a phone over a secured tunnel; dictated thinking sessions that file themselves |
| **Finances** | A living balance sheet over a direct bank feed: every account, penny-reconciled stock lots, every purchase scored against an index bought the same day, research that compares funds and answers in a headline, a subscriptions page, envelope planning for big moves, ledger watches that text when a charge posts twice — and a **Month End** app that walks each closed month in six steps |
| **Phoebe Property** | Everything is an asset: every house system, vehicle, and tool leads with what it consumes, carries its manuals and photos, and *hears* finished upkeep from tasks, texts, payments, and papers — plus a portal for the land itself, with historical aerials, survey lines, and its ownership history |
| **Phoebe Health** | Health records kept like financial records: lab results imported with their originals and reviewed before they count, and a one-click personal health statement for a clinician — no AI, and nothing sent. Health facts travel only encrypted in the off-site mirror |
| **Family history** | A family tree in one standard file with an audit trail on every change, a migration map, a view of the family's part in each war, and evidence rules strict enough that a link is "proven" only when an original record has been read |
| **Intentions** | Consent-based goal review — every goal gets a periodic verdict, so silent abandonment is structurally impossible — plus the weekly household meeting, run live |
| **Dev Dashboard** | The dev cycle itself as a kanban: agent recommendations land as cards, ships require evidence, review is a click-through room — and a **Report a problem** flag on every screen: an agent on the server diagnoses it against the exact code running and texts the cause; reply **build it** and the server builds the fix, **ship it** and it's released |
| **Phoebe Web** | Every screen as a private web page served from the home server over a private network, running the plugins' unchanged code — shipped with every plugin release after a sweep of 57 screen-and-device pairs, health notes never kept in a browser, and a standing rule that every button on the desktop works on the web |
| **Phoebe Marketing** | A professional practice's social presence around one question — does posting start conversations? Themes planned by month, a job for every post judged by its own measures, posting through official APIs, results read back, and a lead log for marketing as a whole |
| **Sound Practice** | A small hosted app for the kids to practice two hard speech sounds, with lessons from speech-therapy sources and a separate grown-ups' area |

<table>
  <tr>
    <td width="25%"><a href="https://cobbenterprises.github.io/select-showcase/SUBSYSTEMS.html#phoebe-home"><img src="media/home-desktop.png" alt="Phoebe Home"/><br/><sub><b>Home</b></sub></a></td>
    <td width="25%"><a href="https://cobbenterprises.github.io/select-showcase/SUBSYSTEMS.html#phoebe-tasks--board"><img src="media/tasks.png" alt="Tasks"/><br/><sub><b>Tasks + Board</b></sub></a></td>
    <td width="25%"><a href="https://cobbenterprises.github.io/select-showcase/SUBSYSTEMS.html#media-log"><img src="media/media-library.png" alt="Media Library"/><br/><sub><b>Media Library</b></sub></a></td>
    <td width="25%"><a href="https://cobbenterprises.github.io/select-showcase/SUBSYSTEMS.html#finances"><img src="media/finances-overview.png" alt="Finances"/><br/><sub><b>Finances</b></sub></a></td>
  </tr>
  <tr>
    <td width="25%"><a href="https://cobbenterprises.github.io/select-showcase/SUBSYSTEMS.html#comms"><img src="media/comms-system.png" alt="Comms"/><br/><sub><b>Comms</b></sub></a></td>
    <td width="25%"><a href="https://cobbenterprises.github.io/select-showcase/SUBSYSTEMS.html#ai-router"><img src="media/ai-router.png" alt="AI Router"/><br/><sub><b>AI Router</b></sub></a></td>
    <td width="25%"><a href="https://cobbenterprises.github.io/select-showcase/SUBSYSTEMS.html#intentions"><img src="media/intentions-review.png" alt="Intentions"/><br/><sub><b>Intentions</b></sub></a></td>
    <td width="25%"><a href="https://cobbenterprises.github.io/select-showcase/SUBSYSTEMS.html#dev-dashboard"><img src="media/dev-dashboard.png" alt="Dev Dashboard"/><br/><sub><b>Dev Dashboard</b></sub></a></td>
  </tr>
  <tr>
    <td width="25%"><a href="https://cobbenterprises.github.io/select-showcase/SUBSYSTEMS.html#phoebe-watchlist"><img src="media/select-media.png" alt="Phoebe Watchlist"/><br/><sub><b>Watchlist</b></sub></a></td>
    <td width="25%"><a href="https://cobbenterprises.github.io/select-showcase/SUBSYSTEMS.html#phoebe-learn"><img src="media/select-learn.png" alt="Phoebe Learn"/><br/><sub><b>Phoebe Learn</b></sub></a></td>
    <td width="25%"><a href="https://cobbenterprises.github.io/select-showcase/SUBSYSTEMS.html#phoebe-marketing"><img src="media/marketing-results.png" alt="Phoebe Marketing"/><br/><sub><b>Marketing</b></sub></a></td>
    <td width="25%"><a href="https://cobbenterprises.github.io/select-showcase/SUBSYSTEMS.html#phoebe-menu"><img src="media/select-menu.png" alt="Phoebe Menu"/><br/><sub><b>Phoebe Menu</b></sub></a></td>
  </tr>
  <tr>
    <td width="25%"><a href="https://cobbenterprises.github.io/select-showcase/SUBSYSTEMS.html#phoebe-property"><img src="media/property-have.png" alt="Phoebe Property"/><br/><sub><b>Property</b></sub></a></td>
    <td width="25%"><a href="https://cobbenterprises.github.io/select-showcase/SUBSYSTEMS.html#phoebe-property"><img src="media/property-dossier.png" alt="A Property dossier"/><br/><sub><b>Property dossier</b></sub></a></td>
    <td width="25%"><a href="https://cobbenterprises.github.io/select-showcase/SUBSYSTEMS.html#family-history"><img src="media/genealogy-tree.png" alt="Family history"/><br/><sub><b>Family history</b></sub></a></td>
    <td width="25%"><a href="https://cobbenterprises.github.io/select-showcase/SUBSYSTEMS.html#family-history"><img src="media/genealogy-places.png" alt="Family journeys"/><br/><sub><b>Family journeys</b></sub></a></td>
  </tr>
</table>

Every pixel above is real plugins over fictional data: screenshots come from a sanitized demonstration vault (a fictional family, fictional finances, fictional messages), never from the live system. They were retaken on the renamed builds in November 2026; the newest subsystems aren't pictured yet.

Full tour with screens: **[SUBSYSTEMS.md](SUBSYSTEMS.md)**

---

## The interesting part

The novelty isn't any single feature. It's the working relationship:

- **Agents are the engineering team.** Nearly every plugin, runner, and pipeline was designed, written, deployed, and verified by AI agents (multiple, interchangeable, across two machines) directed in plain conversation. The human's role is product owner: pick, reject, redirect.
- **The process is itself a subsystem.** Recommendations from agents land on a kanban board the moment they're made. Nothing ships without a written card note and verification evidence. A one-record-per-event rule keeps a single source of truth for every change.
- **The vault is the substrate.** Everything is plain Markdown files in folders. Every "app" is a view over files the owner could edit by hand. No databases to migrate away from, no lock-in — the system could be abandoned tomorrow and the notes would still be notes.
- **The channels are mouths; the brain is shared.** Voice, chat, email, and capture all funnel through one routing layer — **Phoebe Routing** — where a model parses intent but only deterministic doors can write, and a release gate replays 1,557 fixture checks across forty-five channels against its synchronized implementations. The same sentence behaves identically everywhere, by construction.
- **Autonomy is structural, not promised.** Nothing leaves the household without the owner's yes on its exact text. Message bodies are data, never instructions. Outbound channels are allowlisted and double-gated. Every AI call is priced, attributed, and budget-capped. Even a fix the system builds for itself waits for a two-word reply before it ships.

How the architecture works: **[HOW-IT-WORKS.md](HOW-IT-WORKS.md)**
How the partnership works — and how it stays agent-independent: **[ENGINEERING.md](ENGINEERING.md)**

---

## The history

The system kept its own records as it was built — a changelog of every ship, and a narrative timeline distilled from it. The sanitized public cut is here:

**[TIMELINE.md](TIMELINE.md)** — from a named vision (December 2025), through a capture pipeline and months of ecosystem research, to a five-day sprint in July 2026 in which the vault became an operating system — the week it had to prove it could be lived in, the fortnight it went public and hardened itself, the seventeen days when it went transaction-deep, learned to review itself with three different AI engines at once, and got a phone line of its own — and the five weeks after that, when every channel collapsed into one conversation spine, the tests learned to guard the real vault, and the system grew rooms for learning, watching, and outreach — and the ten days after that, when every room was graded by whether it was actually *used*, and the ones that failed were rebuilt the same day — six weeks of depth, when the money learned to remember and plan, health records came home, and the text line was rebuilt around one model turn — and, in November, the day she got her name, followed by three weeks in which every screen reached the web, a problem report could become a shipped fix by text, and she began talking to other people's assistants.

It includes the mistakes, kept on purpose.

And the scale is verifiable, not vibes: **1,808** changelog entries, **1,860** dev-cycle cards (277 of them signed off in the owner's review room), **29** plugins from **~156,000** lines of agent-written source, **3,913** captured media items, **69** scheduled server jobs — all of it inside a **$50/month** AI budget for metered calls, with a hard stop. Full stats in the [timeline](TIMELINE.md#by-the-numbers).

---

*Phoebe is a personal system and is not distributed. Questions and conversation are welcome via issues.*

*The name comes from Romans 16, where Paul calls Phoebe "a helper of many" and trusts her to carry his letter. For the curious, it also stands for **P**ersonal **H**ub **O**f **E**verything, **B**acked by **E**vidence.*
