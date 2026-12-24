# An audio walking tour that works offline

**Samuel Salcedo** · [ssalcedodaw@gmail.com](mailto:ssalcedodaw@gmail.com) · [linkedin.com/in/samuel-salcedo](https://www.linkedin.com/in/samuel-salcedo)

A personal project: walking tours with the voice of a real local guide. The first tour is in Mdina, Malta, in Spanish and English. Behind the app there is a recording bot, a publishing pipeline, usage metrics and an AI question assistant.

<p>
<img src="images/screen-1.svg" width="170" alt="Welcome screen, sample route">
<img src="images/screen-2.svg" width="170" alt="Listening screen, sample route">
<img src="images/screen-3.svg" width="170" alt="Map screen, sample route">
<img src="images/screen-4.svg" width="170" alt="Sample photo missions">
</p>

*Simplified redraws of real screens, with a sample route: the stops and photo missions are invented. Text translated from Spanish.*

## What works today

- A PWA that downloads the whole tour and works offline, with a map, photo missions and a memory video made on the phone.
- A Telegram bot where the guide records and approves each piece. Takes are transcribed locally and compared with the script.
- Publishing with versions that never change, and instant rollback.
- Anonymous usage metrics, a nightly report and a Grafana dashboard.
- CI/CD with a test environment. 300+ backend tests on a real database.
- A RAG assistant that answers only from the guide's script, and says "I don't know" otherwise. It uses a bank of answers checked in advance by the guide in the bot.
- A small model fine-tuned with LoRA: from 39 to 53 correct answers out of 64 test questions.

<img src="images/chart-accuracy.svg" width="420" alt="Correct answers by setup">

There are no public users yet; pilots come next.

## Prototype and plans

- Prototype: the tour in more languages.
- Planned: more guides and tours.

## Diagram

<img src="architecture.svg" width="420" alt="How the pieces fit together">

## Three decisions

1. **Offline first, with versions that never change.** Signal is weak in the old town, and nobody loses the tour in the middle of a walk.
2. **Photos never leave the phone.** The server never stores images of people.
3. **Our own usage metrics, with no personal data.** No IP addresses and no third-party analytics.

## Stack, by family

- **Software:** React, TypeScript, service worker, IndexedDB, WebCodecs · Python, FastAPI, SQLAlchemy, PostgreSQL, aiogram · Docker, CI/CD.
- **AI:** RAG with hybrid search and re-ranking, small local models, LoRA, test sets.
- **Data:** app events with consent, SQL, Grafana, a Monte Carlo price simulation.
- **UX:** simulated users, Nielsen's heuristics, 7:1 text contrast.

## My role

I chose what to build and how the pieces fit. AI agents drafted the tasks and wrote the code. I reviewed it, tested it and approved it.

## Demo

**Demo on request.** The code is private.

---

The overview page uses the Atkinson Hyperlegible Next and Fraunces fonts (SIL Open Font License).

© 2026. All rights reserved.
