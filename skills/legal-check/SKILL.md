---
name: legal-check
description: "Check a website or web app for legal risks under Swiss law (and EU law if it targets EU customers) and fix them: privacy policy, imprint and business details, terms, refund policy, cookies and consent, forms, analytics, third-party embeds, accessibility, reviews, claims, prices, image rights. Use when asked for a legal check, privacy or compliance review, whether a site needs a cookie banner, privacy policy, imprint or terms, before launching a site, or after adding a form, shop, newsletter, analytics or embed."
---

# Legal check

Find out what this site legally needs, implement that, and record what it does not need yet and why. The goal is a site that nobody has a good reason to complain about, without banners, checkboxes and pages it does not need.

This lowers risk. It is not legal advice, and you must not call a site "legally safe" or "compliant".

If the user only wants a check, do steps 1 to 3, show the result and change nothing.

## 1. Prepare

1. Find the repository and the app that serves the site. If there are several, ask which one.
2. Read its `AGENTS.md`, `CLAUDE.md` and `README.md` and follow them.
3. Run `git status`. If files you would change have uncommitted changes, tell the user before editing them.
4. If `LEGAL.md` exists in the repository root, read it. Check whether each `later` trigger has happened, look at what changed since the commit it names, and check the `always` items again. Keep earlier decisions unless the facts changed.

## 2. Understand the site

Write down facts, each with the file or request that proves it. Do not guess.

- **Operator:** company name, legal form, UID, address, e-mail.
- **Audience:** consumers, businesses or both. Only Switzerland, or also the EU: euro prices, delivery to EU countries, a country domain such as `.de`, advertising there. A site in German alone does not target Germany.
- **Purpose:** only informs, takes enquiries, sells, has accounts, sends newsletters, shows content from users.
- **Stage:** not launched, live, or live with real customers.
- **Data:** every form field and where it goes; cookies, `localStorage` and similar; server logs; e-mail; database; how long each is kept.
- **Other companies:** every external request (fonts, maps, video, analytics, captcha, CDN, payment, chat, error tracking) and every service that stores data (hosting, mail, database), with its country.

Search the code first, including `TODO` comments and placeholders: they often name facts nobody has confirmed. Then open the running site if you can, and list cookies, storage and external requests **before** any click. Code alone misses what scripts load later. If you cannot run it, say so in the result.

## 3. Classify

Go through every item in [`references/checks.md`](references/checks.md). Give each one a class and a state.

| Class | Meaning |
| --- | --- |
| `always` | Every public site needs it. Implement. |
| `needed here` | Needed because of what this site does. Name the fact. Implement. |
| `later` | Not needed now. Name the exact trigger, such as "when analytics is added". |
| `not needed` | Does not fit this site. Name the reason. |

States: `ok`, `fix`, `ask` (a fact or decision is missing), `lawyer` (you cannot judge it).

- For each item, separate what the law requires from what is good practice. Never present good practice as a duty.
- The rules and sources are in [`references/law.md`](references/law.md). It has a date. If it is older than six months, or an answer depends on a rule marked "changing", check the source again before relying on it. If the law changed, say so and propose an update to this skill.
- If the site is in a regulated field (health, finance, insurance, law, gambling, alcohol, tobacco, food supplements, products for children), do the normal check and mark that field `lawyer`.

## 4. Ask once

Collect all open questions and ask them in one message, each with your recommendation. Ask only what the code, the repository and the running site cannot answer, usually:

- missing operator details
- how long enquiries, accounts and orders are kept
- whether a review, number, certificate or customer logo is real, and what proves it
- where an image comes from and which licence it has
- whether to remove, replace or keep an embed or tracker
- what the refund rules should be

Implement what does not depend on an answer while you wait, if the user agrees.

## 5. Implement

Implement everything classed `always` or `needed here` that is not `ok`.

1. **Remove before you add.** A tracker, embed or form field nobody needs is best deleted: then it needs no consent and no text. Host fonts yourself. Propose the removal and let the user decide if it has a visible effect.
2. **Use what the project has:** its components, tokens, page layout, translations and routes. Add no consent library if there is nothing to consent to.
3. **Write legal texts from the facts in step 2.** Every sentence must match what the code does. No text blocks about services the site does not use.
4. **Never invent facts.** Put a missing one in square brackets, such as `[UID]`, and list it. A page with brackets must not go live.
5. Write in every language the site has, in plain words. For Swiss German, use "ss" instead of "ß".
6. Mark each legal text as a draft in a code comment and in `LEGAL.md` until a person has approved it. Terms, refund rules and anything marked `lawyer` need a lawyer before launch.
7. **Never delete or rewrite content silently.** Show reviews, claims, customer logos and images with your concern, and change them after the user answers.

## 6. Verify

- Build the site and run its tests.
- Open it again: no non-essential cookie, storage or external request before the visitor could decide; rejecting really stops them; the choice can be changed later.
- Legal pages are linked in the footer of every page, in every language.
- Use the forms and menus with the keyboard only. Measure the contrast of the colours you touched.
- Search for `[` placeholders in the legal texts and list them.

Report anything you could not verify.

## 7. Record and hand over

Write `LEGAL.md` in the repository root. If the repository is public, or you cannot tell, ask first: the file lists weak points. Never put personal data or secrets in it.

```markdown
# Legal check

Last check: <date>, commit <short hash>. Law as of <date in law.md>. Not legal advice.

Site: <one sentence: operator, audience, purpose, stage>

| Item | Class | State | Reason or trigger |
| --- | --- | --- | --- |

## Open before launch

- <missing fact, decision or legal review, and who has to do it>

## Data and services

| Data or service | Purpose | Recipient and country | Kept for |
| --- | --- | --- | --- |
```

List every item from `checks.md`, also the ones that are not needed. That is what makes the next check short.

Then show the user the diff, in this order: what was fixed, what is still open and blocks the launch, what may be needed later and when. Ask before committing.
