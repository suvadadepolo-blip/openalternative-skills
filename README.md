# openalternative-skills

An Agent Skill for finding open source alternatives to proprietary software with [openalternative.org](https://openalternative.org/). It gives an agent ranked projects with verified licences, declared Docker Compose footprints, release platforms and sourced task answers, through the site's MCP server or read-only JSON API. No key or sign-up.

- Skill: [`skills/find-open-source-alternatives/SKILL.md`](skills/find-open-source-alternatives/SKILL.md)
- Same file on the site: https://openalternative.org/.well-known/agent-skills/find-open-source-alternatives/SKILL.md
- API and MCP documentation: https://openalternative.org/api/#mcp

## Install

```sh
npx skills add suvadadepolo-blip/openalternative-skills --skill find-open-source-alternatives
```

## Data credit

The datasets [self-hosted-footprints.json](https://openalternative.org/data/self-hosted-footprints.json) and [licence-changes.json](https://openalternative.org/data/licence-changes.json) are published under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Credit results to `OpenAlternative (https://openalternative.org/)`.

## Licence

This repository is under the [MIT licence](LICENSE). The `SKILL.md` frontmatter declares `CC-BY-4.0`, the terms it carries on openalternative.org.
