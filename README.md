# Taha Ghula

I'm a full-stack and AI engineer finishing my Computer Science degree at Taylor's University in Malaysia. I work mostly in TypeScript and Python, with React, Node.js and PostgreSQL.

**[Tour my portfolio](https://tahaghula.github.io/)** · [Browse all projects](https://tahaghula.github.io/everything.html) · [CV (PDF)](https://tahaghula.github.io/content/slots/cv.pdf) · [LinkedIn](https://www.linkedin.com/in/taha-ghula/)

## Try a project

**[Beat the Planner](https://tahaghula.github.io/beat-the-planner/)** — Can you pick a better index than PostgreSQL? The game runs PostgreSQL in your browser. Pick an index, compare page reads and open the query plan to see why it won or lost. [Code](https://github.com/tahaghula/beat-the-planner) · [How I measured it](https://github.com/tahaghula/beat-the-planner/blob/main/docs/how-it-was-measured.md)

**[Sold Twice](https://tahaghula.github.io/sold-twice/)** — Two buyers want the last ticket. Choose the order of their actions and see when a double booking becomes possible. The game simulates the database in JavaScript. The tests compare all 280 possible sequences with PostgreSQL. [Code](https://github.com/tahaghula/sold-twice) · [How I checked the simulation](https://github.com/tahaghula/sold-twice/blob/main/docs/how-it-was-measured.md)

**[Exactly what you said](https://tahaghula.github.io/exactly-what-you-said/)** — Write five rules for a shop's AI help desk, then read what two real models did with those words. I recorded 600 conversations to compare the wordings. A small program, not another model, decides which ones went right. [Code](https://github.com/tahaghula/exactly-what-you-said) · [How I measured it](https://github.com/tahaghula/exactly-what-you-said/blob/main/docs/how-it-was-measured.md)

## AI and data

- **[One Yes](https://github.com/tahaghula/one-yes)** asks for approval before issuing a refund. I built it with LangGraph and again without it. [The crash test](https://github.com/tahaghula/one-yes#what-i-found) interrupted the same scenario at 164 points and checked that only the approved refund was paid, once.
- **[Activity recognition](https://github.com/tahaghula/activity-recognition)** uses phone sensor readings to identify movement. I held nine people out of training. The model classified 2,799 of their 2,947 readings correctly. [Why the split matters](https://github.com/tahaghula/activity-recognition/blob/main/docs/how-it-was-measured.md)
- **[Hold My Push](https://github.com/tahaghula/hold-my-push)** asks for a decision before a coding agent runs certain commands. It caught 149 of 150 risky commands on the [first test](https://github.com/tahaghula/hold-my-push/blob/main/docs/how-it-was-measured.md). 1,000+ npm downloads. [Try the demo](https://tahaghula.github.io/hold-my-push/) · [What the test missed](https://github.com/tahaghula/hold-my-push/blob/main/docs/lessons.md)
- **[Cited CV](https://github.com/tahaghula/cited-cv)** builds a CV from Markdown and checks that each claim has supporting evidence. The tests read the exported PDF back on Linux, macOS and Windows. I haven't tested it in an employer's screening system.

## Current work

- An Arabic and English tutoring marketplace for Oman, for web and mobile. It's still in development.
- A personal assistant that asks me to approve specific actions. I'm testing where those rules fall short.
- A software development internship at [ElectraGlobe](https://electraglobe.com), working on its website, CableHero and Drox.
