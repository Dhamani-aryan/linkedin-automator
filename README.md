# LinkedIn Automator

A local app for running small, careful LinkedIn outreach campaigns. It works in your own signed-in Chrome, keeps to limits you set, and stops messaging anyone who replies.

![The workflow editor: a connection request, a wait for acceptance, a message and a reply check](docs/images/workflow.png)

*Every action gets its own check. Remove the action and its check goes with it, but you cannot keep the action and drop the check.*

[Read how it was built](https://aryan-dhamani.vercel.app/projects/linkedin-automator) · [Architecture](docs/ARCHITECTURE.md) · [Security notes](SECURITY.md)

> **Before you use it:** LinkedIn's terms restrict scraping and automation, and using a tool like this can get an account limited. This is a prototype for learning, built around low volume and human review.

## Why I built it

Most outreach tools are built for volume. I started from the other side: the account belongs to a real person, and losing it costs more than any campaign is worth. So the hard part is not clicking a button. It is knowing whether a message really went out, and never sending it twice.

## What works today

| Feature | State |
| --- | --- |
| Sending messages to existing connections | Live, after you confirm the run |
| Reply checks that stop later follow-ups | Live |
| Several LinkedIn profiles, each with its own Chrome data and run history | Live |
| Pause, resume, stop, and recovery after a restart | Live |
| Daily limits, working hours, delays and cooldowns | Live |
| Leads from links, pasted lists, CSV, and visible search pages | Live |
| Reports and CSV export | Live |
| Sending connection requests | **Dry run only.** Live sending is blocked in the code |

## How a run stays safe

- A run uses a frozen copy of the campaign, so later edits cannot change it halfway.
- Each lead moves through fixed states that are saved to disk.
- Before sending, it checks the recipient and the exact draft. After sending, it looks for proof.
- If the result is unclear, it stops and asks for review. It does not try again.

![The safety limits page, with a daily cap and a limit for each kind of action](docs/images/safety-limits.png)

## How it is built

```text
React app (campaigns, leads, reports)
  -> local Node.js controller on 127.0.0.1
    -> one Chrome window and data folder per profile
      -> LinkedIn, through the Chrome DevTools Protocol
```

TypeScript, React, Vite, Node.js and Vitest. There is no hosted server. Campaigns, run history and browser sessions stay on your computer. The sign-in screen only separates workspaces on that computer and is not real security.

## Run it locally

You need Node.js and Google Chrome.

```sh
npm install
npm run dev
```

Open `http://127.0.0.1:5173`. This also starts the local controller.

## Tests

```sh
npm test
npm run build
```

The tests cover run states, safety limits, message sending, reply detection, storage and reports. They do not contact LinkedIn. LinkedIn changes its pages often, so expect the live steps to need updates.
