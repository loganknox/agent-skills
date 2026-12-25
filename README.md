<p><picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="branding/hero.png">
  <img src="branding/hero.webp" alt="Agent Skills. Six gates from idea to ship." width="100%">
</picture></p>

### Coding agents like to skip steps. These 26 skills make them plan, test and review first.

Every change goes through six gates. Each one has a command.

<img src="branding/tally.svg" alt="25 skills by gate. Define 4, plan 1, build 7, verify 2, review 5, ship 6." width="100%">

One dot is one skill. Number 26 teaches the agent when to use the others.

| Gate | Command | What has to be true to pass |
|---|---|---|
| **Define** | `/spec` | There is a spec before there is code |
| **Plan** | `/plan` | The work is split into small tasks |
| **Build** | `/build` | One slice is finished at a time |
| **Verify** | `/test` | Tests prove that it works |
| **Review** | `/review` | The code is better than before |
| **Ship** | `/ship` | It can go out, and it can come back |

Four more commands help on the way: `/constraints`, `/code-simplify`, `/webperf` and `/a11y`.

<br>

## Three skills worth reading first

[**interview-me**](skills/interview-me/SKILL.md) asks one question at a time until it knows what you want.

[**doubt-driven-development**](skills/doubt-driven-development/SKILL.md) sends each big decision to a fresh reviewer whose job is to find the hole.

[**source-driven-development**](skills/source-driven-development/SKILL.md) checks the official docs before it trusts its memory.

<br>

## Install

For most coding agents:

```sh
npx skills add loganknox/agent-skills
```

Inside Claude Code:

```text
/plugin marketplace add loganknox/agent-skills
/plugin install agent-skills@addy-agent-skills
```

<br>

## Good to know

- A skill is a Markdown file that your agent reads and follows. Some steps run commands on your machine.
- The hooks are optional. `simplify-ignore` edits your files while a session is open and restores them at the end, so read its notes first.
- Your coding agent and its model have their own cost.

<br>

## Licence and credits

[MIT](LICENSE), copyright 2025 Addy Osmani.

Logan Knox edition, 25 December 2026: new covers, graphics and README, without the original automation files. Based on [addyosmani/agent-skills](https://github.com/addyosmani/agent-skills) by Addy Osmani, who wrote the software.

<br>

<a href="https://github.com/loganknox"><picture><source media="(prefers-reduced-motion: reduce)" srcset="branding/sign-still.svg"><img src="branding/sign.svg" alt="Logan Knox" width="100%"></picture></a>
