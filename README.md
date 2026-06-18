# s8sskills / netlify

Serverless skills for **Netlify** — reusable, agent-ready instructions that
teach your AI coding agent how to build and deploy serverless apps on Netlify.

Part of [s8sskills](https://s8sskills.com): one skill pack per cloud vendor.

## Install

Install every skill in this pack into your agent (Claude Code, etc.):

```sh
npx skills add s8sskills/netlify
```

Or install a single skill:

```sh
npx skills add https://github.com/s8sskills/netlify/tree/main/skills/netlify-deploy
```

`npx skills` is the open agent-skills installer ([vercel-labs/skills](https://github.com/vercel-labs/skills)).
It drops each skill into your agent's skills directory (e.g. `.claude/skills/`),
where the agent picks it up automatically when a task matches the skill's
`description`.

## Skills

| Skill | What it does |
| --- | --- |
| [`netlify-project-setup`](skills/netlify-project-setup/SKILL.md) | Authenticate with Netlify CLI, initialize or link local code to a Netlify site, and configure basic routing/redirect configurations. |
| [`netlify-deploy`](skills/netlify-deploy/SKILL.md) | Run production or preview builds, configure environment variables via CLI, deploy static assets and serverless/edge functions. |

## Layout

Skills follow the standard discovery layout — one directory per skill, each with
a `SKILL.md` whose YAML frontmatter declares `name` and `description`:

```
skills/
  netlify-project-setup/SKILL.md
  netlify-deploy/SKILL.md
```

## Contributing

New Netlify serverless skill ideas welcome. Add a
`skills/<name>/SKILL.md` with `name` + `description` frontmatter and open a PR.
Keep each skill focused on one task, with concrete commands and a verification
step.

## License

See [LICENSE](LICENSE).
