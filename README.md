# Resume Review & Job Search by ApplyLoop

Find open jobs that fit your résumé, then get a short editing plan for the one you want. The plugin searches companies' own job boards, ranks the openings by the skills you show, and helps you review your résumé against a posting. Every suggested edit is linked to an example you supplied.

## What you can ask

- “Find remote data analyst jobs in Europe that fit my résumé.”
- “Which nurse jobs are open within reach of Hamburg?”
- “Compare my résumé to this posting. Which requirements do I already show?”
- “I have not used Snowflake. Which of my SQL examples still matter for this role?”

Paste your résumé without personal contact details. A job search works without one. No account is required.

## The two skills

**find-jobs** looks for open positions by job title and place, or remote. You get the title, company, place, pay when it is stated and the link to the original posting. With a résumé, the best fits come first and each job lists the skills it still asks for. The search reads boards on Greenhouse, Lever, Ashby, Workable, Personio, Recruitee and Teamtailor once a day.

**review-resume** compares your résumé with one posting. You see where a requirement is already supported, where a different phrase hides a good match and where you still need experience. You get up to three suggested edits.

## What it does not do

The ApplyLoop connector measures how many requested skills appear in your text. That cannot predict a hiring decision. The plugin is for people reviewing their own materials. It does not evaluate candidates for employers, invent experience, submit applications or contact anyone.

## Install in Claude Code

```
/plugin install applyloop-resume-review --marketplace masapasa/applyloop-resume-review
```

## Data handling

A search sends the job title and place, and your résumé text if you agree to that, to ApplyLoop, operated by Nubri GmbH. A review sends your résumé text and the posting's text or public link; with a link, ApplyLoop fetches that posting. Remove names, contact details, private links and confidential information first. ApplyLoop does not save the résumé text of a search or a review. Your chat provider handles the conversation under its own terms. The plugin does not read local files or change your documents.

[Documentation](https://www.applyloop.app/mcp-server/) · [Privacy](https://www.applyloop.app/privacy) · [Terms](https://www.applyloop.app/terms) · [Support](https://www.applyloop.app/contact)

Copyright 2026 Nubri GmbH. All rights reserved.
