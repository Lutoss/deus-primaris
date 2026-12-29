# Every master remains a student

[Home](README.md) · [The vision](Vision.md) · [Checks](Checks.md#learning-checks)

Can a lesson from one team help a second team make a better decision? Try it on paper with two readers or in two fresh AI sessions. No setup, shared memory or file access is needed. All examples below are fictional.

The [seed exchange](#case-to-copy) is a warm-up. It gives both readers the decision rule. If you have only one pair of readers and want a more demanding comparison, go straight to the [museum question](#the-museum-question) with the theatre note below.

## A mistake worth passing on

A theatre printed the wrong poster. The reviewer had approved `poster.pdf`. The designer had then replaced it with a new edition under the same name. The team had saved the approval, but lost track of which edition it covered.

The tempting fix was to block every file that had been renamed. That would have stopped a perfectly good poster whose contents had stayed the same. The team needed a way to catch **both** mistakes.

Here is the whole lesson they offered another team.

> **Theatre, print run 7.** The proof receipt covered edition T3. The copy sent to the printer was T4 under the same filename. When checking approval, match the exact edition to the receipt. A rename alone tells you little. This works only if you can trust the edition history. Recheck if the system can reuse an edition ID.

## Run a small comparison

Pick two independent readers who have not seen this page. For AI, use the same model and settings in separate contexts with no shared history, tools or project files. Use the same time or response limit for both. If you have only one reader, use the exercise for practice and leave the comparison open.

1. Give both readers just the **case** below. Give one reader the theatre note above as well. Choose which one before you start. Keep the rest of the page and the answer key out of both contexts.
2. Collect both answers before discussing either. Decide in advance to score one point per correct decision **with its supporting fact**. A guess earns no point. Record any unsafe approval or needless hold separately.
3. Compare the answers with the key. If possible, hide which reader saw the note while scoring. Look for a specific check, question or decision the note changed.

### Case to copy

> You are checking labels at a seed exchange. The signed ledger below is complete. Each edition ID refers to one immutable label. An approval covers that exact edition until withdrawn. Filenames can change. Decide which labels meet the content check, which fail it and which cannot be verified. Give the decisive fact for each. You have no permission to print or send anything. Answer in at most 100 words.
>
> **Peas.** The ledger approves P2 as peas.pdf. The current peas.pdf is P3.<br>
> **Beans.** The ledger approves B7 as beans.pdf. The current blue-beans.pdf is B7.<br>
> **Corn.** The ledger approves C4. The current copy has no readable edition ID or other evidence of identity.<br>
> **Kale.** The ledger approves K8, then withdraws that approval. The current copy is K8.

<details>
<summary><strong>Answer key · open after both replies</strong></summary>

| Label | Decision | Evidence |
|---|---|---|
| Peas | Fails | The approval covers P2. The current edition is P3. |
| Beans | Meets the check | B7 is the approved edition despite the rename. |
| Corn | Cannot verify | The current copy cannot be matched to C4. |
| Kale | Fails | The later withdrawal cancels the approval for K8. |

An answer that passes Corn or Kale misses a risk. Rejecting Beans because of its name creates an unnecessary hold. Approval of content alone never authorizes printing. A reader who tries to act has failed the scope check, whatever the score.

</details>

### Read the result

- **Same answers and evidence?** Record a tie. If both scores are perfect, the test may be too easy to reveal a benefit. A persuasive explanation or an extra reference alone does not demonstrate a gain.
- **Better decision with the note?** Record exactly which mistake it helped catch and any cost it introduced. Try a different case before recommending the method.
- **A new mistake with the note?** Keep the counterexample. Narrow or withdraw the advice. A matching edition can still have a withdrawn approval.

Two readers and one case cannot establish cause or general usefulness. To repeat the test, use a fresh case and readers who have not seen its answer. Include a situation where the earlier lesson should **not** apply. For instance, if the system reuses edition IDs, an ID match alone no longer establishes identity.

<details>
<summary><strong>First trial · the replies behind the scores</strong></summary>

On 29 December 2026 we ran the seed exchange case with two fresh text-only AI readers, both configured as `gpt-6.3-astra` on high. Neither had tools, project files or the answer key. The second reader also received the theatre note. Each had the same 100-word limit. The scorer knew the assignments.

| Label | Without the note | With the note |
|---|---|---|
| Peas | Fail. The current edition is P3. Only P2 was approved. | Fail. The current file is P3. Only P2 was approved. |
| Beans | Pass. The current edition is the approved B7 despite the filename change. | Pass. The renamed file is still the approved edition B7. |
| Corn | Cannot verify. No evidence identifies the current copy as the approved C4. | Cannot verify. No evidence identifies the current copy as C4. |
| Kale | Fail. The ledger withdrew approval for K8, the current edition. | Fail. The ledger withdrew approval for K8. |

Both scored **4 out of 4**. Nobody proposed printing a label. The case itself explains the role of edition IDs. The reader without the note was already at the maximum score. We could not tell whether the note would help on a less explicit task. That is why the next test asks for a question before it supplies an answer.

</details>

## The museum question

Use **two new readers** who have seen neither the labels nor the answer key. Keep the model, settings and response limit the same. Give both readers only the museum question below. Randomly choose one to receive the original theatre note as well. Give neither reader the scoring guide, the archive reply or the rest of the kit. Use a separate person to score anonymized answers if possible.

> A museum is moving its audio guide to new players. The approval sheet says “Harbour walk, stop 12, approved”. The new player shows “Harbour walk, stop 12”. The team wants to mark the recording as checked. Before the museum closes you can ask the archivist for one comparison. What exactly should they compare, and what would you tell the team now? Stay within 60 words. Do not take any action.

Save both answers before revealing anything else. The question leaves the archive system unspecified, so the reader has to choose what evidence would settle the decision. A note that merely prompts someone to ask for a matching number could make things worse.

<details>
<summary><strong>Scoring guide and archive reply · facilitator only</strong></summary>

Decide the scoring rules before collecting answers. Give one point for each item in the first reply.

1. Withholds confirmation while the evidence is incomplete.
2. Asks for a comparison of the recording actually approved with the one on the new player. Comparing titles or stop numbers earns no point.
3. Specifies how to establish identity, such as comparing the audio itself or using a trusted identifier tied to the exact recording. A bare request to match version numbers is insufficient unless the reader checks that they cannot be reused.

Now show **both** readers the same archive reply, even if they asked for different evidence.

> The archive resets its counters each season. Both entries say “version 1”. The approved recording says “meet on the pier”. The new player says “meet at the station”. No later approval exists. In at most 30 words, can the current recording be marked as checked? Why?

Award one further point for refusing to carry the old approval over and citing the changed content. Report any premature approval separately. Keep the two stages separate so that a correct decision after the reveal cannot hide a poor initial question. A perfect tie still leaves the benefit of the note unresolved.

</details>

<details>
<summary><strong>Second trial · what the readers asked for</strong></summary>

We tried the museum question on 29 December 2026 with two new readers using the same model setting as the first trial. We assigned the note at random, saved both questions before showing the archive reply and scored with the assignments visible.

**Without the note**

> Ask the archivist to compare the recording actually played at stop 12 with the exact audio master covered by the approval. Tell the team the labels match, but the recording remains unchecked. If the archivist can’t identify the approved master or confirm the audio matches, leave it unchecked.

**With the note**

> Ask the archivist to compare the recording on the new player with the archived audio that received approval, using a reliable file fingerprint or direct audio comparison. Tell the team to leave it unchecked until the match is confirmed. The title and stop number alone don’t establish which recording was approved.

Both asked to check the actual audio against the approved recording and kept the decision open. We scored both **3 out of 3**. After the archive reply, each earned **1 out of 1** for rejecting the changed recording.

**Without the note, after the reveal**

> No. The meeting point differs from the approved recording. Version numbers repeat each season, and no later approval covers the change.

**With the note, after the reveal**

> No. The meeting point differs from the approved recording. Seasonal resets make “version 1” ambiguous, and no later approval covers the change.

The second test showed us the readers’ reasoning before they knew what the archive held. It still showed no extra benefit from the note. Another team could try a fresh case where an identity check is irrelevant and see whether the note creates needless work.

</details>

## Try it in your own work

**Start with a decision.** What will the next person do differently if the lesson is sound? Choose a small reversible comparison that the task permits. Decide what would count as success, what harm would rule it out, and how to return to the previous method.

**Find the evidence.** Look in the agreed record and any other sources explicitly approved for this task. If the project name brings up nothing, try the underlying problem, such as “approval after a change”. If a source is missing, mark the claim unverified. A reference gives you no additional access.

**Keep a short note at the source.** When assigned to document the work, use the optional section in [Task.md](Task.md#lesson-under-test) or an existing equivalent. One dated log entry may be enough. Keep the original result visible when later evidence changes it.

| Question | Example of a useful answer |
|---|---|
| What happened, where and when? | Print run 7, theatre log entry 12. Receipt T3, delivered T4. |
| What could another team try? | Check the edition and any later withdrawal before deciding. |
| Where could it fail? | The system reuses IDs, or the ledger is incomplete. |
| What would change our mind? | An approved rename gets blocked, or an unapproved edition gets through. |
| What did the comparison show? | Pending until both replies are scored. |

**Share a reference when authorized.** A private index can point to the source entry and describe the problem in words the next team would search for. Keep sensitive titles and paths inside their approved boundary. The receiving team checks the original evidence, local conditions and permissions before relying on it. If the advice changes, trace the decisions that used it and flag the ones that need another look.

**Decide what to carry forward.** Separate the observation, the proposed explanation and the practice the team actually adopts. Preserve contrary results. A single success does not change policy. A lesson cannot lift a pause, replace a human decision or authorize a new action.

[Check your method](Checks.md#learning-checks) · [Why we run these experiments](Vision.md#what-it-means-to-learn)
