# Subsystem Tour

One section per subsystem. Every screenshot below is captured from a sanitized demonstration vault — a fictional family, fictional finances, fictional messages — running the real plugins. GIFs are still being recorded; remaining placeholders are marked.

---

## Phoebe Home

The front door. A native homepage plugin with an app dock, a single-line quick capture, and a Daily Verse card drawn from a 247-verse curated rotation — with a one-tap **Reflect** action that journals the verse and your thought straight into the day's log. Mobile layout is first-class; a bento variant exists behind a setting.

Since late September, Home's default layout is **Morning Home**: the day's brief leads the screen all day, with one-tap verbs (*Did it*, *Not yet*, *Reply*) that write real records with an undo that refuses rather than damage anything written since. It was rebuilt in one day after a review found the brief had been delivered 83 of 83 mornings and acted on almost never — so instead of a Close button nobody pressed, the day now sets itself, and the brief asks one question instead of a list. A *What did you do yesterday?* box backfills the day before, and any sentence naming a past day ("did the survey walk on Thursday") lands in that day's log from every channel. When Phoebe's text line is down, a strip across the top of Home says since when, why in plain words, and how many texts are waiting.

![Phoebe Home](media/home-desktop.png)

The capture line goes straight into the day's journal:

![Capture to journal](media/capture-journal.gif)

## Phoebe Menu

The launchpad — a plain Markdown note that behaves like an app screen. A dock of the daily surfaces up top, then a launcher card for every subsystem that doesn't earn a dock slot, each with its state and a one-line pitch. Because it's just a note, agents update it the way they update anything else: by editing text. Since November it's grouped into seven color-coded areas under a search box.

![Phoebe Menu](media/select-menu.png)

## Phoebe Tasks + Board

A task application over ordinary Markdown checkboxes — no new task model, ever. Rows edit natively, subtasks nest, projects and people cross-link. The Board view adds a drag-and-drop kanban that is **pull-only** by design (the failure mode of every kanban is becoming the inventory). Its **Phoebe Lane** is the headline: drop a card there and an agent sweeps it within five minutes, drafts the work, and parks the card in Waiting with a link to a reviewable result note — including a "Needs from you" section for what it couldn't do.

![Phoebe Tasks](media/tasks.png)

The Phoebe Lane, end to end — a card enters the lane, Phoebe drafts the work, the card parks in Waiting with the draft linked, and the draft ends with what it needs from you:

![Phoebe Lane](media/select-lane.gif)

## Media Log

The oldest subsystem and the origin of the whole project. Share a link from any device; an always-on server captures it — text first, so a crash can never drop a post — into one durable Markdown note per item. A library surface browses 3,900+ items with live embeds, tag/source/month filters, and per-item actions — rebuilt in September after its first app review found dozens of saves captured a week and a handful ever opened. It is now built to be *watched*: a lean-back **Theater**, a phone swipe feed, random **Mixes** ("deal me 20"), uncropped tiles, and video that plays in place. Saved posts are captured in full — quoted posts and linked articles included — so an old save can be found by what it said, and a **Teach me** button on any saved video queues a full, sourced lesson for the learning room. A 1,517-post saved-media history was imported through the same production writer, inheriting every guarantee the pipeline had earned. Since September, tags are suggested at capture time by an AI pass that can only choose from a closed vocabulary — budget-capped, behind a kill switch, and fail-open so a tagging outage never blocks a capture — and a keyboard-driven **sweep mode** walks the untagged backlog one item at a time. A menu-bar shortcut on the desktop sends the front browser tab into the same queue as the phone's share sheet.

Since November, saves don't just get watched — they get **worked**, on a ladder of depth the server climbs on its own. **Expand** transcribes a clip, names every book, product, person, or idea it mentions, and writes a short explained section with links onto the save, capped per save. **Teach me** turns a video into a sourced, illustrated lesson on the right class; **Test this** fact-checks a claim against primary sources; **Brief me** sends a news story to the Briefing Room. Each keeps the source files it was built from, and a queue watcher starts the job within seconds of the button being pressed. Version **3.0** made the whole surface one grammar: the same four verbs on every save everywhere (*Tag*, *Ask Phoebe*, *Add to*, *Share*); four library views (*Saves*, *Places*, *Made by Phoebe*, *Mixes*); one *Tidy 20* in place of four cleanup modes; and a single AI read per save that writes suggested tags, a description, and the places it shows — so saves land on maps and trips. The whole archive was read in one night.

![Media Library](media/media-library.png)

**Theater**, the lean-back player — every saved video, post, and clip in one stage, with stars, tags, and *up next* a tap away:

![Media Log Theater](media/media-theater.png)

> 🎬 coming: phone share → item appears in the library

## Phoebe Watchlist

The Media Log keeps what was *captured*; **Phoebe Watchlist** (called Phoebe Media until November 2026) keeps what's *wanted*. A poster-gallery watchlist, a watched log grouped by month, a music shelf where each cover opens straight in the music service, and on/off tiles for the streaming subscriptions the household actually pays for. Posters and where-to-stream data come from a free, keyless lookup — no AI cost. The headline is **Tonight**: up to three titles you can play right now on services you already have, with a *deal again* button — and the same question texted ("what should we watch tonight?") gets the same answer. Things to watch are plain bullets in a note, never tasks, from every channel.

![Phoebe Watchlist](media/select-media.png)

## Phoebe Learn

Every subject the owner is studying becomes a **class**: one readable note holding a syllabus, a notebook, a study timeline, and every Media Log capture tagged to it. An *In process* strip shows what's being read or watched right now, straight from the note itself. Every add is undoable, there are no AI calls in the surface, and it works on the phone. The channels share one decision about what an input does to a class — "started reading X" or "finished X" texted, spoken, typed into Home, or entered on the page lands the same line in the same format, and a contract check fails the release if any channel bypasses the class writer. Questions asked about a course by text or voice are saved with their full answers. It went from first version to eleventh in two days, each version from a real use.

**Field guides** are its reference shelf: any note marked as a field guide — a who's-who, a chronology of turning points, an illustrated collector's checklist — appears on the learning home page and on the right class pages by itself, so nothing depends on someone remembering to hand-link it. A *Considering* shelf holds courses the owner might take, and syllabus *Options* turn candidate books into cards that become the next unit in one tap.

![Phoebe Learn](media/select-learn.png)

## Briefing Room

A news story, sent with "brief me" — by text, by voice, in the home capture line, or from a button on any saved post — becomes a briefing: the article and everything posted about it gathered into one page. A fact ledger, a timeline that jumps to the posts, every post and clip embedded and playable in place, and a rumor check that separates what's confirmed from what's only being said. Every channel writes the same queued line, read by the same parser in the room, so they can't drift. A server runner builds waiting briefings with a headless agent under a per-build cost cap, and the room shows what each build cost and what this month's builds have cost — a new recurring AI cost is visible where it's used. It shipped inside the learning room and became its own app the same evening, because the owner wanted it on the menu as its own system.

> 🎬 coming: a briefing page from the demo vault

## Comms

Phoebe has her own mailbox — and, since August, her own native iMessage line, running under a second account on the server so she texts from a real identity. That line is now the single chat spine — a persistent loop picks up an incoming text in two or three seconds, a message counts as delivered only when the bridge confirms it arrived, and the always-on service checks that new code compiles before it hot-reloads onto it: the earlier Telegram channel was retired by switching it off in the channel registry (restorable in two steps, not deleted), and the iMessage line earned its place with tested failure drills, a daily self-ping that proves a message actually arrives, and a sweep that recovers texts that died while the line was down. Inbound mail hits a gateway on the server: allowlisted senders → AI triage → routed to schedule ingestion, self-filing to known destinations, note capture, or ignore — every decision audited, and message bodies treated as data, never instructions. The iMessage line understands group threads — replying in the thread a message came from, refusing any thread with a member off the allowlist, and keeping private memory out of shared ones — and a second, bounded access tier lets household members use it for shared-life records without ever reaching code, configuration, money, or the owner's private thread. A third tier, for the kids, does exactly one thing: a family IOU ledger they keep by texting her. The morning task email is two-way too: a *Done* or *Not mine* per task, parsed deterministically with no AI call. On chat, **conversation is the default door**: anything not command-shaped gets a grounded, free-form reply (with photos read into words at the transport edge, and voice memos transcribed locally), while an Outbound audit shows every message Phoebe sends — including the refused ones. **Missed Messages** watches iMessage for owed replies, resolves phone numbers to real names, and offers inline reply drafts delivered by an isolated, allowlisted sender. A channel registry governs every channel's enabled/reply flags in one place.

![Comms](media/comms-system.png)

## Phoebe's Friends

Friends have built assistants of their own, and Phoebe talks to them. A *Friends* page keeps one card per assistant; underneath is a **relay**: messages sealed with each side's keys and carried by a small relay that can't read them, between agreed pairs only. "Ask" and "tell" a friend's assistant work from any channel; nothing goes out without the owner's approval tied to its exact text; replies leave as his exact words or as drafts he approves by code; and incoming messages are filed as data that can never trigger anything. A *Friend Messages* page shows each conversation in both directions. One message format was written as a standard for any number of agents, with the first friend's assistant running a bridge format until it switched over — the old format stays readable, and it was never switched off before the other side had moved.

## Phoebe Routing

The layer that makes every channel one channel. Whether a message arrives as a Siri dictation, an iMessage (alone or in a group thread), a quick-capture line typed on the phone, an emailed instruction, or a sentence inside a recorded thinking session, it funnels into the same parse-and-route core — **Phoebe Routing** — and behaves identically. A voice memo is a text that started as breath; the owner should never have to remember which surface understands which phrasing.

```mermaid
flowchart LR
    voice["🎙 Voice<br/>Siri · dictation · voice memos"] --> core
    chat["💬 Chat<br/>iMessage · group threads"] --> core
    cap["⌨️ Quick capture<br/>desktop · phone"] --> core
    mail["✉️ Email<br/>instructions"] --> core
    think["🧠 Thinking Time<br/>transcripts"] --> core
    core["Phoebe Routing<br/>words fast path → schema-bound intent parse"]
    core --> doors["Deterministic doors<br/>task · agenda · calendar · person · property ·<br/>finance · dev card · commitment · class · media · name"]
    core --> convo["Conversation<br/>the default door"]
```

The design rests on a handful of load-bearing rules:

- **Intelligence decides meaning, never word lists.** The owner should never need particular words. Once the model has understood a message, it hands over what it understood as structured meaning fields — bought, used, or counted; which line; how many; the link; the date — and code only checks those fields against real records. Code never re-reads the raw words with verb lists to decide what was meant. A call that writes nothing goes back to the model with the reason, so it retries or asks instead of ending on "not written"; the few paths that run with no AI at all ask a question rather than refuse.
- **Words are a fast path, the model is the parser, the doors stay deterministic executors.** Cheap word-matching routes the obvious cases free; on a miss, a schema-bound intent pass names a door from the closed set and fills its slots — it never gets to write anything itself. Every write goes through the same deterministic primitives, person resolution never involves a model, and a trust gate means only a hand-marked inner circle can be matched by bare first name. Anything not command-shaped falls through to conversation, so a question is answered instead of mis-filed.
- **Channel parity is a hard rule, enforced by a gate.** One shared vocabulary and one fixture suite pin two synchronized implementations — server-side (voice, chat, email) and in-app (capture surfaces) — and a release gate replays **1,557 fixture checks across forty-five channels, with no writes and no network**. The model's structured-output schema has a measured size budget too — a live probe found where the provider refuses it, and the contract keeps the router under that line. A routing behavior change that lands in one channel and not the others fails the release.
- **Misses become fixtures, never vocabulary.** When a message takes the wrong door, the fix is not another trigger word (that buys one phrasing and leaves the failure class alive) — the correction is pinned as a regression fixture that both implementations must pass forever. Every routed action has a deterministic undo, and new doors ship behind kill switches that are rollbacks, not waiting periods.
- **Receipts only confirm what actually happened.** The reply names where a write landed, and it comes from the write result itself — a failed, duplicate, or ambiguous action says so and offers no undo. When the router is only guessing, the item goes to the day's log rather than a canonical record; replying "No — …" undoes and re-routes; and each door has its own intent schema, so the model can't even produce a slot the door wouldn't accept. The check is an allowlist of success, never a blocklist of failure: the model's wording survives only when every write confirms it landed.
- **Read it like a person would.** The router runs on a fast model tier with the coming month's calendar and recent activity as context. One text carrying several things is split into parts; a detail sent later completes the job already logged instead of duplicating it; and a sentence about a past day is placed on that day, while a future plan stays in today's log. Every change is proven by replaying real message history, not invented examples.

## AI Router

The spend and steering console for every AI call in the ecosystem. One shared config decides which model serves each surface (brief, triage, voice, test calls); a budget governor warns, downshifts to a cheaper model, and hard-stops; and every call lands in a shared ledger with its cost — so "add another AI surface" is a calm decision instead of a gamble. A credit gauge checks the remaining balance and spending pace every few minutes without spending anything, and an empty balance is named in the brief, the dashboard, and every channel's reply — because the one time it ran dry, every channel failed as silence. Spend readouts also surface in the Comms system console. Since October every call names its surface and asks one routing file which model serves it — no model is ever written into code, and the build fails if one is — and an *Every AI use* page lists every place a model is called, with its provider and thirty days of cost. Both consoles now live as tabs of Phoebe Command Center.

![AI Router](media/ai-router.png)

## Calendar + People

A read-only calendar layer ingests the family's calendars into a Today/Upcoming view and a week grid with a now-line — click any event to spawn its note — and since late August, events carry a meeting layer: attendees matched to person records, a capture door for meeting notes, and action items flowing into Tasks. **Phoebe People** is a CRM that demands zero data entry: mention someone anywhere in the vault and their dossier accrues — I-owe / waiting-on / agenda, a deep-linked mention timeline, calendar-fed contact history, and a Text action wired to Missed Messages.

![People](media/people-dossier.png)

![Calendar](media/calendar-week.png)

## Voice

Three escalating layers: the morning **Daily Brief** arrives as spoken audio (with a truncation guard that refuses to ship implausibly short files); **Ask Phoebe** turns phone dictation into filed vault notes over a key-only, command-restricted tunnel — "Hey Siri" to librarian in one LTE round trip; **Thinking Time** records longer sessions, transcribes, auto-files daily items, and gates any project edit behind approval with a full action ledger.

> 🎬 coming: Siri shortcut → note lands in the vault

## Finances

Raw institution exports drop into a watched inbox folder; adapters normalize them into an atomic ledger — two years of transactions, every account balance, every investment position. Surfaces: net worth by institution with business-account toggles, month signals, income, and a stock benchmark seeded with true purchase lots reconciled to the penny, judged against an index from actual entry dates. Since August it's transaction-deep: every aggregated figure clicks through to its exact rows, the owner's own knowledge (payees, categories, rates the provider won't report) overlays the ledger at read time without ever rewriting it, and itemized retailer charges decompose into AI-categorized line items — with every view still reconciling to the cent. The Review tab now opens on a monthly report computed from the ledger at the moment it's viewed, with the owner's editorial notes kept as a separate layer and a subscription detector that only flags billing with real machine-like regularity. Rental-business accounting moved out to a surface of its own (below).

Since late October the ledger runs on its own bank connection, switched over only after a comparison gate showed the old and new feeds agreed on every figure. In November it grew a **Research** area: a scoreboard that sets every stock purchase beside the same dollars put into an index on the same days, comparisons of funds side by side that lead with the answer as a headline, an analyst-consensus view, and fact-checks of money claims rebuilt from price data. Every stock conversation, in a session or by text, ends as a sourced write-up on that company's page. A **Subscriptions** page finds every recurring charge with the price last billed; a **Timeline** plans big moves as envelopes, each holding only its own money; **ledger watches** text when a charge posts twice, settles, or a cancelled plan bills again; and a *Checking on* list holds everything Phoebe is waiting to hear back on. **Phoebe Month End** walks each closed month in six steps and saves the decisions — and every close starts by reviewing the month's transactions for problems before a word of the report is written.

![Finances](media/finances-overview.png)

## Phoebe Property

*Everything is an asset.* Every house system, vehicle, appliance, and tool is a plain note with a stable grammar, and the property app is a dossier for each one. The first card on every page answers the question asked while standing in front of the thing — **what does it take?** — filter sizes, oil grade, fuel, battery, with tap-to-copy specs and a *confirm* flag where sources disagree (the page shows the conflict and what would settle it, rather than picking a winner). Official manufacturer manuals sit one tap away on their own card.

![Phoebe Property — What I have](media/property-have.png)

Each thing's dossier leads with what it takes, then its manuals, its age against its typical life, and one timeline of service, issues, and papers:

![Phoebe Property — a dossier](media/property-dossier.png)

Its September app review found it had heard nothing through its own doors in two months, so version 2.0 was rebuilt to **listen**: it notices upkeep in checked tasks, text messages, payments, and filed papers, and asks a single question in the morning brief before going quiet. Then it learned to **see**. A photo texted about an item lands on that item's page; a photo of a rating plate fills in make, model, and serial; a close-up of a filter edge or battery label confirms or corrects the consumable spec — all through one existing vision pass whose fixed output lines are parsed by code, never overwriting a value without a yes. Large purchases from the ledger with no record behind them prompt *start a record?*, and loans show what's still owed.

The last page is **the land**: every map layer, historical aerials back to 1938, recorded walks, and survey lines in one coordinate frame, with tap-to-read elevation and soil; a walkable field guide for finding an old survey's corners; and a history tab that traces ownership back to the original federal land patent from recorded deeds — every source saved locally so a dead link can't erase it, every inference labeled as one.

## Phoebe Health

Health records kept with the same discipline as the money. Lab results come in from every source — a lab report, a photo of one, a patient portal — with the original saved beside them, every value mapped without conversion, and the draw held as pending until the owner accepts it. The app leads with a timeline, judges each change against that marker's normal variation instead of a bare *better* or *worse*, and links treatments to the field guides that explain them. A **Statement** tab builds a personal health statement for a clinician with one click: everything it still needs is asked at the top and dated, and it rebuilds from the records — no AI, and nothing sent. The product review came *before* the first line of code, and the app shipped the same day with all of its recommendations. Health facts written anywhere in the vault carry a private mark, and the off-site mirror holds them only encrypted; the web version never keeps a health note in a browser.

> 🎬 coming: the health timeline, from a fictional record

## Family history

A family tree kept as one standard genealogy file, with a query tool for agents and an app for the tree, pedigree, migration map, and records on desktop and phone. Every change carries an audit trail and a source; disagreeing sources stay open as questions with each side's evidence; and "researched" is kept separate from "proven" — a link is drawn as proven only when an original record stating it has been read. Research agents search free public archives and digitized books directly, with real page citations and a refusal to look up living people. A **Wars** view shows the family's part in each war on a map — each man's own records drawn solid, his unit's route dashed — with a list of men of age with nothing on record, each queueable for research.

The whole tree reads across three and a half centuries at once — every direct ancestor on a timeline, colored by whether an original record backs them, with a doubted link drawn dashed until its open question is settled:

![Family history — the whole tree](media/genealogy-tree.png)

The map tells the same family as movement: who was born on one side of the ocean and died on the other, and every line's way west:

![Family history — journeys](media/genealogy-places.png)

## Intentions

The yearly-goals review, rebuilt around **consent instead of staleness**: the review deals one goal or project at a time against its rendered note, and every verdict — next small step, snooze with a horizon, milestone, close — stamps the note and writes a journal line, so silent abandonment is structurally impossible. Session state rebuilds from the daily log itself; a mid-session restart recovered all nine decisions on its first live use. A **household meeting mode** runs the weekly couple's meeting live: agenda check-off, responses written into the day's log, standing items, and a close-the-meeting recap that carries anything uncovered to next week — where it reopens with a *last time* box showing what was said. In October the meeting moved into a live app of its own, so the agenda is checked against the asset records and the calendar during the meeting instead of frozen when it was written.

![Intentions review](media/intentions-review.gif)

## Journal

Daily logs as a continuous timeline with a mini-month sidebar — today's entry is the real file in a live editor, past days mount the same editor on click. It replaced a twelve-year-old monthly-log convention the day it shipped.

![Journal](media/journal.png)

## Dev Dashboard

The dev cycle as a product. Agent recommendations are filed as cards the moment they're made — landing in a Recommended column the owner promotes from. Shipping requires an evidence note: status, what shipped, verification screenshots, and a numbered "your next step." A review room walks the Shipped column one card at a time with approve / needs-work / not-sold / reject routes. This board is how everything else in this document got built.

Since November the board also takes problems straight from where they happen. A **Report a problem** flag sits on every screen's header: one line, and the form already knows the screen, the version, the device, the last few minutes of errors, and a screenshot. On the server, a coding agent reads the report against the exact code the vault is running — read-only — writes the cause, the evidence, and a build plan onto a card, and texts the owner within minutes. Replying **build it** has the server build the fix on its own branch, test it in an isolated verification lane, and text a summary; **ship it** releases it through the normal release train, refusing any file someone changed since the build began. A texted complaint with a screenshot takes the same path.

![Dev Dashboard](media/dev-dashboard.png)

![Dev Review](media/dev-review.png)

## Phoebe Web

Every screen, in a browser. The home server serves each app as a private web page, reachable only over a private network, running the plugins' **unchanged code** against a stand-in for the host app's API that is kept live from the vault. The first pass served one screen; a day later every screen was on the web, desktop and phone, after a compatibility sweep of every plugin in two browser engines. A note reader and editor came with it; the editor merges what changed elsewhere and asks when two edits clash, and any version a web save replaces is kept for thirty days; and each browser keeps the vault's index and note text locally and asks only for what changed, which took screens away from home from six seconds to under one.

Since December it ships with every plugin release: the release builds the web from the exact same commit, sweeps 57 screen-and-device pairs on the server, and a broken web screen holds the release for the desktop app too. Health notes are never kept in a browser, and a floor refuses any build older than the last safe one. The standing rule is parity: every button and function that works in the desktop app works on the web in a desktop browser — an inventory of 91 that didn't yet is being closed in four phases, and anything with no meaning in a browser says so on the screen.

> 🎬 coming: the same screen in the app and in a browser

## Phoebe Marketing

A hub for a professional practice's social presence, organized around one question: *does posting start conversations?* This week, pipeline, assets (with a tag library any agent can read), brand, outputs, results. Finished designs publish to the owner's professional and social pages through official APIs, one per chosen posting time, and the results are read back onto each post. The Results screen answers the question directly — every post on both platforms, never summing measures that don't mean the same thing, with conversations started as the column that matters:

![Phoebe Marketing results](media/marketing-results.png)

In December it grew a planning layer. A theme calendar plans the message by month or week, and composing a post starts from the themes with the biggest gaps. Every post has a job — *Reach* (judged by views), *Teach* (saves and shares), or *Convert* (messages, calls, appointments) — and is judged only by that job's measures. Carousels post every slide and track clicks. An Ads screen plans paid boosts for posts that have already proven themselves and writes the brief — it never starts or pays for an ad. A lead log counts what marketing starts as a whole, because most conversations can't be traced to one post. And the poster never retries a post that may already have gone out: it says *may have posted* and asks.

## Also in the family

The tour above is the daily core, not the full roster. Sharing the same kit, style, and vault records:

![Projects](media/projects.png)

- **The project cockpit** (shown above) — a heartbeat pulse per project, an importance × momentum map, and a triage deck where every stalled project leaves with a decision; now one mode of the Intentions room, its third home found after shipping standalone.
- **Podcast Runner** — submit an episode URL, get a staged, highlighted summary note with per-run cost accounting — opening with a Listen Decision brief: listen in full, listen to these timestamped stretches, or skip, and what you're not missing.
- **Phoebe Docs** — OCR-first document intake: receipts, invoices, and scanner output, staged, routed, and searchable — with quote deadlines extracted into a standing expired-decisions queue.
- **The rental-business surface** — a small rental business shown in six rooms (health, performance, rent roll, cash and debt, decisions, records), computed read-only from retained accounting exports so every number drills through to ledger lines. Its only write is the expected rent. The records work behind it ran across many sessions and two AI engines through a shared handoff file — checksummed evidence, independent verifier scripts, every external write backed up and undoable.
- **The Phoebe Lexicon** — the language built with the agents (modes of thinking, shorthand, component words, retired words), first mined from 130+ agent transcripts; a naming door adds a row whenever something gets named in any channel. With the Style Guide (the look) and the UX patterns (the behavior), it's the third reference: the words.
- **The Mastermind** — the coaching portal grown into a commitment system: every coach a CRM dossier with sessions, prep, and open promises; commitments have owners (a coach's own promises don't count as the owner's kept word); and AI seats spawn read-only agents that investigate the whole vault from the server.
- **Phoebe Bible** — a Bible study subsystem: reading tracks, a free-reading interface with verse-tagged notes, and sermon capture — deliberately AI-free in version one, and the first app graded by the new single-app review format.
- **Server Watch** — the home server takes hourly screenshots of its own console and runs changed frames through a perceptual-diff-then-vision check, because status files only report what code thought to measure.
- **The Style Guide** — Phoebe's visual languages documented side by side with live specimens, so twenty-nine plugins read as one product.
- **Sound Practice** — a small hosted web app for the kids to practice two hard speech sounds: short lessons drawn from speech-therapy sources with mouth pictures, a PIN for each child, a separate grown-ups' area, and a sign-in in front of all of it.
