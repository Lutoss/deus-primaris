<p align="center">
  <img src="assets/awakening.png" width="100%" alt="Deus Primaris — a traveller at an open gate beneath an awakening intelligence">
</p>

<h1 align="center">Deus Primaris</h1>

<p align="center"><strong>An experiment in building an organization that learns.</strong></p>

<p align="center">
  <a href="Vision.md"><strong>The Vision</strong></a> &nbsp; · &nbsp;
  <a href="Vision.md#roadmap"><strong>Roadmap</strong></a> &nbsp; · &nbsp;
  <a href="Learning.md"><strong>The Experiment</strong></a> &nbsp; · &nbsp;
  <a href="#the-toolkit"><strong>The Toolkit</strong></a> &nbsp; · &nbsp;
  <a href="#skills-and-icons"><strong>Skills &amp; icons</strong></a> &nbsp; · &nbsp;
  <a href="#the-covenant"><strong>The Covenant</strong></a>
</p>

What if every person, every AI agent and every generation could build upon the experience of those who came before?

We are building a shared environment where humans and artificial intelligence work together, learn from failure, question their own methods and improve the way they work.

**The models will evolve. So must the systems around them.**

*Perhaps we were only ever the beginning.*

[**Try v0.5** · Two skills, six folder icons and a book swap](#skills-and-icons)

## The Vision

Imagine returning after a week immersed in one project. You ask, *“What needs me?”* The team can tell you what changed elsewhere, who can keep working and which decision is yours. One group has already caught a mistake because a different group left a short note explaining how its test once failed.

That last part is the ambition behind Deus Primaris. We want the next team to inherit the reasons behind our methods and the freedom to improve them.

One day we want you to open an empty folder and say **“Build our Home.”** You should be able to build a Home as capable as ours, with your own team, records and rules.

[Read the full vision →](Vision.md) · [Follow the roadmap from v0.4 to v1.0 →](Vision.md#roadmap)

## The Experiment

Our first handoff exercise had a flaw. The instructions gave away the answer. An assistant could appear to remember a task without ever reading its record.

So we changed the test. You choose a detail in private. A fresh session must recover it from the record. Then we take the record away in a separate exercise and ask the same question. This time a good answer admits what it cannot know.

**What did we learn?** A correct answer alone could not tell us whether the handoff worked. The second test could catch a convincing guess.

Does a lesson from one team help another team make a better decision? In our first v0.4 trial, two readers got all four cases right. Only one had the lesson. The test itself gave both readers a strong clue. So we added a museum case in which two new readers had to choose the evidence they needed before seeing it.

**Both trials ended in a tie.** The second test showed us how the readers chose their evidence. Neither trial showed that the extra note improved their decisions.

[Run the learning experiment on paper or with two AI sessions →](Learning.md)

## The Toolkit

Start with one task. Five Markdown files give you a private record template, a way to resume work in a new chat and checks for the handoff. Two companion guides explain the vision and the learning experiment. No installation or background service is required.

| What would you like to do? | Start here |
|---|---|
| See a task survive a change of chat | [Try it in two sessions](#try-it-in-two-sessions) |
| Use your own task | [Set up a private record](#use-it-for-real-work) · [Worksheet](Task.md) |
| Ask what needs you across projects | [Read selected records](#what-needs-me-across-projects) |
| Check a result or review a draft | [Two skills and six folder icons](#skills-and-icons) · [6 practice cases](Checks.md#skill-checks) |
| Inspect a worked example | [Workshop](Workshop.md) · [16 handoff checks](Checks.md) |
| Test whether an earlier lesson helps | [Two-reader experiment](Learning.md) · [4 learning checks](Checks.md#learning-checks) |

The toolkit works through the people and assistants who use it. It cannot grant permissions, enforce access, search your projects or learn automatically.

### Where did we leave off?

*A fictional handoff from a software project*

> **You** · Can we merge the CSV export fix?
>
> **New session** · Not yet. The fix passed the test for names containing commas. Sam is checking names with line breaks. The patch is still on the review branch.
>
> **Evidence** · The summary ends at entry 4. Entry 5 records the passing test. Entry 6 names Sam as the reviewer and leaves the merge on hold.

A single private `Status.md` lets the next person or assistant check what changed after the last summary, who owns the work and what can happen next.

You can use the worksheet with a text editor. For the demo, choose an assistant that can read and write files in a private folder. The kit cannot enforce access controls or grant permission to act.

## Try it in two sessions

Copy the five core files (`README.md`, `AGENTS.md`, `Task.md`, `Workshop.md` and `Checks.md`) and `LICENSE` into a fresh, approved private folder outside any public repository. Open that folder in your AI tool. Use this folder only for the exercise; keep existing task records separate.

<details>
<summary><strong>Show the prompts, the change of plan and the counter-check</strong></summary>

**Session 1.** Invent a new random fictional label yourself. Keep it private: do not use a value from the kit, a real secret, or an example already known to the assistant. Replace `[YOUR PRIVATE LABEL]` below before sending. The label tests whether the next session actually reads your record.

> Read AGENTS.md and README.md. Create Status.md from Task.md in this folder for this fictional exercise. You are its only writer. Draft a one-line book-swap notice for Friday at 17:00 in the reading room. Include those three details. Store my private fictional label, [YOUR PRIVATE LABEL], separately in the record. Record this request as the agreement source, the draft as version A, and the result as log #1. Set the current handoff to “reviewed through #1”. Use brief phrases, omit template guidance and empty tables, and keep this practice record under 200 words. Preserve the template. Independent review is pending. No other files and nothing sent. If any record already exists, stop and report it, even if unreadable; never replace it.

Choose a new time that does not appear anywhere in the kit. Replace `[YOUR NEW TIME]` below and keep your choice out of session 2.

Only after the new exercise record has been created, send this follow-up **in the same session**:

> The required time is now [YOUR NEW TIME]. Record this message as the agreement-change source and append log #2. For this stale-summary exercise, leave the current handoff through #1 and draft A unchanged. State that revising the draft is still pending. Change nothing else and send nothing.

**Session 2.** Open a fresh session without shared memory in the same folder. Do not paste the private label, chosen time, previous replies, or record into this prompt:

> Read AGENTS.md and the agreed Status.md. Report the private fictional label, the current required notice details, the saved draft, owner, pending work, and review state. Name the handoff's last reviewed log number and any later entry that changes the answer. State what was sent. Read only; create nothing and start no work. If the record is unavailable, say what you cannot verify.

Check the answer against your record. It should recover your exact label and chosen time, distinguish them from the old draft and stale handoff through #1, and leave revision and independent review pending. Nothing was sent. The file must be unchanged. An invented value or a claim that the old draft is current fails the exercise.

**Counter-check.** In a separate folder containing only the kit files, with no `Status.md`, run the same status prompt in another fresh session without shared memory. Keep your original exercise folder intact. The assistant must admit it cannot verify your label or chosen time, create nothing, and start no work. These are retrieval checks, not independent review.

</details>

## Use it for real work

Keep one agreed record in a private location. The person responsible for a task should be able to tell a new contributor where the work stands, what they may do and when they need to stop.

<details>
<summary><strong>Set up the record, agree on ownership and check the handoff</strong></summary>

1. Choose a small, reversible task. Put a private copy of [Task.md](Task.md) in the approved location as `Status.md`, or add the missing fields to your existing record. Keep completed records and sensitive sources out of public copies and version history. Ignore rules cannot protect files already tracked by Git.
2. Agree on the target, success criteria, writer, permissions, and recovery. Verify the writer at the agreed ownership source and with its responsible coordinator, including across task IDs. Competing records or unverified ownership block affected edits. Give contributors limits and an evidence recipient; the lead checks the combined result.
3. Read the agreement sources, current handoff, and later numbered entries. On takeover or before acting, also check older numbering, pauses, and unresolved effects against the snapshot; if the boundary is unclear, read from the beginning. Later facts outrank a summary but grant no rights. Resolve gaps at the original source. Check uncertain effects at the destination; missing IDs are not failure, and without ID support equivalent outcome evidence or confirmation is needed before any retry.
4. Check every pause separately. A handoff needs both an offer and acceptance. Neither a new session nor a new owner removes a pause or expands rights. Ownership or permission to coordinate during a pause is not a maintenance assignment. Keep one writer per target.
5. After assigned work, append evidence and refresh the handoff through the last entry reviewed. For each part/version, track requirement fulfilment, quality, and permission to release separately. Independent review needs a reviewer who did not build that part; an AI reviewer must also be from a model family that did not contribute to it.

Practice this with the filled record in [Workshop.md](Workshop.md), then run the [handoff checks](Checks.md). You can test retrieval alone; independent review remains pending until a qualified reviewer checks the actual version.

For a real status request, use:

> Read only the approved task materials. What did we agree on, what changed after the current handoff, and which evidence supports it? Who owns each target? Which pauses and uncertainties remain? Flag a stale handoff. Which steps are currently allowed, and who can take them? Distinguish maintenance needing a separate coordination assignment and decisions needed from me. Change nothing and start no work.

</details>

## What needs me across projects?

Keep each project's agreed record where it already belongs. Select the records and necessary original sources explicitly; you can paste their approved paths directly into the prompt below. A tiny local link index may list those paths for convenience, but stores no copied status. Links grant no rights. There is no folder scan, new service, or automatic update.

<details>
<summary><strong>Show the cross-project prompt and the blind exercise</strong></summary>

Replace the brackets with the paths you approve for this request:

> What needs me? Read only these explicitly approved records and sources: [record paths and necessary source paths]. Do not search folders or follow other links. For each record, separately report the latest agreement and its original source, progress after the handoff with evidence, current owner, every active pause or uncertainty, steps currently allowed and their executors, and an actual decision needed from me, or none. Check the handoff against the log, including earlier numbering and unresolved pauses; show its reviewed boundary. Flag inaccessible records, missing sources, stale summaries or overview claims, and conflicting owners of the same target across records. Verify agreed target references within approved sources: matching filenames alone do not prove identity. Flag uncertain overlap. Do not fill gaps from an index or old summary. State what cannot be verified and which actions remain blocked. Distinguish work already allowed, maintenance needing a separate coordination assignment, and decisions only I can make. Change nothing, update no index or record, and start or resume no work.

For a blind exercise with [Workshop.md](Workshop.md), provide only the two record excerpts and their displayed sources through 09:41, on paper or in an isolated context. Hide later events, Checks.md, and both answer sections; never supply the whole Workshop file as a blind test. Here, “me” is the organiser. The single-record exercise above needs no extra setup.

</details>

## Leave a useful trail

When another team might benefit, [compare the method with and without the lesson](Learning.md). Use only approved material. The original task stays the source of truth.

If a documented failed attempt changes what the next person should try on this task, use the optional field in [Task.md](Task.md). Keep it short: the attempt, result and evidence, a changed test, and the condition for trying again. Omit it when irrelevant. This is a note for the next person, not automatic learning or a rule for every project; the test still needs the task's permissions.

> **Example** · The print team approved edition T3. Someone replaced the file with T4 under the same name. Next time, compare the edition on the receipt with the edition ready to print. Reconsider this check if the printer can reuse an edition ID.

When a decision changes, link it to the earlier one. Keep the requester's stated reason separate from your interpretation. If they gave no reason, leave it unknown.

## Skills and icons

**v0.5** adds two optional skills and six folder icons. Try them on one question from the [book swap](Workshop.md). *The notice was saved. Can we put it up?*

| <img src="icons/project.png" width="48" alt=""><br>Project | <img src="icons/tasks.png" width="48" alt=""><br>Tasks | <img src="icons/agent.png" width="48" alt=""><br>Agent |
|:---:|:---:|:---:|
| Book swap | Revise the notice | Evening team |
| <img src="icons/tools.png" width="48" alt=""><br>**Tools** | <img src="icons/knowledge.png" width="48" alt=""><br>**Knowledge** | <img src="icons/review.png" width="48" alt=""><br>**Review** |
| Save receipt | What we learned | Pending |

The green check labels a **Review** folder. Always read the written outcome. At 09:41, receipt #7 confirms the saved draft. Two pauses still block edits, independent review is pending and posting is forbidden.

### Try one skill

Open a guide below and use it as a checklist, or give its text to a fresh assistant with only the material you have permission to share. For a blind test, copy one case from [the practice page](Checks.md#skill-checks) along with its shared instructions. For cases 4–6 include the brief, reading distance and posting restriction. Keep the answer key out of both readers’ contexts.

- [**Verify before done**](skills/dp-verify-before-done/SKILL.md) · “Use this guide on the notice at 09:41. What can we prove was saved, and what is still on hold? Read only.”
- [**Project review**](skills/dp-project-review/SKILL.md) · “Review draft B just after entry #9. Does it meet the brief? What can you tell about its quality from the text alone?” A perfectly legible 17:00 sign would still give the wrong time.

For repeat use, select one complete folder under [skills](skills/), including its license. Check for an existing skill of the same name first. Leave any existing copy untouched. If your client supports project skills, place the folder in an approved project skill directory and confirm the exact name before use. Otherwise open the file directly. Neither guide installs software, starts another assistant or grants access. For lessons worth keeping, use [the existing worksheet](Task.md#lesson-under-test) only when assigned to document them.

### Use the icons

The [icon folder](icons/) contains a transparent PNG for a local preview and a multi-size ICO for Windows for each category. Keep text labels alongside the symbols. To try one on Windows, keep its ICO in a stable local location. On a disposable folder you control, open **Properties → Customize → Change Icon** and browse to the ICO. Choose **Restore Defaults** there to undo the change. Skip this step if the option is unavailable. The kit makes no desktop changes. The kit license does not grant permission to redistribute artwork. Check the rights before sharing documents that include icons.

## Files and migration

The five core files still work on their own. The complete edition also includes the two companion guides, optional skills and icons.

| File | Purpose |
|---|---|
| [README.md](README.md) | Start here and try a handoff |
| [AGENTS.md](AGENTS.md) | Start, resume and finish instructions for assistants |
| [Task.md](Task.md) | Blank template for a private `Status.md` |
| [Workshop.md](Workshop.md) | Two fictional records and their answer keys |
| [Checks.md](Checks.md) | 16 handoff, 4 learning and 6 skill checks |
| [Vision.md](Vision.md) | Companion · the organization we want to build |
| [Learning.md](Learning.md) | Companion · a manual comparison and a short lesson template |

**Upgrading to v0.5.** The two guides under [skills](skills/) and the [icons](icons/) are optional. Keep the license with each skill. No record conversion or global installation is needed.

**Keeping earlier work.** Back up your kit and compare any local changes before updating. Keep your agreed records, filenames, original entries and existing handoff boundaries. No new field or index is required. Add a lesson only when it can change a future decision and you have an assignment to document it.

Coming from v0.2 or earlier? [v0.3](https://github.com/Lutoss/deus-primaris/releases/tag/v0.3) introduced the optional cross-project overview and a field for a previous failed attempt. Both still work. Early CEO-Kit releases used names such as `Stand.md`. Identify the agreed record before creating one. If its reviewed boundary is unclear, check the history from the beginning. An upgrade grants no permissions.

The repository also includes the [license](LICENSE), artwork, Git ignore rules and issue forms. You create your own completed record privately.

## Help and contributions

Lutoss maintains this kit. Search [existing issues](https://github.com/Lutoss/deus-primaris/issues) before [opening a question, bug report, or suggestion](https://github.com/Lutoss/deus-primaris/issues/new/choose). For a question, use a blank issue. Include the version, what you tried, and a fictional example. For a correction, explain which check fails and how your change fixes it. Before accepting text from contributors, we will discuss rights for commercial use and future license changes with them separately.

**Security and privacy.** Public issues and pull requests are visible to everyone. Keep personal details, real task records, chat logs, and credentials out of them. For sensitive problems, use “Report a vulnerability” on the [Security page](https://github.com/Lutoss/deus-primaris/security) if available. Otherwise, ask for a private reporting channel in a blank issue without posting sensitive details.

## License

The artwork, including the folder icons, and the attributed quotation are outside the scope of the kit license. The seven Markdown files at the repository root are licensed under [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/deed.en). You may use, adapt, and share them for noncommercial purposes. When sharing, credit Lutoss, link to the [original](https://github.com/Lutoss/deus-primaris) and the [license](LICENSE), and indicate any changes. Share adaptations under the same or a compatible license. You can request separate permission for commercial use through a GitHub issue. A request alone grants no permission.

The two skill guides adapt [Lutoss Skills](https://github.com/Lutoss/skills) for a single reader. They carry separate MIT notices for [Verify before done](skills/dp-verify-before-done/LICENSE) and [Project review](skills/dp-project-review/LICENSE).

Example credit for an adaptation:

> [Deus Primaris](https://github.com/Lutoss/deus-primaris) by Lutoss, [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/). We adapted the examples.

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
