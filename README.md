# Swiss Tech Skills

AI skills for people who build websites and apps in Switzerland. They are for developers, not for lawyers.

| Skill | What it does |
| --- | --- |
| [legal-check](skills/legal-check/SKILL.md) | Checks a website or web app for legal risks under Swiss law, fixes them in the code and records what is still open |

## legal-check

Many free website checks only look at EU rules. Swiss law differs: a site with only necessary cookies needs no banner, and a normal contact form needs no consent checkbox. This skill finds out what your site needs, and also tells you what it does **not** need.

- Goes through 26 points: privacy policy, imprint, cookies, forms, third-party embeds, prices, terms, reviews, image rights, accessibility and more
- Reads the code and, if possible, the running site, and names a reason for every result
- Implements what is missing and asks you for facts it cannot know, such as the company's address
- Writes the result to `LEGAL.md`, so the next check is short
- Adds EU rules only if the site targets EU customers

The rules and their sources are in [law.md](skills/legal-check/references/law.md), last checked on 25 December 2026. The EU part comes mostly from law firms and official guides, not from the legal texts.

> **This is not legal advice.** The skill lowers risk but can be wrong or out of date. Let a lawyer review legal texts before you publish them.

## Install

In Claude Code:

```text
/plugin marketplace add A1eeee/swiss-tech-skills
/plugin install swiss-tech@swiss-tech-skills
```

Then run `/swiss-tech:legal-check` in your project, or ask: "Does my site need a cookie banner?"

For other AI tools that read `SKILL.md` files, copy the folder `skills/legal-check` into the tool's skills folder. Only tested in Claude Code so far.

## Contribute

Found a mistake or a changed law? Open an issue with a link to the official source.

## License

[MIT](LICENSE)
