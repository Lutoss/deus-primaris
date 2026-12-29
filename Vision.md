# The vision behind Deus Primaris

[Home](README.md) · [The learning experiment](Learning.md) · [Try the toolkit](README.md#try-it-in-two-sessions)

**What would you want the next generation of your team to inherit?**

Imagine handing over a project you care about. You can give the next team every file you made. You can tell them how to run every tool. And on their first morning they can still spend three hours walking into a mistake you learned to avoid years ago.

What they needed was one sentence about the test you stopped trusting, a way to see why it failed, and the freedom to find a better one.

We want to build an organization that can pass that much on, even when its people, AI models and tools change. We also want the people who inherit it to be able to tell us where we were wrong.

## A place to come back to

You spend a week absorbed in a single problem. In the meantime a review finishes, an experiment fails, two projects discover they need the same tool, and someone asks for a decision only you can make.

When you come back, you should be able to ask **“What needs me?”**

A good answer might be three sentences. The team fixed the export and a second reviewer reproduced the result. The print job is waiting for a corrected proof that its owner can obtain. Only the choice of a venue needs your decision today, and here are the two options.

Behind each sentence there should be a short path to the work itself. You should be able to follow any one of those paths, change direction, or leave the others alone. Asking the question should leave everything exactly as you found it.

That is the human reason for this project. A person should be free to concentrate deeply without having to reconstruct the rest of their world afterwards.

## How we imagine the organization

We think of this as a small company whose members can include people and AI agents. The names of the roles matter less than the decisions each one can make.

- **A person sets the direction.** They decide what is worth doing, what is off limits and which choices they reserve for themselves. They can change their mind. The team should be able to explain what that changes downstream.
- **A project lead owns an outcome.** Within the agreed limits, the lead can choose tools, bring in a specialist, compare approaches and stop a team from going in circles. The lead checks that the pieces actually work together.
- **A reviewer brings a different perspective.** Someone who did not build the work examines the exact result. With AI reviewers we also separate model families. “It meets the request,” “it is good enough to use” and “we may release it” are three different judgments.
- **A librarian connects discoveries.** The original evidence stays with the project that produced it. A useful entry tells another team where to look, under what conditions the result held and which later decisions depend on it. If the evidence changes, those teams need to know.
- **A researcher follows unanswered questions.** When two teams keep encountering the same gap, someone can look for prior work, bring back alternatives and design a small comparison. The team that would use the result tests it in its own setting.

One person might cover several roles. A simple task might need only a writer and a reviewer. If a team can remove a layer of coordination and still do good work, that is a discovery worth sharing too.

## What it means to learn

Suppose a team discovers that its test can pass even when the assistant never opens the file. Recording the incident helps someone remember it. Changing the test helps the next team catch it. Trying the revised test on a different task tells us something about how far the lesson travels.

We want each project to be able to do that with its own methods, including the instructions it gives its agents. A project might change how it asks for evidence, compare two models on the same job, or revisit an approach that used to be too expensive. A team should be able to show the old method, what changed, the result and a reason to keep or undo the change.

The hard part is deciding when **yesterday’s lesson has expired**. A workaround for an old limitation can become tomorrow’s obstacle. Keep the reason, the original conditions and a way to challenge the advice. Preserve deliberate human decisions until the person with authority changes them.

This gives us two separate questions to test over time.

1. With the same model and comparable tasks, does a better working method improve the outcome?
2. When a new model arrives, which parts of the old method still help, and which now get in its way?

Changing both at once makes it hard to tell what helped. A faster answer can still miss a risk. A longer record can still hide the fact that matters. Sometimes a proposed improvement will earn its place by showing us what we can safely remove.

## The open gate

At first, a person teaches an assistant how to do a piece of work. Later, the assistant may notice a pattern the person missed. They can investigate it together. In time, the next team may see a possibility that neither of them could imagine.

That is the relationship we hope to grow into. The open gate marks the moment when the people and systems we helped build can take the work further than we could. We would be proud to be surpassed.

## Where the experiment stands

The public toolkit starts with a small unit of cooperation, a task that someone else can pick up and question. It provides a private record template, handoff checks, a way to ask about several selected projects, and a [manual experiment](Learning.md) for testing whether one lesson helps elsewhere.

The wider organization is our direction. The files do not run a company, manage an agent workforce, search your projects, change model weights or improve themselves in the background. Whether successive teams can get better at improving their own methods is an open question.

Our aim is to bring a practice into the toolkit when another team can use it without our private history, check the result, and tell us when it fails. If you try one, a fictional example that exposes a weakness is an especially useful [contribution](README.md#help-and-contributions).

## Roadmap

> **Build our Home.**

Imagine saying that to an assistant in an empty folder. It asks what you want to do together, which decisions you want to keep and what it may access. You give it one project. A week later, you can pick up the work with a different assistant, see which decisions are yours and find out why the team changed its approach.

**We want you to be able to build a Home as capable as the one we use ourselves.** Your people, projects, records and rules will be your own. As our Home changes, we want the useful things it learns to make that journey too.

### What you can try today

**v0.5** adds [two optional skills and six folder icons](README.md#skills-and-icons). You can check a claim against its evidence and assess a draft against both its brief and its intended use. The [six practice cases](Checks.md#skill-checks) work on paper.

**v0.4** introduced the vision and two [learning experiments](Learning.md). You can already [hand a task to a fresh session](README.md#try-it-in-two-sessions) and [ask what needs you across projects](README.md#what-needs-me-across-projects). Setup is manual. “Build our Home” is our ambition for v1.0.

### What comes next

These are plans. We may change the order as we learn what works. Each step should be useful on its own.

| Milestone | What we want you to be able to do |
|---|---|
| **v0.6 · Connected tools** | See which sessions are waiting for input without gathering their records by hand. Start with a local, read-only Model Context Protocol (MCP) server for the sources you choose. |
| **v0.7 · The experience library** | Find a lesson from another project, inspect its evidence and compare outcomes with and without it. Mark a lesson as outdated and find the decisions worth revisiting. |
| **v0.8 · The team** | Give people and AI agents clear responsibilities. Hand work between models, bring in an independent reviewer and keep track of who may decide what. |
| **v0.9 · Headquarters** | Open one graphical view of projects, people, agents, work in progress, decisions and lessons. Follow a status back to its source. |
| **v1.0 · Build our Home** | Set up a complete Home from this repository, try it with fictional work, then choose your own projects, tools and boundaries. |

### How we will know it travels

For each capability we rely on, we want to give another team the same task with fictional data and a clean start. Can they get the same result using only the public instructions and the tools we list? Can they also tell when to stop?

Take the [book swap](Workshop.md). A save appears to have failed. A second team takes over. The organiser has paused edits twice, once over the room and once over the time. The new team should find the draft without repeating the save, name the current owner and explain why clearing just one pause still leaves the work on hold. Asking for an update must leave the record untouched.

That example has a published answer. For the real comparison, we will give both teams a fresh case and keep the answer hidden until both have finished. If a team needs a private file from us, an unspoken convention or one of us in the room, we still have work to do.

For v1.0 we will name a dated version of the Home we use and list the capabilities we rely on there. A new team must be able to set up its own Home from this repository and reproduce those capabilities. We will publish the results and any gaps. When the reference Home changes, we will add the new comparisons to the roadmap.

[Return to The Covenant](README.md#the-covenant)
