---
title: "The App Lives on My Laptop. My Data Doesn't Always."
date: 2026-12-02
tags: ["AI", "AI agents", "privacy", "local-first"]
category: professional
---

![Local dashboard for preparing a Spanish non-resident tax filing, shown with demo data and blurred amounts](/img/2026-12-02-the-app-lives-on-my-laptop-1.png)

I built a small app to prepare my Spanish non-resident tax filing. No login, no server, no deployment. The database is a single SQLite file on my laptop. I didn't want to spin up another service just to keep track of my own numbers.

I started with a Google Sheet. It worked fine until I checked it against actual paperwork—receipts, tax settlements, bank certificates. I found typos, misclassified expenses, and an interest table showing projections instead of what was actually paid. Repeating that audit every year was the kind of chore that makes you think: this should be automated.

So I built it with Next.js and SQLite. The first real architectural decision wasn't the framework—it was where the data would live.

I like to picture it as that folder in the closet where you keep important papers. Nobody else needs a copy for me to look things up. Until I need someone to help me sort through it.

I built the app with an AI agent. To parse a few documents, I fed it PDFs full of sensitive data. I knew that information would pass through a remote model, and I did it anyway because I didn't want to transcribe the numbers by hand.

That's the question I haven't been able to shake since: am I choosing what to share, or am I just handing over more because I'm lazy?

Even when you read a PDF from top to bottom, a document carries far more metadata and context than the single figure you're looking for. There is a big difference between deciding to share a file and knowing everything you are giving away.

I haven't stopped using agents, and I won't pretend I uploaded those PDFs by accident—I wanted them to save me work. Keeping the database on my laptop still makes sense to me. The hard part is remembering that every time I pull a sheet out of the folder to ask an agent for help, I'm making a new privacy decision. And that one is way too easy to repeat without thinking.

(Personal project, not tax advice—consult a professional before filing. Personal views, not my employer's. I've been wrong before; don't hesitate to tell me I'm wrong again.)
