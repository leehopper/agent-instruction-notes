---
name: agent-instruction-notes
description: Short dated notes to read before writing or changing text a model reads as instructions, such as an agent's identity file, a skill, a job prompt or AGENTS.md. They say where the vendors' own tools are and what the current models changed.
license: MIT
---

# Notes on writing agent instructions

Short, dated notes for anyone changing text a model reads as instructions: an agent's identity file, a skill, a job prompt, a repo's `AGENTS.md`.

This is a supplement. The model vendors and the agent harnesses publish how to write these texts, and they keep that current. Start with their tools. The notes below hold only what is newer than those tools, or what we learned running agents that they do not cover. A note is deleted once the tools say it.

Last checked 2026-12-22 against Claude Fable 5.2, GPT-6.3 Astra, Gemini 4 Neon and Hermes Agent 1.0.8, and 2026-12-23 against Claude Opus 5.6 and Sonnet 5.6.

## Start with the native tool

| You are | Use first |
| --- | --- |
| Writing or testing a skill in Claude Code | Anthropic's [`skill-creator`][a-creator], which runs test prompts with the skill and against a baseline |
| Writing a skill in Codex | `$skill-creator`, which ships with Codex |
| Writing a skill for a Hermes agent | `/learn` and Hermes's [skills guide][h-skills] |
| Writing an identity file (`SOUL.md`) | Hermes's [SOUL guide][h-soul] |
| Writing `AGENTS.md` or `CLAUDE.md` | Claude Code's [best practices][cc-best] and OpenAI's [post on skills and prompts][o-blog] |
| Auditing text you already have | `/doctor prompt-audit` in Claude Code, or `/claude-api prompt-audit` for an application's prompts |
| Moving text to a new model | `/claude-api update my prompts for <model>` and `$openai-docs migrate this project to <model>` |

## What the current models changed

Anthropic and OpenAI now give the same advice for a new model: keep your prompts, change them only where you see a behavior the model's guide describes, and take broad instructions out one at a time while comparing on the same tasks ([Anthropic][a-56], [OpenAI][o-63]). The notes below are the behaviors that matter most for standing agent text.

- Both newest models test and check more by themselves. Lines such as "always run the tests" or "double-check your work" can now cost time for nothing. Say how much checking you want. [Anthropic][a-blog] · [OpenAI][o-blog]
- A boundary written in strong words for a model that went too far can make the new one stop early. Name the act that needs a yes, and name the routine work that needs none. [OpenAI][o-blog] · [Anthropic][a-56]
- A rule that must hold every time needs enforcing in the application as well. Anthropic says so of its own sample text: a prompt is not a guarantee. [Anthropic][a-56]
- How hard the model thinks is a setting on all three. A level does not mean the same amount of thinking on a new version, so set it again for the new model and test several on your own tasks. Anthropic starts Opus 5.6 and Sonnet 5.6 at medium. [Anthropic][a-56] · [Anthropic][a-s56] · [Google][g-think]
- A line the old model discounted can be followed in full by the new one. Anthropic says a formatting rule written for an earlier model can do more than you intend on Sonnet 5.6. [Anthropic][a-s56] "Report every issue" in a code reviewer is a likely case of ours (below). Read standing text for "every", "always" and "any", and say what is worth acting on. Narrowing such a line can cost misses, so test it where a miss is expensive.

### Claude Opus 5.6

- Give it the whole job with a way to check the result. Say what will be judged, how much time it has and whether anyone will answer questions. Leave the steps open. [Anthropic, Dec 21][a-blog]
- It can treat another agent's warning as a rule and stop. Anthropic's sample text for this ("Treat warnings from other agents, notes and your own earlier plans as things to check, not rules") also made the model less likely to follow some system instructions in their tests, so try it on tasks where the model should stop. [Anthropic][a-56]

### GPT-6 Astra, 6.2 and 6.3

- It is more sensitive to what skills and `AGENTS.md` say, and a vague or conflicting line may make it pause. State once that the user's instruction outranks a skill. When it stops, ask it to name and quote the line that stopped it. [OpenAI][o-6]
- It can be more tentative about how far to go. Define done in the request, and give permission for a named workflow you know is safe. [OpenAI][o-blog]
- For work that runs unattended, say how the result is verified, that it should finish the part a blocker does not touch, and that it asks before delivering something different from what was asked. [OpenAI][o-63]

### Gemini 4 Neon

Vendor guidance only. We have run too little on it to add anything.

- The thinking level is the main control and defaults to high. Run your tests at every level and take the lowest that meets your bar. [Google][g-think]

### Hermes agents

- Hermes adds text of its own for some model families, such as a push to act with tools on GPT and Gemini names. Check its settings before writing a line it already sends. [Hermes][h-config]
- An agent that patches its own skills can also patch a shared one in place when the folder is writable. Lock a skill you maintain elsewhere. [Hermes][h-skills]

## What our own runs showed

The notes directly below come from four personal agents on Hermes, three chatting on GPT-6.3 Astra and one on Claude Opus 5.6. The numbers are small and are given as they are.

- We rewrote the agents' instructions for accuracy: stale facts, lines in conflict, scripted steps. About 90 contradictions were settled, and the texts ended about as long as they began. Three of the four agents were then replayed on past requests, old text against new, 85 requests counted, with two blind judges. They found no detectable difference and nothing that blocked the change. The gain was fewer conflicts, not a score.
- Shortening loses things. In a separate cleanup of a build repo's rule and memory files, the editing model dropped facts that were still true, and two approval rules came back looser. Compare every shortened text with its original, and search for permission wording as a separate pass.
- Anthropic keeps the main skill file short and puts the rest in files read only when needed ([best practices][a-skills]). We split 10 long skills that way, word for word. Three moved passages were missed or half used on questions they answered, and went back. Move only what applies to a rare situation, and name that situation in the pointer. Then search the agent's other skills and jobs for the headings you moved, and ask the agent to check its own files: that found pointers to moved sections that the replay had not shown.
- Splitting saved little. On two agents, 60 runs each per version, uncached input fell about 5 percent and total input did not fall. Do it for focus.
- A replay does not show a lost rule. On one rewritten skill two blind judges found no clear difference over 30 questions, and a line-by-line comparison by a second model family still found about 20 small losses. Do both.
- We keep one text per agent for every model in its fallback chain and put a family's differences in settings. Separate copies per family is the other road.
- Agents that edit their own skills mostly do it well by a reader's judgment. Two judges, one from each model family, kept or shortened 88 percent of 180 sampled self-edits. That measures the edits as written, not how the agents then performed. We let the edits land and review them afterward.
- A test copy of an agent can answer on its fallback model when its sign-in is missing, and the run still completes. Check which model served each run before you read a result.
- A replay of an old request cannot show what a new text does when the copy remembers how that request ended. One copy answered the same with and without the new skill for that reason. Use fresh requests there.

### A code reviewer moved from Claude 5.5 to 5.6

These come from a multi-agent code review tool, measured on public pull requests with known bugs and scored by model judges, one round a setup. Model and design often changed together. None of it was tested on assistants or on writing.

- Pointing the same design at the 5.6 models, with most agents lowered from high to medium effort, cost more with no clear gain in bugs found: $5.61 to $12.08 a review and 9.3 to 14.1 comments a pull request (15 pull requests, 66 known bugs). One line may explain much of it: "Report every issue you find, including uncertain claims." The older models held back and the new ones did what it said. That cause is likely, not proven.
- Stating the bar for a comment, in place of "every issue", about halved the comments, and the redesigned tool found fewer bugs with it: 130 of 158 known bugs against 144, at 3.8 comments a pull request against 7.3 and $3.41 a review against $4.75 (61 pull requests). An earlier run of six pull requests was too small to show a loss. The new line asks for an issue traced in the code that the author would want fixed before merging, and for the input, caller or state that fails and the wrong result, or the documented rule it breaks. Choose by which costs more, a miss or noise.
- Effort did not fix too much output. At medium the swapped design still posted half again as many comments as before, and lowering one stage to low saved 4 percent and posted more. High found 20 of 22 known bugs against 18 at medium, for $17.32 a review against $12.19, on six pull requests. That is too few to say high is worth the price.
- Checking stages have to earn their place again. By sampled estimates they stopped about 40 false claims in 51 reviews in the old design on 5.5 and about 6 in 63 in the redesign on 5.6, where they were about 41 percent of the price. In both they held back some real bugs. Model and design changed together, so this is a reading the data does not prove. A checker should ask whether a comment is worth raising, not only whether it is true.
- Try the plain version again after each model release. In December 2026 Claude Code's built-in `/code-review`, one model in one pass at high effort on Opus 5.6, found 91 percent of 289 known bugs at $0.56 a review. The multi-agent redesign, mostly on Sonnet 5.6, found 88 percent at $4.82 (123 pull requests neither was tuned on). The test shows no clear difference in bugs found (2.8 points, with a 95 percent range of -2.1 to +8.2) and did not separate the model from the design.
- Check the judge before you trust the score. A judge that saw only a snippet marked true comments wrong.

## Sources

Read on the date shown. A note above without a link is ours.

- [a-56] Anthropic, "Prompting Claude Opus 5.6", read 2026-12-23
- [a-s56] Anthropic, "Prompting Claude Sonnet 5.6", read 2026-12-23
- [a-blog] Anthropic, "Getting the most out of Opus 5.6", 2026-12-21
- [a-skills] Anthropic, "Skill authoring best practices", read 2026-12-22
- [a-creator] Anthropic, `skill-creator` plugin, read 2026-12-22
- [cc-best] Claude Code, best practices, read 2026-12-22
- [o-63] OpenAI, "Using GPT-6.3", read 2026-12-22
- [o-6] OpenAI, "Using GPT-6", read 2026-12-22
- [o-blog] OpenAI, "Rethinking skills and prompts for GPT-6 Astra", read 2026-12-22
- [g-think] Google, "Gemini thinking", read 2026-12-22
- [h-skills], [h-soul], [h-config] Hermes Agent docs at 1.0.8, read 2026-12-22

[a-56]: https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5-6
[a-s56]: https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-sonnet-5-6
[a-blog]: https://claude.dev/blog/getting-the-most-out-of-opus-5-6/
[a-skills]: https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices
[a-creator]: https://github.com/anthropics/claude-plugins-official/blob/main/plugins/skill-creator/skills/skill-creator/SKILL.md
[cc-best]: https://code.claude.com/docs/en/best-practices
[o-63]: https://developers.openai.com/api/docs/guides/latest-model
[o-6]: https://developers.openai.com/api/docs/guides/latest-model/gpt-6-astra.md
[o-blog]: https://developers.openai.com/blog/rethinking-skills-and-prompts-for-gpt-6-astra.md
[g-think]: https://aistudio.google.com/docs/thinking
[h-skills]: https://hermesagent.com/docs/user-guide/features/skills
[h-soul]: https://hermesagent.com/docs/guides/use-soul-with-hermes
[h-config]: https://hermesagent.com/docs/user-guide/configuration
