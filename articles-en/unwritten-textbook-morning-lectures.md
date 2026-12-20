---
title: "Claude Code Has Delivered Me 80-Odd Morning Lessons, and I Never Built an App"
emoji: "📚"
type: "tech"
topics: ["claudecode", "aiagents", "spacedrepetition", "learning"]
published: true
description: "No app, no server: Markdown rules, a small Python script and three scheduled Claude Code runs prepare a lesson each night, deliver it each morning one question at a time, and bring each concept back on an FSRS due date. These are the five rules that keep it running."
tags: claudecode, aiagents, spacedrepetition, learning
---

This post is part of the [Claude Code Advent Calendar 2026](https://qiita.com/advent-calendar/2026/claudecode) on Qiita, a Japanese developer community.

Talk with an LLM and you can understand any field on the spot. Ask me a week later whether I can use the concept myself, though, and I can't. Understanding something and having it stick turned out to be two different things. To build on what you learn, you need to recall it, use it again after a gap, and shore up the places where you missed.

## What I built

I built a system that hands that follow-through to an agent, and published it as [unwritten-textbook](https://github.com/shimo4228/unwritten-textbook). It is for learning fields that have no textbook, and it is MIT-licensed.

![The unwritten-textbook cover. On the left: "A course written for you alone, every morning, where no textbook exists." On the right, an example screen with a question about whether a bag is heavy, a "Miss." answer check, a Next button with "It stops here", and "Back in 4 days, in a different scene"](https://raw.githubusercontent.com/shimo4228/unwritten-textbook/main/assets/cover.png)

During the night, Claude Code tidies the day's records, researches sources, and writes the lesson plan for the next lesson. In the morning, a lesson is written from that plan and delivered. I read one section and answer one question, and after the answer check it stops. Each concept I was asked about gets a due date and comes back a few days later in a different scene. I have studied with it every morning since October 2026, and I have taken more than 80 lessons.

![Diagram of the cycle. Night: the lesson is prepared. Morning: the lesson arrives. After that: answers are kept. Days later: concepts come back. The four form a loop, a dotted line marks the record feeding the next night, and at the centre are "the themes and weak spots you bring"](https://raw.githubusercontent.com/shimo4228/unwritten-textbook/main/assets/overview.png)

The diagram shows four stages, labelled "Night", "Morning", "After that" and "Days later", forming one loop. The record of your answers becomes material for the next night.

There is no app and no server. It consists of Markdown rules (CLAUDE.md and skills), a small Python script, and three scheduled runs: the morning lesson, the night records-and-review run, and the night lesson-prep run. In this post I describe five rules I put in place so that Claude Code keeps doing this job every day.

## 1. Make one exchange the unit of delivery, and stop at the answer check

The first principle in CLAUDE.md is the unit of delivery.

```text
The unit of delivery is one exchange: we send one thing, and the learner returns one thing.
```

Questions come one at a time, and the answer is a number, a single word, a choice, or one short sentence. That way I can go through a lesson with nothing but my phone, somewhere with no paper or pen. The rules also say how to check when in doubt.

```text
When unsure, check: can the learner read this screen once, picture the scenario, and reply with one word using a thumb?
```

The answer check has a rule too.

```text
An answer check is a message of its own: after it, stop.
```

Once it stops, there is time to digest the answer, and time to push back with questions.

Here is a question that was actually delivered, and the exchange after my answer. It comes from lesson 15 of a course in conceptual engineering, a field of philosophy, and I took it in Japanese; this is a translation.

> **Next question**
>
> Two people are arguing over "Is this bag heavy?" Both know what is in it, and both know it weighs 3 kg. They restate their views without using "heavy" or the words close to it, "weighty" and "hefty".
>
> After restating, is there still a sentence on which the two disagree?
>
> 1. There is
> 2. There is not

> Me: 1

> **Answer check**
>
> Miss.
>
> Said without "heavy" and the words close to it, the claim becomes "this bag weighs 3 kg", and both agree with that. All they were split on was where to start using the word "heavy". This is the kind of case that Chalmers' method of elimination identifies as a verbal dispute.

It stops here. I can ask "Why can it be restated as 3 kg?", or say "next" and get the next question.

## 2. When an answer misses, suspect the question's form first

When an answer misses, the rule is to look for the cause on the question's side first. CLAUDE.md lists items to check against:

- It asked two things at once
- It made the learner carry a number over from the previous question
- It did not state the counting convention
- It packed in too many conditions or caveats
- The wording did not get across
- It made the learner recall a name from a scene
- The example did not fit

If any of these applies, the question is fixed and asked again. When fixing it, look for something to cut before adding anything. Only when none of these explains the miss does it look at the learner's understanding.

The question's side comes first because doing it in the reverse order failed. At first, misses like answering only one of two questions or carrying over a number from the previous scene were recorded as my weak spots. Once the questions were rewritten to be self-contained, those misses stopped. If you record a miss caused by the question as the learner's weak spot, the remedy heads toward more practice, and the question never gets fixed.

The items above came from questions I actually missed in lessons and from objections I raised on the spot. The rules about question form became the most detailed part of the system.

## 3. Have the plan read first by eyes the writer cannot have

In the night lesson-prep run, the lesson plan it writes is checked by separate contexts (subagents). The writer knows the answer, the aim of the lesson, and the names coined during the lessons. It cannot read the way someone without that knowledge reads. So only the roles that read under conditions different from the writer's are handed to separate contexts. There are five roles.

| Role | Reading condition | What it catches |
|---|---|---|
| Solver | Solves without seeing the answer | Places where what is being referred to is not pinned down, missing numbers, sentences that are never used |
| Unfamiliar reader | Reads with eyes not used to the lessons' vocabulary | Names the lessons coined |
| Trial taker | Takes the lesson plan from the top with the answer checks removed | Questions whose answer can be copied from the text or the choices, questions whose answer form is not determined |
| Cross-checker | Checks the lesson plan item by item against the original notes and sources | Places that do not match the source. It makes no judgments |
| Read-through reader | Reads the text once without knowing the lesson's aim | Places where the names for who did what get swapped, numbers with nothing to compare against |

Adding a role that reads under the same conditions as the writer did not help. I once added a role that reviewed the questions with the answers attached, but because the same model was reading the same rules, it missed the same things the writer missed. After measuring it, I removed that role.

I treat each role as a part with one job. I fix its input and output formats, give it worked examples with known answers, and test it on those examples before it goes into the real runs (`evals/`). The roles connect only through file formats, so editing one role's prompt does not touch the other roles or the overall procedure.

## 4. Store no review state; recompute due dates every night from the rating log

Review intervals come from FSRS ([py-fsrs](https://github.com/open-spaced-repetition/py-fsrs)). The unit that holds a due date is the concept, and no cards are made.

What it keeps is an append-only file with one rating per line. From here on I call it the rating log.

```json
{"d": "2026-11-15", "c": "<concept>", "r": "good", "src": "<which question of which lesson>"}
```

The rating `r` is one of good, hard, or again. A correct answer given without being shown a procedure or formula is good. A correct answer that needed a re-ask or some hesitation is hard. A miss caused by the learner's understanding, or a correct answer after being shown the procedure, is again. A miss that rule 2 traced to the question's form is not counted as a rating. If a concept has several ratings on the same day, the worst one is taken. That way, a day I missed stays a miss even if I got the question right when it was asked again.

The night records-and-review run rereads the rating log from the top every time and computes each concept's due date.

```python
DESIRED_RETENTION = 0.9

scheduler = Scheduler(
    desired_retention=DESIRED_RETENTION,
    learning_steps=(),
    relearning_steps=(),
    enable_fuzzing=False,
)
```

Repetitions happen across days, so it uses no minute-level learning steps. Interval fuzzing is off as well, so the same rating log always gives the same due dates. Even after changing the settings, everything can be recomputed from the top.

A concept that comes due does not come back as the same question it got last time. A script decides whether to write a new one or to use a different question written earlier and kept in reserve. Calculation questions get new numbers every time. This is what I meant at the start by "comes back in a different scene".

## 5. Three scheduled runs, with the night split in two

| Run | When | What it does |
|---|---|---|
| Morning lesson | A little before study time | Writes the next lesson, puts it on main, and delivers it one exchange at a time |
| Night: records and review | Before bed | Turns that day's dialogue into lesson notes, and builds the concept ledger, the review due dates, and review questions for concepts that have come due |
| Night: lesson prep | One hour after that | Makes the lesson plan for the next lesson and has the checking roles review it |

Each run just opens the repository and passes one prompt. The procedure lives in the repository's CLAUDE.md and skills.

The night is split in two because the material for making the lesson plan and the material for making the review questions do not fit in one context. The two are separate sessions, and neither can see the other's context. The only thing that passes between them is files pushed to main. Without that day's lesson notes and concept ledger, it cannot decide the aim of the next lesson, so the lesson-prep run starts after the records-and-review run. On a night when the records-and-review run has not finished, the lesson-prep run ends without making a lesson plan. Each night run takes a long time, so it pushes after each stage; if it gets cut off partway, the work up to that point survives.

I set rules for the time of day as well. A night run counts as a real run only if it starts between 22:00 and 4:00 the next morning in the learner's time zone. Some nights the start is delayed, so the window is wide. Run at any other time, it becomes a dry run and does not write to main. The run's clock is often in UTC, so dates are always read in the learner's time zone.

I added the repository to a claude.ai project and put the three scheduled runs inside it. The morning lesson arrives in the Claude app on my phone.

I am still changing how lessons are delivered. Starting December 20, 2026, the day I am writing this, I take the morning lesson on a screen I built as an Artifact. Choices become buttons, figures appear where the text says to put them, and after the answer check it stops until I press the "Next" button. I did not change the core rules. All I added were my own settings (how lessons are delivered) and the page for the screen. This screen is not yet in the published core. I plan to move review mode, which brings up concepts that have come due, onto the same screen.

## Try it once

In Claude Code, you can take a single lesson without setting anything up. This syntax works in Claude Code v2.1.275 and later.

```text
/plugin install unwritten-textbook --marketplace shimo4228/unwritten-textbook
/unwritten-textbook:try
```

It asks what you want to learn, researches sources, writes one short lesson, gives you one question at a time, and stops after each answer check. This trial keeps no record, so no questions come back later.

To keep going, create your own private repository from the template.

```bash
gh repo create my-course --template shimo4228/unwritten-textbook --private --clone
```

Open that repository in Claude Code and say "start" (「はじめる」). It asks you, one at a time, what you want to learn, where you are stuck, and what your study setting is. The agent proposes a curriculum, and the dialogue carries you through to setting up the three scheduled runs at the end. How to set them up differs by agent, so I wrote it in the repository's SCHEDULE.md. Notes on putting them in cloud scheduled runs (`/schedule`) are there too. Scheduling features change often, so check the official documentation before you set them up.

## What I cannot claim yet

- I have not measured the effect of the system itself. I am the only person who has used it, and there is nothing to compare it against. What I can say goes only as far as this: it lets you keep up evidence-based ways of learning (retrieval practice and spaced repetition) without the work of making cards (the references are listed in [GUIDE.md](https://github.com/shimo4228/unwritten-textbook/blob/main/GUIDE.md))
- In exchange for not writing cards yourself, the quality of the questions depends on how the agent writes them. Rules 2 and 3 grew detailed to support exactly that
- The night runs read and write a lot every night. They use up your agent's usage allowance
- The agent writes directly to the repository's main. Because it runs unattended, there is no step where a person checks changes before they land. If a night run writes a bad lesson plan, it arrives the next morning as is. To undo it, you revert with git
- What has been tested most is Claude Code (in a claude.ai project) with lessons in Japanese. I have not tried other agents or other languages

## Closing

The full rules are in CLAUDE.md, and the thinking behind them is in APPROACH.md. If anything is hard to follow, or does not fit the way you learn, please tell me in an Issue.

## Related links

- [unwritten-textbook (GitHub)](https://github.com/shimo4228/unwritten-textbook) — the system this post describes
- [The Markdown source of this article (GitHub)](https://github.com/shimo4228/writing/blob/main/articles/unwritten-textbook-morning-lectures.md) — the Japanese original; all articles' Markdown and the index (docs/PUBLICATIONS.md) live in the same repository
- [The author's GitHub](https://github.com/shimo4228) — research repositories with DOIs

---

**How this was written:** Claude (Claude Code) wrote the prose, and Claude also translated it into English from my Japanese original. It worked from the public unwritten-textbook repository: the README, GUIDE, CLAUDE.md, APPROACH.md, SCHEDULE.md, evals/README.md, the skill documents, and the script code. I built the system and its rules, and I decided to make it a post for the Advent Calendar. Claude proposed which rules to cover. The sentences written as my experience stay within what I wrote in those documents. Another agent checked the quotes and code against the repository's original text. I read the full text before publishing, and I am responsible for its content.
