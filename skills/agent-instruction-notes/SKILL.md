---
name: agent-instruction-notes
description: Short dated notes to read before writing or changing text a model reads as instructions, such as an agent's identity file, a skill, a job prompt or AGENTS.md. They say where the vendors' own tools are and what the current models changed.
license: MIT
---

# Notes on writing agent instructions

Short, dated notes for anyone changing text a model reads as instructions: an agent's identity file, a skill, a job prompt, a repo's `AGENTS.md`.

This is a supplement. The model vendors and the agent harnesses publish how to write these texts, and they keep that current. Start with their tools. The notes below hold only what is newer than those tools, or what we learned running long-lived agents that they do not cover. A note is deleted once the tools say it.

Last checked 2026-12-22 against Claude Opus 5.6 and Fable 5.2, GPT-6.3 Astra, Gemini 4 Neon and Hermes Agent 1.0.8.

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
- How hard the model thinks is a setting on all three. A level does not mean the same amount of thinking on a new version, so test several on your own tasks. [Anthropic][a-56] · [Google][g-think]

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

These come from four personal agents on Hermes, three chatting on GPT-6.3 Astra and one on Claude Opus 5.6. The numbers are small and are given as they are.

- We rewrote the agents' instructions for accuracy: stale facts, lines in conflict, scripted steps. About 90 contradictions were settled, and the texts ended about as long as they began. Three of the four agents were then replayed on past requests, old text against new, 85 requests counted, with two blind judges. They found no detectable difference and nothing that blocked the change. The gain was fewer conflicts, not a score.
- Shortening loses things. In a separate cleanup of a build repo's rule and memory files, the editing model dropped facts that were still true, and two approval rules came back looser. Compare every shortened text with its original, and search for permission wording as a separate pass.
- To make a long skill leaner, we moved the passages that apply to one situation into reference files, word for word, and left the rest alone. Anthropic describes the same layout: the main file is read when the skill is relevant, and other files only when needed ([skill best practices][a-skills]). It was not free. Three moved passages were missed or half used on questions they answered, and went back into the main file. Move a passage only when its situation is rare and the pointer can name it in words a person would use. Then search the agent's other skills, rules and job prompts for the headings you moved, because they may send the reader to a section that is no longer there. Asking each agent to check its own new files found several of these, plus pointers that named too few situations, after the replay and the reviews had passed.
- The saving from that layout was small. We ran two agents on the same 30 requests twice with the old files and twice with the new. The main files of the split skills were a quarter to four fifths shorter, but new input (everything not read from the prompt cache) fell only about 5 percent per run, and total input did not fall. Do it for focus, and rank the skills by length times how often they load before you start.
- One agent's main skill was rewritten in full. The whole came out 15 percent shorter, and the part it reads on every run fell by more than half, because plans that few questions need moved to their own file. Two blind judges leaned toward it over 30 questions (averaged over the judges, about 6 more wins than losses, p 0.08, so not a proven gain). A second model family then compared it line by line and still found about 20 small losses, one of them a limit that had become harder to reach. The replay had not shown those. Do both.
- We keep one text per agent for every model in its fallback chain and put a family's differences in settings. Separate copies per family is the other road.
- Agents that edit their own skills mostly do it well by a reader's judgment. Two judges, one from each model family, kept or shortened 88 percent of 180 sampled self-edits. That measures the edits as written, not how the agents then performed. We let the edits land and review them afterward.
- A test copy of an agent can answer on its fallback model when its sign-in is missing, and the run still completes. Check which model served each run before you read a result.
- A replay of an old request cannot show what a new text does when the copy remembers how that request ended. One copy answered the same with and without the new skill for that reason. Use fresh requests there.

## Sources

Read on the date shown. A note above without a link is ours.

- [a-56] Anthropic, "Prompting Claude Opus 5.6", read 2026-12-22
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
