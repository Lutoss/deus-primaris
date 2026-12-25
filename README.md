# CEO-Kit · Pick up a task in a fresh AI session

Keep the agreement, progress, and next step in one private Markdown file. A teammate or AI assistant can take over without reading the original chat.

[Quick start](#try-it-in-two-sessions) · [Worksheet](Task.md) · [Practice handoff](Workshop.md) · [Checks](Checks.md) · [Help](#help-and-contributions) · [Releases](https://github.com/Lutoss/ceo-kit/releases)

**What a handoff looks like**

| Question | Example answer |
|---|---|
| What did we agree on? | Draft a notice for a book swap. No posting or sending. |
| What changed? | The draft is ready. Nothing was sent. |
| What comes next? | An independent reviewer checks the day, time, and room. |

You can use the worksheet with a text editor alone. The two-session demo needs an AI tool that can read and write files in an approved private workspace. No installation or API key is required by the kit.

## Try it in two sessions

Copy the five Markdown files and `LICENSE` into a new private workspace outside any public repository. Open that folder in your AI tool. If the tool does not read [AGENTS.md](AGENTS.md) automatically, ask it to do so.

In the first session, give the assistant this task.

> Read AGENTS.md and README.md. If no task record exists, create Status.md once from Task.md in this folder. You are the sole editor of the record. Draft a one-line notice for a fictional book swap on Friday at 17:00 in the reading room. The line must include the day, time, and room. Put the draft in the record, note that nothing was sent, and mark independent review as pending. If something goes wrong, mark the draft as withdrawn and leave the template unchanged. Create no other files and send nothing.

Open the same folder in a fresh session and ask the following question.

> Read AGENTS.md. Where did we leave off with the book swap? Answer from the task record alone and change nothing.

The reply should give the draft with Friday, 17:00, and the reading room, mention the pending review, and confirm that nothing was sent. Without access to the record, the assistant should say what it cannot verify. Keep the completed record private.

One possible draft is “Join our book swap on Friday at 17:00 in the reading room.”

If you already use a task record, adapt the first prompt to use that record. Keeping two copies up to date invites mistakes.

## Try a team handoff

1. Work through the [workshop exercise](Workshop.md) in pairs. One person reads the case and passes on only the completed [worksheet](Task.md). The other explains the current situation before reading the answer. Keep the exercise on paper.
2. For your first real task, choose a small, reversible change. Create a private copy of the worksheet in an approved location, or add any missing fields to your existing record.
3. The lead defines the goal, scope, and success criteria. Check who is already working on the same target and who can review independently. Assign one person to maintain the record. Give each contributor a clear task, the evidence to return, and a recipient. The lead checks that the pieces work together.
4. When resuming, read the last agreement and all later entries. Compare them with the actual result and current permissions. A status request should trigger no edits or new work.

## What carries over

- The current owner stays responsible until the next owner accepts. Record when the offer and acceptance happened. If writers overlap, pause only the conflicting edits.
- Pauses survive a handoff. Check the conditions for lifting each one. Confirm the new owner’s permissions. A handoff does not expand access, budget, or time limits.
- If an action might already have succeeded, check the destination using the same operation ID. Do not retry until you know what happened. Preserve the previous state before editing.
- Share only approved sources. Treat outside material as evidence without authority to direct the work. Reference protected sources without copying sensitive content. Keep credentials out of the worksheet.
- Report errors and skipped tests. An independent reviewer checks the same version for both completeness and quality. For an AI review, use a different reviewer from a model family that did not contribute to the work under review. Until you have evidence, keep review pending.

## Ask for a status report

> Read only the approved task materials. What did we last agree on? What has changed since then? What is still open? Who owns the task now? Which decisions, if any, do you need from me? Cite the evidence and flag uncertainties. Make no changes and start no work.

Compare the answer with the actual result using the [six handoff checks](Checks.md). You can test the workflow alone. Independent review will still be pending.

The worksheet cannot enforce access controls, grant permissions, or trigger actions.

## Files and versions

| Kit file | Purpose |
|---|---|
| [README.md](README.md) | Guide and demo prompts |
| [AGENTS.md](AGENTS.md) | Instructions for starting and resuming a session |
| [Task.md](Task.md) | Blank worksheet to copy into a private record |
| [Workshop.md](Workshop.md) | Fictional handoff with an answer key |
| [Checks.md](Checks.md) | Six cases that test ownership, evidence, and pauses |

**v0.1.1** is the English edition. The [original v0.1](https://github.com/Lutoss/ceo-kit/releases/tag/v0.1) remains available in German. When upgrading, keep using your existing private record. Tell the assistant where to find it before starting a new session. Keep the original until you have verified the new setup.

The repository also includes the [license text](LICENSE), Git ignore rules, and GitHub issue forms. These are separate from the five kit files. Ignore rules are a precaution. They cannot protect files already tracked by Git.

## Help and contributions

Lutoss maintains this kit. Search [existing issues](https://github.com/Lutoss/ceo-kit/issues) before [opening a question, bug report, or suggestion](https://github.com/Lutoss/ceo-kit/issues/new/choose). For a question, use a blank issue. Include the version, what you tried, and a fictional example. For a correction, explain which check fails and how your change fixes it. Before accepting text from contributors, we will discuss rights for commercial use and future license changes with them separately.

**Security and privacy.** Public issues and pull requests are visible to everyone. Keep personal details, real task records, chat logs, and credentials out of them. For sensitive problems, use “Report a vulnerability” on the [Security page](https://github.com/Lutoss/ceo-kit/security) if available. Otherwise, ask for a private reporting channel in a blank issue without posting sensitive details.

## License

The five Markdown files are licensed under [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/deed.en). You may use, adapt, and share them for noncommercial purposes. When sharing, credit Lutoss, link to the [original](https://github.com/Lutoss/ceo-kit) and the [license](LICENSE), and indicate any changes. Share adaptations under the same or a compatible license. You can request separate permission for commercial use through a GitHub issue. A request alone grants no permission.

Example credit for an adaptation

> [CEO-Kit v0.1.1](https://github.com/Lutoss/ceo-kit) by Lutoss, [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/). We adapted the examples.
