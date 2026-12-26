# Checks

Letters in brackets, such as [DSG], point to the section in [`law.md`](law.md). "Good practice" means no Swiss law clearly requires it.

## Always

These apply to every public site.

### 1. Business details (imprint)

- Look for: full registered company name, legal form, postal address, e-mail address. UID and phone are good practice.
- Required for anyone who offers goods or services online [UWG], and the privacy policy needs the operator's identity and contact anyway [DSG]. A contact form does not replace the e-mail address.
- The name must be the one in the commercial register, complete and unchanged, if the company is registered [OR]. A brand name can stand next to it.
- Do: one page, linked in every footer.

### 2. Privacy policy

- Required as soon as personal data is collected, and server logs with IP addresses can already be that [DSG].
- Must contain: who is responsible and how to reach them, each purpose, recipients or their categories, and **every country** data goes to, with the safeguard used. Good practice: how long data is kept, the visitor's rights, date of the text.
- Compare each sentence with the data list. Typical faults: names a service the site does not use, leaves out hosting or mail provider, says "no cookies" while `localStorage` or a captcha is used, promises a deletion nobody does.
- Do: one page, linked in every footer and next to every form.

### 3. Only necessary data

- For each form field: what happens if it is missing? If nothing, delete it or make it optional [DSG].
- Phone, date of birth, gender, address and company are rarely necessary for an enquiry.
- Also check: personal data in URLs, logs, error tracking and analytics events; data that is never deleted.

### 4. Third-party embeds

- Fonts, maps, videos, social buttons, captcha, chat widgets, CDN scripts. Each one sends at least the visitor's IP address to that company, and the site operator shares the responsibility [Cookies].
- Do, in this order: remove it, host it yourself, replace it with a link or a still image, or load it only after a click on a notice that names the company (two-click solution).
- A captcha for security can count as technically necessary. It still belongs in the privacy policy.

### 5. Cookies and storage

- List every cookie, `localStorage`, `sessionStorage` and pixel with purpose, provider and duration. Then decide with item 11.
- Visitors must be told which ones are used, what for, and how to refuse them [Cookies]. A section in the privacy policy is enough. A separate cookie policy is only useful if the list is long.

### 6. Reviews, claims and numbers

- Look for: testimonials, star ratings, customer counts, customer logos, "No. 1", "leading", "100% secure", "guaranteed", certificates, uptime, awards, "GDPR compliant", team photos from stock, invented case studies, countdowns and "only 2 left".
- False or misleading statements about yourself, your services or prices are unfair competition [UWG]. This covers invented reviews too. Real ones need the person's permission.
- Do: ask for proof. Without proof, propose removal or a wording that is true. Placeholder reviews from a template must go before launch.

### 7. Image, text, font and software rights

- In Switzerland every photo is protected, also a simple product photo [URG]. "Found on Google" is not a licence.
- For each image, icon set, font, video, map or other data set and copied text: source, licence, whether commercial use is allowed, whether a credit is required. Record it where the project already does, otherwise in `LEGAL.md`.
- Recognisable people need to have agreed. Check code licences only where the site ships the code, and keep required notices.
- Other companies' names and logos: fine to name what you work with, not to suggest a partnership that does not exist.

### 8. Accessibility

- Private companies in Switzerland have no general duty to follow WCAG today, but must not discriminate against people with disabilities [BehiG]. Public bodies and companies with a public concession have stricter duties. The law is changing. Treat this as good practice and do it anyway: target WCAG 2.2 AA.
- **Alt text:** meaningful images describe their content, decorative ones have `alt=""`.
- **Contrast:** 4.5:1 for text, 3:1 for large text and for controls. Measure it, also in dark mode and on hover.
- **Keyboard:** everything works with Tab, Enter, Space and Escape; focus is visible and in a sensible order; nothing traps it.
- **Forms:** every field has a visible `<label>`; errors are written as text and linked to the field; required fields are marked in words.
- **Buttons and links:** the label says what happens ("Send request", not "Click here" or "OK"). Icon buttons have an accessible name.
- Also: `lang` on `<html>`, one `h1`, headings in order, page works at 200% zoom, `prefers-reduced-motion` respected.

### 9. Secure transfer

- Security that fits the risk is a legal duty [DSG]: HTTPS everywhere, forms never by plain HTTP, mail sent with TLS, secrets not in the client, access to stored data limited.
- This is only the legal minimum. For a real security check, use a security review.

## Depends on the site

### 10. Forms and form consent

- **When:** the site has a form.
- A normal contact form needs **no** consent checkbox in Switzerland: the visitor asks, you answer. It needs a short sentence with a link to the privacy policy [DSG].
- A checkbox is needed for a second purpose, such as a newsletter, and for sensitive data. It is never ticked in advance and never required to send the form.

### 11. Cookie consent

- **Only necessary cookies** (login, cart, language the visitor chose, load balancing, protection against bots): no banner. Mention them in the privacy policy.
- **Non-essential, such as statistics or normal advertising:** in Switzerland, inform and offer an easy, visible way to refuse, in principle before they are set. A banner is one way, not the only one.
- **Sensitive data, high-risk profiling, such as advertising tracking across many sites, or commercial cookies on sites with sensitive content:** active consent first.
- **Site targets the EU:** active consent first for everything that is not necessary [EU].
- If a banner is needed: nothing loads before the choice; "Reject" is as visible and as quick as "Accept"; purposes can be chosen separately; no ticked boxes for anything that needs consent; the site works after rejecting; a footer link reopens the choice.
- `later` trigger: the first non-essential cookie, tracker or embed.

### 12. Analytics

- **When:** any analytics, heatmap, session recording, tag manager or advertising pixel is loaded.
- First ask whether anybody looks at the numbers. If not, remove it.
- Prefer statistics without cookies, on your own server or with a processor who does not use the data for itself, and anonymise at once. This can rely on the statistics rule and needs no consent in Switzerland [Cookies]. It still needs a line in the privacy policy.
- Session recordings must hide form input.

### 13. Terms and conditions

- **When:** the site sells, takes bookings that cost money, or has accounts or a service with rules.
- Not needed for a site that only informs or takes enquiries. No Swiss law requires terms; they are for your protection.
- The customer must be able to read them before ordering and accept them actively. Unusual clauses must be pointed out.
- Terms towards consumers must not be clearly one-sided [UWG]. The time limit for defect claims on new goods cannot be cut below two years for consumers [OR].

### 14. Refund and return policy

- **When:** the site sells something.
- Switzerland has no general right of withdrawal for online purchases. State clearly what you offer, also if it is "no returns". Never promise more than you do.
- Selling to EU consumers: 14 days and an online withdrawal function [EU].
- Subscriptions: price, term, renewal and how to cancel, next to the order button.

### 15. Order process

- **When:** a contract can be concluded on the site.
- Required, also towards businesses [UWG]: show the steps that lead to the contract, let customers check and correct before ordering, confirm the order at once by e-mail, plus the business details from item 1.
- The last button says that it costs money ("Order and pay"). In Switzerland good practice, in the EU a duty.

### 16. Prices

- **When:** prices are shown.
- To consumers: final price in CHF with VAT and every surcharge that cannot be avoided. Shipping may be shown separately, clearly and near the price [PBV].
- Only to businesses: prices without VAT are fine if the page says so and is clearly meant for businesses. Mixed audience: show the price with VAT.
- Crossed-out and introductory prices only within the rules [PBV].
- Prices that are targets or examples must be marked as such.

### 17. Newsletter and advertising by e-mail

- **When:** the site collects addresses for mailings.
- Consent first, correct sender, free and easy unsubscribe in every mail [UWG]. Exception: your own similar products to people who bought something and were told they can refuse.
- Double opt-in is good practice, because you must be able to prove consent. Store when and how.

### 18. Processors and data abroad

- **When:** another company stores or handles personal data, which includes hosting, mail and error tracking.
- Needs a contract that covers data processing [DSG].
- Country on the Swiss adequacy list: name it in the privacy policy. USA: only fine for companies certified under the Swiss-U.S. Data Privacy Framework; look up each company. Otherwise standard contractual clauses.
- "Your data stays in Switzerland" must be true for mail, backups, logs, support tools and analytics too.

### 19. Accounts and stored customer data

- **When:** people can register, or customer data is kept in a database.
- Needs: a way to get, correct and delete one's data (answer within 30 days, usually free), deletion rules, a plan for data breaches [DSG].
- A record of processing is only a duty from 250 employees, or with much sensitive data or high-risk profiling.

### 20. Sensitive data

- **When:** health, religion, politics, trade unions, sexuality, ethnicity, genetics, biometrics, criminal or social-assistance data. Free text fields and file uploads can collect them too, such as in job applications.
- Consent must be explicit where it is needed. Large amounts need an impact assessment before starting [DSG]. Mark `lawyer`.

### 21. AI features and automated decisions

- **When:** a chatbot, generated content, scoring or automatic rejection.
- Say that it is AI, name the provider and country in the privacy policy, tell people not to enter sensitive data, and do not let it promise prices or contracts.
- If a decision with real effects is made only by software, tell the person and let a human review it on request [DSG].

### 22. Content from users

- **When:** comments, reviews, uploads or public profiles.
- Needs: rules, a way to report content, somebody who reacts, and the right to show what users upload.

### 23. "Swiss", origin and climate claims

- **When:** the site uses "Swiss", "Swiss made", the Swiss cross, a place of origin, "climate neutral", "green" or similar.
- A service may be called Swiss if the company has its seat **and** is really managed in Switzerland. Goods have their own, stricter rules [MSchG]. The federal coat of arms (cross in a shield) is not for companies: mark `lawyer` if used.
- Climate claims need objective proof that can be checked [UWG]. Without it, remove them.

### 24. Comparisons with competitors

- **When:** a competitor is named, or a comparison table is shown.
- Allowed if true, current, not misleading and not needlessly degrading [UWG]. Record source and date for each value.

### 25. EU customers

- **When:** the site targets people in the EU, see step 2 of the skill. That somebody from the EU can open it is not enough.
- Go through [EU]: GDPR with an EU representative, consent for cookies, accessibility for consumer services, right of withdrawal, national imprint rules such as in Germany. Mark `lawyer`.
- `later` trigger: first sales, prices or advertising aimed at an EU country.

### 26. Anything else

Look for what this list does not cover: competitions, vouchers, age limits, recorded calls, job applications, donations, content for children, licences the business itself needs, promises in e-mails the site sends. Add each with a class.
