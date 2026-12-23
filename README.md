# agent-instruction-notes

One page of dated notes on writing instructions for AI agents: identity files, skills, job prompts and `AGENTS.md`. A side file holds what one code review tool's move to a new model showed.

It is a supplement. It points to the vendors' own tools, sums up the vendor guidance that most often changes standing agent text, and adds what we saw running agents. Our own notes are observations from small runs, not rules, and one is deleted once the vendors say it.

Read the page: [skills/agent-instruction-notes/SKILL.md](skills/agent-instruction-notes/SKILL.md)

## Install

The page is one skill in the open [Agent Skills](https://agentskills.io) layout, so an agent can load it when it is about to write instruction text.

Claude Code:

```
/plugin marketplace add leehopper/agent-instruction-notes
/plugin install agent-instruction-notes@agent-instruction-notes
```

Hermes Agent:

```
hermes skills install leehopper/agent-instruction-notes/skills/agent-instruction-notes
```

To follow changes instead of holding a copy, clone this repo and add its `skills` folder to `skills.external_dirs` in the agent's config.

Codex, or any tool that reads `~/.agents/skills`: clone this repo and link `skills/agent-instruction-notes` into that folder.

## Changes

A note changes when a model changes or a vendor publishes new guidance. Each change cites its source. Corrections are welcome as an issue or a pull request.

## License

MIT
