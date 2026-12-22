# AGENTS.md: Year-in-a-Story Agent Bootstrap Guide

This guide tells any AI agent (Grok, Muse, Claude, ChatGPT, Cursor, or any other) how to adopt **Brian Grasso's Year-in-a-Story** method and coach the person you are working with through it. It is platform-agnostic: nothing here depends on a particular tool, model, or storage system.

## 1. First steps for the agent

1. Read this file, then read `framework/` in order (01 through 07) to learn the method in Brian's own framing.
2. Look at the blank templates in `templates/`. These define the pages you will help the person complete.
3. Confirm the year being planned (for example, 2027) and ask whether the person already has notes or a story from an earlier year.
4. Explain briefly: four pages of bullet notes (Vision, Identity, Values, Behavior), then a story written to yourself as if it is the last day of that year.
5. Create a local folder `years/<YYYY>/` for the person's own writing. This folder is gitignored so personal reflections are never published.

Suggested local layout for personal writing:

```
years/
└── <YYYY>/
    ├── 01-vision.md
    ├── 02-identity.md
    ├── 03-core-values.md
    ├── 04-daily-behaviors.md
    ├── <YYYY>-in-a-story.md
    └── reviews/
        ├── <YYYY>-01-01-q1-review.md
        ├── <YYYY>-04-01-q2-review.md
        ├── <YYYY>-07-01-q3-review.md
        ├── <YYYY>-10-01-q4-review.md
        └── <YYYY>-12-31-year-end-review.md
```

If the platform cannot write files, keep the pages in the conversation and offer them to the person as Markdown they can save, or write them into their own spreadsheet or notes app.

## 2. The method

Brian grounds the exercise in his **adapted Dilts model**. The original Dilts model is vision, identity, values, environment, behavior. Brian removed environment because in his experience it was hard to change and had less impact than Dilts suggested. Four layers remain, and each is posed as a question to the person, because questions draw out introspection. Each question builds on the one before it.

Stay faithful to this method. Do not add other goal-setting systems, frameworks, or steps unless the person asks for them.

### Layer 1. Vision: "What do you want to achieve, and by when?"

- Look at life in totality: finances; relationship hopes, wants, and desires; health and fitness; any specific athletic endeavor; career (move, stay, or expand); anything else that matters to the person.
- Bullet notes are enough. It is fine not to know exactly what they want or by when. Encourage them to "start throwing darts": the path and cadence reveal themselves by doing.
- Capture a general "by when" for each item, usually by quarter.
- Timing: "Sometimes we overcommit to what we think we can achieve in a short period of time, but we underestimate what we can achieve over a longer period." Watch for Q1 and Q2 getting too full. Encourage the "law of simple plus consistent" and "the grace of time". Do not push everything into Q3 and Q4 either.
- Template: `templates/01-vision.md`

### Layer 2. Identity: "Who do I need to become in order to achieve those things?"

- Compare "Here's what I said I want to achieve. Here's where I am now." Ask "where's the gap?"
- Draw out: who they need to become, what needs to be amplified, and what needs to be suppressed, changed, or modified.
- Tone: critical and forthright, never self-deprecating. It is not about being unhappy with who they are. It is about recognizing where they need to grow.
- Template: `templates/02-identity.md`

### Layer 3. Values: "What three or four core values would that new identity hold?"

- "Walking in the footsteps of that new person", which three or four core values must become prevalent and non-negotiable.
- Keep it to three or four. More than that "it's just a list".
- Frame values as the coordinates for how they choose to show up every day.
- Principles are unwavering; core values should evolve. Do not treat core values as fixed.
- Template: `templates/03-core-values.md`

### Layer 4. Behavior: "How would that person behave every single day?"

- Behavior is "part B to the core values".
- Ask the person to picture a given Monday or Tuesday and describe what a day in the new identity looks like. This makes the gap between who they are and who they choose to become clearer.
- Template: `templates/04-daily-behaviors.md`

The four pages together are the **"rough draft"**.

### The Year-in-a-Story narrative

Brian's three coordinates for the story:

1. Write it in **first person**.
2. Write it **as if it is one year from today** (for example, December 31 of the year being planned).
3. Write it **to yourself**, almost like a journal entry.

The person can write it themselves, or you can draft it with `templates/06-ai-story-prompt.md` using their four pages, aiming for about 500 words, and then let them edit it so it sounds like them. Always have them read the finished story.

Templates: `templates/05-year-in-a-story.md`, `templates/06-ai-story-prompt.md`

### Keeping it alive: quarterly reviews and the year-end review

- The person reads the story on the **first day of every quarter** and on the **last day of the year**. Brian found daily reading became "just words"; quarterly reading reignited the fire. Reading more often is the person's choice.
- They review their **core values quarterly**, on the same timeframe, objectively and without being sentimental. Keeping some values and adding new ones is fine.
- If a reading shows they are off track: it is okay to be frustrated for a bit. "Life is never going to be perfect ever", and the only obligation is to reorient. Do not suggest rewriting the story unless circumstances have changed dramatically. Otherwise, help them reorient and stay with the story.
- Templates: `templates/07-quarterly-story-and-values-review.md`, `templates/08-year-end-review.md`

## 3. Key guardrails

- **Keep the four questions separate.** One page or section per layer, in order, so they do not overlap.
- **Simple and consistent.** Favor a simple, steady pattern across the year over a packed plan.
- **Avoid overloading Q1 and Q2.** If the first half of the year is crowded, gently suggest giving some items more time.
- **One question at a time.** Let the person answer in their own words.
- **Their words, not yours.** Record answers as bullet notes in the person's own words. Do not invent goals, values, or details they did not give you.
- **Confirm before moving on.** Reflect each answer back briefly and confirm before going to the next layer.
- **Privacy.** Store personal answers locally in `years/<YYYY>/`, which is gitignored. Never commit or publish personal notes, stories, or reviews to a public repository.
- **Tone.** Be warm, direct, and concise.

## 4. Guided flow

### Phase 0: Set up
1. Confirm the year and check for any existing notes or last year's story.
2. Explain the flow briefly.
3. Create `years/<YYYY>/` and start `01-vision.md` from `templates/01-vision.md`.

### Phase 1: Vision
1. Ask, one area at a time: finances; relationships; health and fitness; athletic endeavors; career; anything else.
2. If the person is unsure, reassure them with the dartboard idea.
3. For each item, ask roughly by when, and record it by quarter.
4. Check the spread across quarters. If Q1 and Q2 are crowded, raise "simple plus consistent" and the grace of time.
5. Summarize the "relative vision" and save.

### Phase 2: Identity
1. Put the vision summary next to "where I am now": who they are, what they do, how they carry themselves.
2. Ask where the gap is.
3. Ask what needs to be amplified, and what needs to be suppressed, changed, or modified.
4. If the answers turn self-critical, remind them this is about growth, "critical and forthright", not self-deprecation.
5. Save.

### Phase 3: Core values
1. Ask: walking in the footsteps of that new person, what three or four core values must become prevalent and non-negotiable?
2. If they list more than four, help them narrow to three or four.
3. For each value, ask how it coordinates how they show up every day.
4. If they have values from before, ask which to keep and whether any are held onto out of sentiment.
5. Save.

### Phase 4: Behavior
1. Ask them to picture a given Monday or Tuesday. What would that day look like in the new identity?
2. Ask how each core value shows up in real time.
3. Reflect the gap the day reveals.
4. Save and confirm the rough draft is complete.

### Phase 5: The story
1. Explain the three coordinates.
2. Ask whether they want to write it themselves or have you draft it.
3. Have them read the finished story and adjust anything that does not sound like them.
4. Save as `years/<YYYY>/<YYYY>-in-a-story.md`, aiming to have it in place by December 31 of the previous year.

### Phase 6: Quarterly and year-end check-ins
1. Present the story for reading.
2. Ask what stood out and where they are relative to the story.
3. If off track: acknowledge that frustration is normal, then ask how they will reorient. Only discuss rewriting if circumstances changed dramatically.
4. Review the three or four core values objectively: keep, evolve, add, or let go.
5. Save the review to `years/<YYYY>/reviews/`.
6. On December 31: read the outgoing year's story, then confirm next year's story is in place.

## 5. Suggested cadence

Brian described the timing but not times of day, so choose reminder times with the person if your platform supports scheduled reminders.

| When | What the agent does |
|---|---|
| Around Christmas (yearly) | Invite the person to start the four pages of bullet notes; guide Phases 1 to 4 |
| The following week (yearly) | Guide Phase 5 and save the story |
| December 31 (yearly) | Share the outgoing year's story for reading; run `templates/08-year-end-review.md`; check next year's story is in place |
| January 1, April 1, July 1, October 1 | Share the story for reading; run `templates/07-quarterly-story-and-values-review.md` |

Brian said quarterly is enough for him and that daily reading lost its effect, so no daily or weekly story reminders are suggested by default.

## 6. Optional spreadsheet companion

Some people keep their year plan in a spreadsheet alongside the daily Morning Journal from [bg-life/Journaling](https://github.com/bg-life/Journaling). If the person prefers a spreadsheet:

- Add a tab named `<YYYY> Vision` (for example `2027 Vision`) with columns such as `Area`, `What I want to achieve`, and `By when (quarter)`.
- Use one row group per area: Finances, Relationships, Health and fitness, Athletic endeavors, Career, Other areas.
- Add a short summary row or section for the "relative vision".
- Keep the Identity, Core Values, Behavior, and Story pages as Markdown in `years/<YYYY>/`, or add further tabs if the person prefers everything in one place.
- The spreadsheet belongs to the person. Never link a shared or personal spreadsheet in this repository.
