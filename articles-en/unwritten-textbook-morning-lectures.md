---
title: "I Built a Morning Lesson App as a Claude Artifact. Claude Code Prepares the Lessons Every Night"
emoji: "📚"
type: "tech"
topics: ["claudecode", "aiagents", "spacedrepetition", "learning"]
published: true
description: "A Claude Artifact shows my morning lesson. Behind it, Markdown rules, small Python scripts and three scheduled Claude Code runs prepare each lesson at night and bring concepts back on FSRS due dates. Here are the five rules I set to keep it running, and how I added the screen without changing them."
tags: claudecode, aiagents, spacedrepetition, learning
---

This post is part of the [Claude Code Advent Calendar 2026](https://qiita.com/advent-calendar/2026/claudecode) on Qiita, a Japanese developer community.

Textbooks are written one field at a time. But what you really want to know does not fit inside one field.

For me, it was wanting to read papers on consciousness and active inference. Reading them takes probability, reading formulas, and conceptual engineering. No textbook anywhere lays those out in that order.

Talk with an LLM and you are at the door of any field right away. But when I hand it a paper, argue it through, and stop once I feel satisfied, a week later I cannot use the concept myself. To make it stick, you need to recall it, use it again after a gap, and shore up the places where you missed.

## What I built

I built a system that hands that follow-through to an agent, and published it as [Unwritten Textbook](https://github.com/shimo4228/unwritten-textbook). For curiosity that crosses fields, a course written for you alone arrives every morning. It is MIT-licensed.

![The Unwritten Textbook cover. The line "For curiosity that crosses fields, a course written for you alone arrives every morning." beside a drawing of an open book: the left page is written, the right page is still blank, and the page between them is turning](https://raw.githubusercontent.com/shimo4228/unwritten-textbook/main/assets/cover.png)

During the night, Claude Code tidies the day's records, researches sources, and writes the lesson plan for the next lesson. In the morning, a lesson is written from that plan and delivered. I read one section and answer one question, and after the answer check it stops. Each concept I was asked about gets a due date and comes back after a gap, in a different scene. I have studied with it every morning since October 2026, and I have taken more than 80 lessons.

![Diagram of the cycle. Night: the lesson is prepared. Morning: the lesson arrives. After that: answers are kept. Days later: concepts come back. The four form a loop, a dotted line marks the record feeding the next night, and at the centre are "the themes and weak spots you bring"](https://raw.githubusercontent.com/shimo4228/unwritten-textbook/main/assets/overview.png)

The diagram shows four stages, labelled "Night", "Morning", "After that" and "Days later", forming one loop. The record of your answers becomes material for the next night.

The published core is only Markdown rules (CLAUDE.md and skills) and small Python scripts. Three scheduled runs put them to work every day: the morning lesson, the night records-and-review run, and the night lesson-prep run. I take the lessons and reviews on a screen I built as a Claude Artifact. I added that screen on December 20; for a little over two months before that, I took them as chat messages. In this post I describe five rules I put in place so that Claude Code keeps doing this job every day. After that, I write about the lesson screen, which I added without changing the rules.

There is a [demo page](https://shimo4228.github.io/unwritten-textbook/demo/) where you can take a short, three-question lesson in your browser (about five minutes, nothing to install). Taking it first makes it easier to see what the rules below are about.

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

Below is a lesson in conceptual engineering, a field of philosophy. It is a screen from the demo page above, which condenses a lesson I took into three questions. The question asks you to restate a disagreement without the word that started it, and see whether the two people still differ.

<img src="https://raw.githubusercontent.com/shimo4228/unwritten-textbook/main/assets/lesson-2.png" width="320" alt="The screen for Question 2. Two people are arguing over whether a loaf from the bakery is freshly baked. When they say it again without 'freshly baked', is there still a sentence they disagree on? 'There is not' was chosen, and it is a miss. The answer check explains that they differ on when the loaf was made, and the lesson has stopped at a Next button">

It stops here. In a real lesson, you can ask "Why do they still disagree?", or say "next" and go on to the next question.

## 2. When an answer misses, suspect the question's form first

When an answer misses, the rule is to look for the cause on the question's side first. CLAUDE.md lists items to check against:

- It asked two things at once
- It made the learner carry a number over from the previous question
- It did not state the counting convention
- It packed in too many conditions or caveats
- The wording did not get across
- It made the learner recall a name from a scene
- The example did not fit

If any of these applies, the question is fixed and asked again. When fixing it, look for something to cut before adding anything. Only when none of these explains the miss does the agent look at the learner's understanding.

The question's side comes first because doing it in the reverse order failed. At first, misses like answering only one of two questions or carrying over a number from the previous scene were recorded as my weak spots. Once the questions were rewritten to be self-contained, those misses stopped. If you record a miss caused by the question as the learner's weak spot, the remedy becomes more practice, and the question never gets fixed.

The items above came from questions I actually missed in lessons and from objections I raised on the spot. The rules about question form became the most detailed part of the system.

## 3. Get a first read from eyes the writer doesn't have

The night runs have their lesson plans and review questions checked in separate contexts (subagents). The writer knows the answer, the aim of the lesson, and the names coined during the lessons. It cannot read the way someone without that knowledge reads. So only the roles that read under conditions different from the writer's are handed to separate contexts. There are five roles in all.

| Role | Reading condition | What it catches |
|---|---|---|
| Solver | Solves without seeing the answer | Ambiguous references, missing numbers, sentences that are never used |
| Cold reader | Reads without knowing the lessons' vocabulary | Names the lessons coined |
| First-taker | Takes the lesson plan from the top with the answer checks removed | Questions whose answer can be copied from the text or the choices, questions that leave the form of the answer unclear |
| Verifier | Checks the lesson plan item by item against the original notes and sources | Places that do not match the source. It makes no judgments |
| Read-through reader | Reads the text once without knowing the lesson's aim | Places where the names for who did what get swapped, numbers with nothing to compare against |

The lesson plan is read by the four roles other than the solver. The review questions are read by the solver and the cold reader.

It did not help to add a role that reads the same material the writer reads. I once added a role that reviewed the questions with the answers attached, but because the same model was reading the same rules, it missed the same things the writer missed. After measuring it, I removed that role.

I treat each role as a part with one job. I fix its input and output formats, give it worked examples with known answers, and test it on those examples before it goes into the real runs (`evals/`). The roles connect only through file formats, so editing one role's prompt does not touch the other roles or the overall procedure.

## 4. Store no review state; recompute due dates every night from the rating log

Review intervals come from FSRS ([py-fsrs](https://github.com/open-spaced-repetition/py-fsrs)). Due dates belong to concepts; there are no cards.

All it keeps is an append-only file with one rating per line. From here on I call it the rating log.

```json
{"d": "2026-11-15", "c": "<concept>", "r": "good", "src": "<which question of which lesson>"}
```

The rating `r` is one of `good`, `hard`, or `again`. A correct answer given without being shown a procedure or formula is `good`. A correct answer that needed a re-ask or some hesitation is `hard`. A miss caused by the learner's understanding, or a correct answer after being shown the procedure, is `again`. A miss that rule 2 traced to the question's form is not counted as a rating. If a concept has several ratings on the same day, the worst one is taken. That way, a day I missed stays a miss even if I got the question right when it was asked again.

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

The due date is set around when the estimated chance of recall falls to 90%. Repetitions happen across days, so it uses no minute-level learning steps. Interval fuzzing is off as well, so the same rating log always gives the same due dates. Even after changing the settings, everything can be recomputed from the top.

A concept that comes due does not come back with the same question as last time. A script decides whether to write a new one or to use a different question written earlier and kept in reserve. Calculation questions get new numbers every time.

Due reviews are not the only way a concept comes back in a different scene. In my course, a lesson sometimes opens with a question that uses a concept from another theme. The concept behind the bread question on the demo page, shown in section 1 (telling whether a disagreement is about facts or about words), came up the next morning in a lesson on another theme, as a question about mushrooms. Two people argue over whether someone who can tell which mushrooms are edible, but does not know their names, can be called "a mushroom expert".

## 5. Three scheduled runs, with the night split in two

| Run | When | What it does |
|---|---|---|
| Morning lesson | A little before study time | Writes the next lesson, puts it on main, and delivers it one exchange at a time |
| Night: records and review | 22:00 or later | Turns that day's dialogue into lesson notes, builds the concept ledger, the review due dates, and review questions for concepts that have come due, and has the checking roles review the questions |
| Night: lesson prep | One hour after that | Makes the lesson plan for the next lesson and has the checking roles review it |

Each run just opens the repository and passes one prompt. The procedure lives in the repository's CLAUDE.md and skills.

The night is split in two because the material for making the lesson plan and the material for making the review questions do not fit in one context. The two are separate sessions, and neither can see the other's context. The only thing that passes between them is files pushed to main. Without that day's lesson notes and concept ledger, the aim of the next lesson cannot be decided, so the lesson-prep run starts after the records-and-review run. On a night when the records-and-review run has not finished, the lesson-prep run ends without making a lesson plan. Each night run takes a long time, so it pushes after each stage; if it gets cut off partway, the work up to that point survives.

I set rules for the time of day as well. A scheduled night run counts as a real run only if it starts between 22:00 and 4:00 the next morning in the learner's time zone. Some nights the start is delayed, so the window is wide. If it starts at any other time, it becomes a dry run and does not write to main. When I ask for it myself, with "tidy up the records" or "prep it", it works as a real run even in the daytime. The clock in the environment where it runs is often in UTC, so dates are always read in the learner's time zone.

I added the repository to a claude.ai project and put the three scheduled runs inside it. Until December 19, the morning lesson arrived as messages in a project thread, and I read and answered it in the Claude app on my phone.

## I added the lesson screen without changing the rules

Until December 19, lessons arrived as messages in the project's thread. For just running the system, that was enough. But in a thread, I answered multiple-choice questions by typing a number, and figures could only appear at the end of a message.

On December 20, I built a lesson screen as a Claude Artifact. An Artifact is a page that Claude can make and host for you. It can read files placed in a claude.ai project, save answers, and call Claude from inside the page. On the screen, choices become buttons, and figures appear at set places in the middle of the text. I now take both lessons and reviews on that screen. I still don't run a server of my own.

Since November 24, Artifacts can be installed as standalone apps from the Claude desktop app on Mac and Windows (in beta). Choose "Install as app" from the Artifact's menu, and it becomes an app with its own icon and window. To open it, you need to be online and signed in to Claude. On phones and in browsers, it opens as a page, as before ([Install an artifact as an app](https://support.claude.com/en/articles/18516354-install-an-artifact-as-an-app), checked on December 23, 2026).

The screen has a home page. It links to the lesson, review, and weak spots pages, each with the number of questions left. Below them are progress and a place to plan what to study next (you say what you want to learn and settle a draft table of contents). The weak spots page is where a concept I keep missing is broken into small steps and rebuilt. When I write in my own words where I am stuck, the Claude inside the screen makes questions on the spot.

I did not change the five rules when I added it. For the morning lesson and reviews, the screen's job is to deliver them, take in answers and questions, and reply. Writing lesson plans, checking them, and computing due dates are still done by the night runs. Only the weak-spot questions are made inside the screen. Even then, separately from the night checks, they go through four roles (write, review, solve, and fix) before they are shown.

- **The page is not rebuilt every morning.** The page is a single HTML file, and the lesson content is passed to it as JSON. A scheduled run puts the JSON in the project's files, and the page reads it
- **The LLM does not write the lesson JSON directly.** Early on, a numbered sequence in the middle of a question got mixed into the choices. Now a Python script converts the lesson from its Markdown. If the count of answer checks is off, or a correct-choice number is wrong, it stops without writing anything
- **The night run reads the answers.** Answers, and questions I write on the screen, stay in the Artifact's database. The night records-and-review run reads them and moves them into the lesson notes and the rating log
- **The rules are not copied into the screen.** The instructions for making weak-spot questions inside the screen are the relevant sections of CLAUDE.md, the skills, and the learner's settings, cut out by a script and passed in. That way, I only have to edit the original documents

Where lessons are delivered, and where the record of answers is read from, are written in each learner's settings, separate from the core rules. Those settings were all I edited when I added the screen. Lessons still stay on main as Markdown, so on a day when the screen is unavailable, I can take the same lesson in a thread.

I built this screen around my own setup, and it is not yet in the published core. Instead, I have put up a [shared version of the screen](https://claude.ai/artifact/PtR7BEX76JJRi3fBfdXAFV) that other people can use. The next section says how.

## Try it once

There are three ways to take a single lesson on a theme of your own. With each of them, you write what you want to learn and get one short lesson. If you have a Claude account, the first is the easiest; if you use another AI assistant, the second; if you use Claude Code, the third.

**On the shared version of the screen.** Write what you want to learn on the [shared version](https://claude.ai/artifact/PtR7BEX76JJRi3fBfdXAFV). The lesson, review, weak spots, and progress pages contain samples. It opens in English, and you can switch it to Japanese. Making a lesson requires signing in to Claude and uses your own usage allowance. If it says it cannot make one, duplicate the page as the screen explains.

**In the AI assistant you already use.** Paste this line into an assistant that can open web pages.

```text
Read https://raw.githubusercontent.com/shimo4228/unwritten-textbook/main/plugin/skills/try/SKILL.md and give me the trial lesson it describes.
```

**As a Claude Code plugin.** This syntax works in Claude Code v2.1.275 and later.

```text
/plugin install unwritten-textbook --marketplace shimo4228/unwritten-textbook
/unwritten-textbook:try
```

None of these leaves a record in a course of your own, so the concepts you were asked about do not come back on a later day.

## Start your own course

Create your own private repository from the template.

```bash
gh repo create my-course --template shimo4228/unwritten-textbook --private --clone
```

Open that repository in Claude Code and say "start". It asks you three things: what you want to learn, where you stand now, and where you will study. The agent researches the theme, shows you a proposed curriculum, and goes straight into the first lesson. The remaining settings and the three scheduled runs are decided after you have taken that lesson.

It also works without scheduled runs. Say "next lesson" when you want one, and when you finish, say "tidy up the records", then "prep it".

How to set up the scheduled runs differs by agent, so I wrote it in [SCHEDULE.md](https://github.com/shimo4228/unwritten-textbook/blob/main/SCHEDULE.md). The steps for taking lessons on a phone are [there too](https://github.com/shimo4228/unwritten-textbook/blob/main/SCHEDULE.md#claude-code-a-claudeai-project). Scheduling features change often, so check the official documentation before you set them up.

## What I cannot claim yet

- I have not measured the effect of the system itself. I am the only person who has used it, and there is nothing to compare it against. All I can say is that it lets you keep up evidence-based ways of learning (retrieval practice and spaced repetition) without the work of making cards (the references are listed in [GUIDE.md](https://github.com/shimo4228/unwritten-textbook/blob/main/GUIDE.md))
- In exchange for not writing cards yourself, the quality of the questions depends on how the agent writes them. Rules 2 and 3 grew detailed to support exactly that
- The night runs read and write a lot every night, and use your agent's usage allowance. I have two night runs covering several themes; each usually takes about 20 minutes, and about an hour and a half on a day with a lot of review
- The agent writes directly to the repository's `main` branch. Because it runs unattended, there is no step where a person checks changes before they land. If a night run writes a bad lesson plan, it arrives the next morning as is. To undo it, you revert with git
- I have only been using the lesson screen for a few days. It relies on features of Claude Artifacts, so it cannot be used as is with other agents
- What has been tested most is Claude Code (in a claude.ai project) with lessons in Japanese. In English, I have checked it through setup, the first lesson, and the first night run. I have not tried other agents

## Closing

When your curiosity crosses fields, there is no textbook laid out in order. This system decides the aim of the next lesson every night, from the lesson notes and concept ledger up to the day before. Whether that has made anything stick, I have not been able to measure yet.

The full rules are in CLAUDE.md, and the thinking behind them is in APPROACH.md. If anything is hard to follow, or does not fit the way you learn, please tell me in an Issue.

## Related links

- [Unwritten Textbook (GitHub)](https://github.com/shimo4228/unwritten-textbook) — the system this post describes
- [The shared version of the screen (Claude Artifact)](https://claude.ai/artifact/PtR7BEX76JJRi3fBfdXAFV) — contains a sample lesson, review, weak spots, and progress
- [The lessons I took, with notes (GitHub)](https://github.com/shimo4228/commute-learning-notes) — the text and notes of the 80-odd lessons, made public (in Japanese)
- [The Markdown source of this article (GitHub)](https://github.com/shimo4228/writing/blob/main/articles/unwritten-textbook-morning-lectures.md) — the Japanese original; all articles' Markdown and the index (docs/PUBLICATIONS.md) live in the same repository
- [The author's GitHub](https://github.com/shimo4228) — research repositories with DOIs

---

**How this was written:** This is a rewrite of the post I published on December 20, updated to Unwritten Textbook v0.3.4 for my day on the Advent Calendar. Claude (Claude Code) wrote the prose, and Claude also translated it into English from my Japanese original. It worked from the public unwritten-textbook repository (the README, GUIDE, CLAUDE.md, APPROACH.md, SCHEDULE.md, evals/README.md, the skill documents, and the script code), the records of the lessons I took, and the design document for the lesson screen. I built the system and its rules, and I decided to make it a post for the Advent Calendar. Claude proposed which rules to cover. Another agent checked the quotes, the code, and the section on the screen against the repository's original text and the design document. I read the full Japanese text before publishing, and I am responsible for its content.
