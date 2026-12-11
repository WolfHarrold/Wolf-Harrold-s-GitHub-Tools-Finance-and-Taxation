# AGENTS.md: Wolf Harrold's GitHub Tools - Finance and Taxation

This file tells AI coding agents (Claude Code, Codex, Cursor, Copilot, Gemini CLI and others) how to work on this repo. People read README.md. Format: https://agents.md

## Project Overview

Free Australian money tools on GitHub Pages, with a Victorian focus. Each page is one self-contained HTML file.

## Files

- `index.html`: the main tools page (myTax steps, refund estimator, pay calculator, Fair Work pay check, budget planner and more).
- `basic-rate.html`: the Basic Rate Calculator (Centrelink payments).
- `dsp-claim-planner.html`: the DSP Claim Planner.

## Build And Test

- There is no build step and no test suite.
- Open each page in a browser. Check it at phone width (390 px) and desktop width (1280 px).
- Open the browser console. Make sure that there are no errors.
- After a change to a rate or a formula, check the result against an official worked example (ATO, Services Australia or DSS). Put the example in the commit message.

## Repo Rules

- Each rate, threshold and date must come from an official source (ato.gov.au, servicesaustralia.gov.au, dss.gov.au, fairwork.gov.au, legislation.gov.au). Link the source and show the "as at" date.
- The tools give general information. They are not financial, tax or legal advice. Keep that line on each page.
- Data that a person types stays in their browser (localStorage). Do not send it anywhere.
- Each page starts blank. Do not add example figures or personal details.
- Keep the current look of each page.

## Copies Of Files

- `basic-rate.html` is also `index.html` in the Centrelink-Basic-Rate-Calculator repo. **This repo has the master copy.**
- When you change `basic-rate.html`, tell Davi to copy it to that repo, or to retire that repo.

## Rules For Every Agent

- **Owner:** Davi (Wolf Harrold). He is a beginner coder. After each change, explain what you did in short, plain steps.
- **Writing:** Write replies and page text in short, plain ASD-STE100 style (ASD-100). Use Australian spelling and English only. Use Title Case for titles.
- **Access:** Meet WCAG 2.1 AA (HCD-100). Make each page work on a phone first. Keep text contrast at 4.5:1 or more and touch targets at 44 px or more. Keep a visible keyboard focus. Stop animation when the device asks for reduced motion.
- **Facts:** Do not invent facts. If a fact is missing, ask Davi. On a public page, link each fact to its source.
- **Secrets:** Never write an API key, password or token in a file or a commit.
- **Privacy:** Keep home and work separate. Put no Employment Plus data and no personal details in this repo. In screenshots, hide names, emails, IDs and exact times.
- **Scope:** Change only what the task needs. Ask Davi before you delete a file, add a dependency or rename the repo.
- **Commands:** You can run the commands in "Build And Test". Do not run deploy commands.

## Commits And Pull Requests

- Work on a new branch. Open a pull request. Davi reviews and merges it.
- Write a short commit message that says what changed and why.
- Do the checks in "Build And Test" before you commit.

## About This File

- This file is the master set of agent rules for this repo. If a CLAUDE.md file exists, it only imports this file.
- When a rule changes, update this file in the same pull request.
- If a sub-folder needs different rules, add an AGENTS.md file in that folder. The nearest file wins.
