---
id: 20261217
draft: false
title: Laws Of Software Development And AI
date: 2026-12-17T01:00:00+00:00
author: Sorskoot
layout: post
share: true
comments: true
guid: https://www.timmykokke.com/?p=20261217
permalink: /2026/12/LawsofsoftwaredevelopmentandAI/
categories:
  - AI
tags:
  - AI
  - Software Development
images:
  - /images/2026/12/LawsOfSoftwareDevelopmentAndAI.png
---

Hello Coders! 👾

Recently I've been thinking about the laws of software development. I don't mean laws like speed limits. I mean the kind that behave a lot like the laws of physics. Nobody wrote them down as rules to follow, but we keep running into them. You can try to break them, but they will probably break your project first.

With AI changing how we build software so fast, I started to wonder if these laws still hold up. My answer is yes. Some of them even matter more now than before. AI changes how fast I can produce code, but it doesn't change how people, projects and systems behave.

In this post I go through six of them:

- The 80/20 rule
- Parkinson's law
- Theory of Constraints
- Jevons paradox
- Conway's law
- Kernighan's law

## The 80/20 rule

The 80/20 rule, or the Pareto principle, says that roughly 80% of the results come from 20% of the effort. In software there's a second version of it. The first 80% of a feature takes 20% of the time, and the last 20% takes the other 80%. Tom Cargill's [ninety-ninety rule](https://en.wikipedia.org/wiki/Ninety%E2%80%93ninety_rule) says the same thing, with a bit more pain.

AI is amazing at that first 80%. I can describe a feature and have something that runs in minutes. The happy path works, the UI shows up, the demo looks great.

Then the last 20% starts. A lot of that time now goes into understanding what the AI built. Why does it work this way? What does this part do? Is this extra check needed or not? AI is also very fast at introducing edge cases. A small feature can come back with a dozen code paths I never asked for, and each of them needs to be checked.

The split itself stays the same, at every scale. I see it in a single task, in a sprint and in a whole project. If a feature that took a week now takes a day, most of that day still goes into the last 20%. Some work is simply harder than other work, and AI doesn't flatten that.

I built my recent game [Frostworks](https://sorskoot.itch.io/frostworks) entirely with AI, and it's a good example. The first playable version was done in a few evenings. Then came the tweaking, the polishing, more tweaking, testing, and even more tweaking. That took a lot of time compared to those few evenings. So even with AI building everything, I spent the same relative time on each part.

## Parkinson's law

[Parkinson's law](https://en.wikipedia.org/wiki/Parkinson%27s_law) says that work expands to fill the time available for its completion. Give a team two weeks for a task and it takes two weeks. Give them four and it takes four.

I think this one is more important now than before. When AI makes a task faster, the saved time doesn't just sit there. It gets filled. One more feature, one more refactor, one more "while we're at it". The scope grows to match the time I have, and I end up just as busy as before, with a bigger project.

It also works on a smaller scale. A big context window fills up with files and [tool definitions]({{< ref "blog/2026/2026-12-03-How-MCP-works-under-the-covers.md" >}}) that aren't really needed. A large token budget gets spent. An agent with no clear stopping point keeps going.

The fix is the same as it always was: clear goals and clear boundaries. Decide what "done" looks like before you start. With AI, that matters even more, because adding things has never been this cheap.

## Theory of Constraints

The [Theory of Constraints](https://en.wikipedia.org/wiki/Theory_of_constraints) by Eliyahu Goldratt says that every system has a bottleneck. The output of the whole system is limited by that one constraint. Improving anything else doesn't help.

For a long time, writing code was seen as the bottleneck. AI made that step a lot faster. But the system didn't get that much faster, because the bottleneck moved. Now it's somewhere else:

- Reviewing the code that comes back
- Testing and verifying the behavior
- Understanding and defining the requirements
- Deploying and getting feedback from real users

When an agent produces five pull requests in an afternoon, someone still needs to review them. If that someone is me, I'm the constraint. Speeding up the agent even more doesn't help at all. It only makes the pile of work waiting for me bigger.

This is why I wrote about [the engineering around the code]({{< ref "blog/2026/2026-10-16-Vibecoding-vs-agentic-coding.md" >}}) before. The code is one step in the flow. To go faster as a whole, I need to look at the slowest step, and that's rarely the typing anymore.

## Jevons paradox

The [Jevons paradox](https://en.wikipedia.org/wiki/Jevons_paradox) goes back to 1865. William Stanley Jevons noticed that more efficient steam engines didn't reduce coal use. They increased it. When something becomes cheaper to use, people use a lot more of it.

That's exactly what is happening with code. Writing software became cheaper, so we write a lot more of it. More tools, more scripts, more small apps for things nobody would have built before. I do this myself. I have small tools now that I would never have spent an evening on.

But every piece of code has a cost after it's written. It needs to be maintained, updated, secured and understood. AI lowered the cost of creating code. It didn't lower the cost of owning it nearly as much. So the total amount of maintenance work grows.

The same goes for compute. Models get more efficient per token, and at the same time total usage keeps growing. Efficiency doesn't automatically mean less.

## Conway's law

Melvin [Conway's law](https://en.wikipedia.org/wiki/Conway%27s_law) says that organizations design systems that mirror their own communication structure. If four teams build a compiler, you get a four-pass compiler, as Eric Raymond describes this in The New Hacker’s Dictionary from 1996.

AI doesn't change how people in an organization talk to each other. If two teams don't communicate well, the systems they build won't fit together well, no matter how much of the code an AI writes.

What I find interesting is that Conway's law also applies to how I set up agents. When I divide work between agents, the result can reflect that division. An agent that owns a small part of the code, with its own context and instructions, may treat that part like an island.

I haven't seen agents create an isolated architecture just because I split the work. Modern agents can follow the patterns in a codebase and turn a set of separate tasks into a coherent mess. But that doesn't remove the effect. The boundaries I create for the agents can still become boundaries in the design. Splitting the work is therefore a design decision, even when I'm the only human on the project.

Agents don't talk to each other the way people in a team do. In a team of people, a lot of decisions live in people's heads and get passed on in conversations. Agents don't have that. Each one only knows what's in its context. If it isn't written down, it doesn't exist for them.

So the way to improve the communication structure is to give them a shared memory. I keep track of decisions, open questions and more, together with the codebase. Why I chose this library, where this responsibility lives, what I tried and dropped, what I still need to figure out. Decision logs like [Architecture Decision Records](https://adr.github.io/) are a good start. When every agent reads those before it starts, it "knows" what was decided, and the islands start to fit together again.

## Kernighan's law

In [The Elements of Programming Style](https://en.wikipedia.org/wiki/The_Elements_of_Programming_Style), Brian Kernighan wrote that debugging is twice as hard as writing the code in the first place. So if you write code as cleverly as you can, you are, by definition, not smart enough to debug it.

With AI there's a new twist. Now there's code I didn't write at all. If debugging is twice as hard as writing, and I did none of the writing, I start with no understanding of that code.

To be fair, AI is also good at debugging. When a bug is clear and easy to reproduce, it can often find and fix it faster than I can. It struggles more with bugs that need an understanding of the whole system.

The challenge is that everything can look good and seem to work, until it doesn't. At some point there's a problem the AI can't solve anymore. Then someone needs to understand the system well enough to find the issue. If nobody does, you're stuck.

For example, I've read about [EnrichLead](https://vibegraveyard.ai/story/enrichlead-vibe-coded-saas-shutdown/), a SaaS built with "zero hand-written code". Within days of the launch, people found basic security holes in it. When the founder tried to fix them with AI, it kept breaking other parts of the code. Within a week he shut it down.

I recently ran into something like this myself. A CI build gave me a minor security flag on something that looked unrelated. It was so minor that the proposed solution was to ignore it. I didn't trust that. After enough years of debugging you get a spidey sense for this. Something smelled off. So I took a closer look.

It turned out the AI had ignored a lot of the rules I had set. It took a task very literally, and the library it was supposed to use didn't support that literal reading. So it implemented the features itself. The task description never even meant to ask for that. Everything looked fine and worked, and I only found it because of that one small flag.

Readability still matters, for the AI too. Clear names and small functions help an agent as much as they help me. What matters more than ever is a good architecture and sticking to its principles. Clear boundaries, clear responsibilities, a structure that makes problems easier to isolate.

Writing some suggestions in a `CLAUDE.md` file isn't enough for that. An agent can ignore a suggestion. The rules need to be enforced in the harness and in CI checks: linters, architecture tests, dependency rules, hooks that block changes that break the structure. That way the architecture holds, even when nobody is looking at every line.

## The laws still hold

None of these laws are about the tools. They're about people, systems and how work flows through them. That's why AI doesn't make them go away. It makes some steps faster, and then the laws show up somewhere else: in the last 20%, in the time that gets filled, in the review queue, in the maintenance, in the structure, and in the debugging.

I don't think that's bad news. Knowing these laws helps me decide where to spend my attention. And with AI doing more of the typing, deciding where to spend attention is a big part of my job now.

Happy Coding! 🚀

{{< img-link "/images/2026/12/LawsOfSoftwareDevelopmentAndAI.png" "Laws of software development and AI" >}}