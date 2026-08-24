# Context extraction prompt — zOS / zWiki / zAI → Buzz

Paste everything below the line into a model running locally with read access to
`zOS`, `zWiki`, and `zAI`. It produces one Markdown brief; paste that brief back
into the Buzz session.

Guidance before you run it: it is **read-only** and asks for structure, not
content. It explicitly instructs the model to redact clinical and personal
material. Skim the output before sharing it.

---

You have read access to three local systems: **zOS**, **zWiki**, and **zAI**.

I am deciding how to modify **Buzz** — an open-source, Nostr-relay-backed
workspace (chat channels + forum + DMs + an agent directory + YAML workflows +
git hosting, with a Tauri desktop app and a Flutter mobile app) — so that it
works as a **single-user personal agent hub**, self-hosted, driven from desktop
and phone.

Two adjacent systems are already known and should be treated as given, not
re-described:

- **symbiOS** — a cron-driven daily-brief agent. Read-only Gmail/Calendar/Drive
  sensing; an append-only Ledger of corrections that consolidates weekly into a
  hand-editable `profile.md` with dated, sourced beliefs and permanent
  tombstones; a monthly Reflection audit; Gmail drafting behind a code-enforced
  default-deny action gate. Its stated principle: *"The inbox + plain Markdown
  files are the interface. No chat UI."*
- **pkm-triggers** — a cue→micro-step engine. Markdown triggers with
  frontmatter (priority, event/state cue, precondition predicate, one micro-step,
  receptivity gate, backoff on ignore/dismiss, decay review). Fires on a Claude
  Code SessionStart hook and on a coarse cron for lull cues.

**Your job:** produce a written brief that lets someone who cannot see zOS,
zWiki, or zAI make correct architectural decisions about Buzz. Describe
structure, interfaces, and intent. Do not dump file contents.

**Redaction rules — apply without exception.** Omit all patient, clinical, and
PHI-adjacent material entirely; do not summarize it, do not count it, do not
name files that contain it. Omit credentials, tokens, keys, and API endpoints.
Omit third parties' names and personal details. Where a redaction removes
something structurally important, write `[redacted — clinical]` or
`[redacted — private]` and continue.

Answer in this order, with these headings. Where you do not know, write
"unknown" — a confident wrong answer is worse than a gap.

## 1. What each system is
For zOS, zWiki, and zAI separately: one paragraph on what it is and what problem
it solves. Then: how much of it exists and runs today versus is aspirational;
where it physically runs (which machine, always-on or not); its storage format
and on-disk layout at directory granularity; and how a human interacts with it
today (CLI, files, editor, web, cron, chat).

## 2. How the three relate
Which depends on which. Where they overlap or duplicate each other. Where the
seams are awkward. If any of the three is a successor to or rewrite of another,
say so. Include one ASCII diagram of the data flow between them, and between
them and symbiOS / pkm-triggers.

## 3. The always-on host
What machine is always on. Its OS, rough specs, and whether it has a GPU.
Whether it runs Docker, Postgres, or Redis today. Whether it is reachable from
outside the LAN, and how (Tailscale, VPN, port forward, none). Whether local
model inference runs on it, and if so which runtime and which models.

## 4. Real recurring jobs
List every recurring or repeating job across the three systems that a human or a
cron currently performs. For each: a one-line description; its trigger (time,
event, manual); its cadence; roughly how long it takes; whether it currently
touches a model; and — most important — **whether its failure mode is silent or
loud**. Rank the list by how much you would want an agent to own it. Include the
jobs that are annoying but low-stakes; those are the best first candidates.

## 5. Memory and knowledge
What durable state each system keeps, and in what format. Whether any of it
overlaps symbiOS's `profile.md` / Ledger / tombstones — and if so, which is
authoritative. Whether zWiki is a wiki in the linked-notes sense, and if so what
links look like and whether anything traverses them programmatically. What
search over this content looks like today, and whether it is adequate.

## 6. Action safety
Which of the three can currently change something in the world (send, post,
write, commit, spend, schedule) versus only read. Whether an approval or gating
mechanism exists, and if so its shape. Whether anything ever runs a shell. What
the author's stated or implied posture is on autonomy — where the line between
"just do it" and "ask me first" currently sits, and whether anything documents
that line.

## 7. Interface preferences, as evidenced
Not what would be nice — what the code and docs actually show. Where the author
chose files over UI, or email over chat, or CLI over web. Any place a chat
interface was considered and rejected, and the stated reason. Any explicit
statement about notifications, interruption, or attention. Whether anything is
usable from a phone today.

## 8. Design commitments and stated principles
Quote, verbatim and with file paths, any line in any README, PLAN, or comment
that states a principle, invariant, constraint, or thing deliberately not built.
These matter more than the code. If a document has a "deliberately out of scope"
or "open questions" section, reproduce it.

## 9. What is broken or abandoned
What was started and left unfinished. What is known-broken. What the author has
complained about in comments or commit messages. What has not been touched in
months despite apparently being important.

## 10. The five things you would tell someone
Close with the five things you would most want a collaborator to know before
they proposed changes to any of this — the non-obvious ones, the ones that would
cause a wrong design if missed.
