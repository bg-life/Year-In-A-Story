# Year-in-a-Story

A life-planning framework by **Brian Grasso (BG)**, shared with the BGLife community so that anyone can adopt it, and so that any AI agent can guide a person through it.

This repository explains Brian's **"Year in a Story"** method (for example, "2027 in a Story") and provides blank templates for every step. It is written to be platform-agnostic: you can follow it by hand, or hand this repository to Grok, Muse, Claude, ChatGPT, Cursor, or any other AI agent and ask it to coach you through the process.

Companion repository: [bg-life/Journaling](https://github.com/bg-life/Journaling), the daily Morning Journal practice.

## The vision in brief

Brian's method is built on what he calls the **adapted Dilts model**. The original Dilts model of behavioral change runs vision, identity, values, environment, behavior. Brian removed environment, because in his experience with clients it was hard to change and had less impact than the model suggested. That leaves four layers, each posed as a question to yourself, and each building on the one before:

| Layer | Question |
|---|---|
| Vision | **What do you want to achieve, and by when?** |
| Identity | **Who do I need to become in order to achieve those things?** |
| Values | **What three or four core values would that new identity hold?** |
| Behavior | **How would that person behave every single day?** |

The four pages of bullet notes together are the **"rough draft"**. Brian's point is that goal problems are "almost always upstream": people try to fix downstream outcomes while still running "the playbook of who we are now".

The rough draft is then turned into **a story**, which Brian calls "the work":

- Written in **first person**, **to yourself**, **as if it is one year from today** (for example, December 31 of the year you are planning).
- Like a journal entry, or "writing the chapter of the year in advance".
- If you are short on time or do not enjoy writing, an AI assistant can draft a **500-word story** from your four pages. Brian's reason: "although there is power in writing the story ourselves, there's power in reading the story."
- The aim is to be **pulled by the emotion of a story** rather than pushed by motivation every day.

**Keeping it alive:**

- Take bullet notes around Christmas and write the story the following week.
- Read the story on the **first day of every quarter** and on the **last day of the year**.
- Review your **core values quarterly**, objectively and without sentiment.
- If the year is off track, allow yourself to be frustrated, then **reorient** and stay with the story. Rewrite it only if circumstances change dramatically.

## Repository layout

```
.
├── README.md                  This overview
├── AGENTS.md                  Bootstrap guide for any AI agent coaching a person through the method
├── framework/
│   ├── 01-overview-2027-in-a-story.md
│   ├── 02-adapted-dilts-model.md
│   ├── 03-the-four-questions.md
│   ├── 04-rough-draft-to-story.md
│   ├── 05-keeping-the-story-alive.md
│   ├── 06-qa-from-the-call.md
│   └── 07-action-items-and-cadence.md
├── templates/
│   ├── 01-vision.md
│   ├── 02-identity.md
│   ├── 03-core-values.md
│   ├── 04-daily-behaviors.md
│   ├── 05-year-in-a-story.md
│   ├── 06-ai-story-prompt.md
│   ├── 07-quarterly-story-and-values-review.md
│   └── 08-year-end-review.md
└── .gitignore                 Keeps personal writing in years/ out of version control
```

When you start writing, your own notes and story go in a local `years/<YYYY>/` folder (for example `years/2027/`). That folder is listed in `.gitignore`, so your personal reflections stay on your own machine.

## Quick start for people

1. Read `framework/` in order to learn the method.
2. Fill in the bullet-note templates: `templates/01-vision.md` through `templates/04-daily-behaviors.md`, one page per layer.
3. Write your story with `templates/05-year-in-a-story.md`, or draft it with AI using `templates/06-ai-story-prompt.md`, then read it.
4. On the first day of each quarter, use `templates/07-quarterly-story-and-values-review.md`. On December 31, also use `templates/08-year-end-review.md`.

## Quick start for AI agents

Give your agent access to this repository (clone it, upload the files, or paste the link if your agent can browse) and say something like:

> Read the README.md and AGENTS.md in https://github.com/bg-life/Year-In-A-Story. Adopt Brian Grasso's Year-in-a-Story method and coach me through planning my year.

- **Grok, ChatGPT, Claude (chat):** attach or upload the repository files, or paste the contents of `AGENTS.md`, then send the prompt above.
- **Claude Code, Cursor, and other coding agents:** clone the repository and open it. The agent will pick up `AGENTS.md` automatically in most tools.
- **Muse and other agent platforms:** add this repository or `AGENTS.md` to the agent's knowledge or instructions, then ask it to begin.

The agent will read `AGENTS.md`, learn the method from `framework/`, and guide you through the `templates/` one question at a time.

## Credits

Methodology and community created by **Brian Grasso**. This repository distills his teaching of the Year-in-a-Story method for the BGLife community.

## License

No license has been chosen yet. Licensing will be decided by the maintainers and Brian Grasso.
