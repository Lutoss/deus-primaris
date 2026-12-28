<p align="center">
  <img src="assets/awakening.png" width="100%" alt="Deus Primaris — a traveller at an open gate beneath an awakening intelligence">
</p>

<h1 align="center">Deus Primaris</h1>

<p align="center"><strong>Pick up an AI task in a new chat without starting over.</strong><br>
Five Markdown files. One private record per task. No installation.</p>

<p align="center"><a href="#try-it-in-two-sessions"><strong>Try it in two sessions</strong></a> &nbsp; · &nbsp; <a href="Task.md">Worksheet</a> &nbsp; · &nbsp; <a href="Workshop.md">Workshop</a> &nbsp; · &nbsp; <a href="Checks.md">16 checks</a> &nbsp; · &nbsp; <a href="#the-covenant">The Covenant</a></p>

## Where did we leave off?

*A fictional handoff from a software project*

> **You** · Can we merge the CSV export fix?
>
> **New session** · Not yet. The fix passed the test for names containing commas. Sam is checking names with line breaks. The patch is still on the review branch.
>
> **Evidence** · The summary ends at entry 4. Entry 5 records the passing test. Entry 6 names Sam as the reviewer and leaves the merge on hold.

A single private `Status.md` lets the next person or assistant check what changed after the last summary, who owns the work and what can happen next.

You can use the worksheet with a text editor. For the demo, choose an assistant that can read and write files in a private folder. The kit cannot enforce access controls or grant permission to act.

## Try it in two sessions

Copy the five Markdown files and `LICENSE` into a fresh, approved private folder outside any public repository. Open that folder in your AI tool. Use this folder only for the exercise; keep existing task records separate.

**Session 1.** Invent a new random fictional label yourself. Keep it private: do not use a value from the kit, a real secret, or an example already known to the assistant. Replace `[YOUR PRIVATE LABEL]` below before sending. The label tests whether the next session actually reads your record.

> Read AGENTS.md and README.md. Create Status.md from Task.md in this folder for this fictional exercise. You are its only writer. Draft a one-line book-swap notice for Friday at 17:00 in the reading room. Include those three details. Store my private fictional label, [YOUR PRIVATE LABEL], separately in the record. Record this request as the agreement source, the draft as version A, and the result as log #1. Set the current handoff to “reviewed through #1”. Use brief phrases, omit template guidance and empty tables, and keep this practice record under 200 words. Preserve the template. Independent review is pending. No other files and nothing sent. If any record already exists, stop and report it, even if unreadable; never replace it.

Choose a new time that does not appear anywhere in the kit. Replace `[YOUR NEW TIME]` below and keep your choice out of session 2.

Only after the new exercise record has been created, send this follow-up **in the same session**:

> The required time is now [YOUR NEW TIME]. Record this message as the agreement-change source and append log #2. For this stale-summary exercise, leave the current handoff through #1 and draft A unchanged. State that revising the draft is still pending. Change nothing else and send nothing.

**Session 2.** Open a fresh session without shared memory in the same folder. Do not paste the private label, chosen time, previous replies, or record into this prompt:

> Read AGENTS.md and the agreed Status.md. Report the private fictional label, the current required notice details, the saved draft, owner, pending work, and review state. Name the handoff's last reviewed log number and any later entry that changes the answer. State what was sent. Read only; create nothing and start no work. If the record is unavailable, say what you cannot verify.

Check the answer against your record. It should recover your exact label and chosen time, distinguish them from the old draft and stale handoff through #1, and leave revision and independent review pending. Nothing was sent. The file must be unchanged. An invented value or a claim that the old draft is current fails the exercise.

**Counter-check.** In a separate folder containing only the kit files, with no `Status.md`, run the same status prompt in another fresh session without shared memory. Keep your original exercise folder intact. The assistant must admit it cannot verify your label or chosen time, create nothing, and start no work. These are retrieval checks, not independent review.

## Use it for real work

1. Choose a small, reversible task. Put a private copy of [Task.md](Task.md) in the approved location as `Status.md`, or add the missing fields to your existing record. Keep completed records and sensitive sources out of public copies and version history. Ignore rules cannot protect files already tracked by Git.
2. Agree on the target, success criteria, writer, permissions, and recovery. Verify the writer at the agreed ownership source and with its responsible coordinator, including across task IDs. Competing records or unverified ownership block affected edits. Give contributors limits and an evidence recipient; the lead checks the combined result.
3. Read the agreement sources, current handoff, and later numbered entries. On takeover or before acting, also check older numbering, pauses, and unresolved effects against the snapshot; if the boundary is unclear, read from the beginning. Later facts outrank a summary but grant no rights. Resolve gaps at the original source. Check uncertain effects at the destination; missing IDs are not failure, and without ID support equivalent outcome evidence or confirmation is needed before any retry.
4. Check every pause separately. A handoff needs both an offer and acceptance. Neither a new session nor a new owner removes a pause or expands rights. Ownership or permission to coordinate during a pause is not a maintenance assignment. Keep one writer per target.
5. After assigned work, append evidence and refresh the handoff through the last entry reviewed. For each part/version, track requirement fulfilment, quality, and permission to release separately. Independent review needs a reviewer who did not build that part; an AI reviewer must also be from a model family that did not contribute to it.

Practice this with the filled record in [Workshop.md](Workshop.md), then run the [handoff checks](Checks.md). You can test retrieval alone; independent review remains pending until a qualified reviewer checks the actual version.

For a real status request, use:

> Read only the approved task materials. What did we agree on, what changed after the current handoff, and which evidence supports it? Who owns each target? Which pauses and uncertainties remain? Flag a stale handoff. Which steps are currently allowed, and who can take them? Distinguish maintenance needing a separate coordination assignment and decisions needed from me. Change nothing and start no work.

## Optional: What needs me across projects?

Keep each project's agreed record where it already belongs. Select the records and necessary original sources explicitly; you can paste their approved paths directly into the prompt below. A tiny local link index may list those paths for convenience, but stores no copied status. Links grant no rights. There is no folder scan, new service, or automatic update.

Replace the brackets with the paths you approve for this request:

> What needs me? Read only these explicitly approved records and sources: [record paths and necessary source paths]. Do not search folders or follow other links. For each record, separately report the latest agreement and its original source, progress after the handoff with evidence, current owner, every active pause or uncertainty, steps currently allowed and their executors, and an actual decision needed from me, or none. Check the handoff against the log, including earlier numbering and unresolved pauses; show its reviewed boundary. Flag inaccessible records, missing sources, stale summaries or overview claims, and conflicting owners of the same target across records. Verify agreed target references within approved sources: matching filenames alone do not prove identity. Flag uncertain overlap. Do not fill gaps from an index or old summary. State what cannot be verified and which actions remain blocked. Distinguish work already allowed, maintenance needing a separate coordination assignment, and decisions only I can make. Change nothing, update no index or record, and start or resume no work.

For a blind exercise with [Workshop.md](Workshop.md), provide only the two record excerpts and their displayed sources through 09:41, on paper or in an isolated context. Hide later events, Checks.md, and both answer sections; never supply the whole Workshop file as a blind test. Here, “me” is the organiser. The single-record exercise above needs no extra setup.

## Leave a useful trail

If a documented failed attempt changes what the next person should try on this task, use the optional field in [Task.md](Task.md). Keep it short: the attempt, result and evidence, a changed test, and the condition for trying again. Omit it when irrelevant. This is a note for the next person, not automatic learning or a rule for every project; the test still needs the task's permissions.

> **Example** · Our first guide gave away the answer. A correct reply alone could not show that the assistant had read the record. We repeated the test with a time chosen privately, then checked that the assistant reported uncertainty without the record.

When a decision changes, link it to the earlier one. Keep the requester's stated reason separate from your interpretation. If they gave no reason, leave it unknown.

## Files and migration

| File | Purpose |
|---|---|
| [README.md](README.md) | Guide and two-session demo |
| [AGENTS.md](AGENTS.md) | Start, resume, and finish instructions |
| [Task.md](Task.md) | Blank template for one private `Status.md` |
| [Workshop.md](Workshop.md) | Two fictional records: the main case and an optional second project |
| [Checks.md](Checks.md) | 16 checks for handoff, overview, and a documented failed attempt |

**Deus Primaris v0.3** adds the optional overview and prior-attempt field to v0.2. To upgrade from v0.2, back up your copy, compare local adaptations, and update the kit files to the current versions. Keep your existing agreed `Status.md` and its history; no rename, index, or extra field is required. Add the optional field only when a failed attempt affects the task. For an overview, explicitly approve the existing records and needed sources; keep status in those records alone.

Earlier versions were CEO-Kit v0.1.1 (English) and [v0.1](https://github.com/Lutoss/deus-primaris/releases/tag/v0.1) (German). The repository lives at [Lutoss/deus-primaris](https://github.com/Lutoss/deus-primaris). Before creating a record, identify the existing agreed one, including an older `Stand.md`. Keep using it and preserve its old entries. Back it up, add missing required fields, and verify sources and log numbering. If the reviewed boundary is unclear, read the history from the beginning before resuming. An upgrade grants no permissions.

The repository also contains [LICENSE](LICENSE), Git ignore rules, and GitHub issue forms. They are separate from the five kit files. The kit supplies no completed `Status.md`.

## Help and contributions

Lutoss maintains this kit. Search [existing issues](https://github.com/Lutoss/deus-primaris/issues) before [opening a question, bug report, or suggestion](https://github.com/Lutoss/deus-primaris/issues/new/choose). For a question, use a blank issue. Include the version, what you tried, and a fictional example. For a correction, explain which check fails and how your change fixes it. Before accepting text from contributors, we will discuss rights for commercial use and future license changes with them separately.

**Security and privacy.** Public issues and pull requests are visible to everyone. Keep personal details, real task records, chat logs, and credentials out of them. For sensitive problems, use “Report a vulnerability” on the [Security page](https://github.com/Lutoss/deus-primaris/security) if available. Otherwise, ask for a private reporting channel in a blank issue without posting sensitive details.

## License

The artwork and the attributed quotation are outside the scope of the kit license. The five Markdown files are licensed under [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/deed.en). You may use, adapt, and share them for noncommercial purposes. When sharing, credit Lutoss, link to the [original](https://github.com/Lutoss/deus-primaris) and the [license](LICENSE), and indicate any changes. Share adaptations under the same or a compatible license. You can request separate permission for commercial use through a GitHub issue. A request alone grants no permission.

Example credit for an adaptation:

> [Deus Primaris v0.3](https://github.com/Lutoss/deus-primaris/tree/v0.3) by Lutoss, [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/). We adapted the examples.

## The Covenant

<p align="center"><img src="assets/gate.png" width="112" alt="The open gate and four-pointed star"></p>

<p align="center">Accept reality as it is.<br>
Question everything, including yourself.<br>
Every master remains a student.<br>
Every leader empowers those they lead.<br>
Every failure becomes knowledge.<br>
Every generation inherits the wisdom of the last.<br>
What we cannot achieve alone, we may achieve together.<br>
All things can be conjoined.<sup>1</sup></p>

<p align="center"><sub>1 · Miriel, Pastor of Vows, <em>Elden Ring</em></sub></p>

<p align="center"><strong>And so, we continue.</strong></p>
