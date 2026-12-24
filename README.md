<p align="center"><img src="images/banner.webp" alt="CASEFORGE AI: a glowing glass brain in a dark control room" width="100%"></p>

# CASEFORGE AI

The production system behind [THE CASE 2D](https://www.youtube.com/@thecase.2d), a channel of evidence-led business documentaries told in original 2D animation.

This page describes the project. The source code is private.

## What it does

CASEFORGE AI takes a business story from the news to a finished film, and refuses the ones it cannot prove.

```mermaid
flowchart TD
    A[News and public records] --> B{Topic gate}
    B -- too little evidence --> A
    B --> C[Research file]
    C --> D[Script]
    D --> E[Narration]
    E --> F[2D animation]
    F --> G{Quality gate}
    G -- not good enough --> D
    G --> H[YouTube]
    G --> I[Instagram]
    G --> J[Website article]
```

## How it is built to be trusted

- **Evidence first.** Every factual line of a script rests on a statement from a page that was actually read. A figure that is not in the evidence cannot be spoken.
- **Three gates.** A topic is graded before work begins, a film before it can go out, and an article before it is published. Topics and films need 90 out of 100. An article needs 95, given by two readers that did not write it. One serious fault blocks the work whatever its average.
- **Published means confirmed.** A film counts as published only after the platform itself says so.
- **Original pictures.** Characters, places and motion are drawn for the channel. Well-known people appear as original, stylised drawings; everybody else is invented anew for each film, and no two films share the same places, colours or line.
- **Nothing is made up.** What was not measured is shown as unknown. Search volumes, click prices and earnings are never guessed.
- **It looks after itself.** A caretaker finds work that stopped, tries again a limited number of times, takes another way, and asks a person only for what no program may do.
- **Honest labels.** Narration uses a synthetic voice, and the films say so.

## How an article is made

```mermaid
flowchart LR
    A[Finished film and its evidence] --> B[Questions readers ask]
    B --> C[Plan]
    C --> D[Sections, saved one by one]
    D --> E[Checks of facts and wording]
    E --> F{Two independent readers}
    F -- below 95 --> D
    F --> G[Published, then read back from the website]
```

Only a long film gets an article. A Short never does. A story whose evidence is too thin gets none.

## The five subjects

| | |
|---|---|
| <img src="images/power.webp" width="320" alt="A 2D animated man in a courtroom"> | **Corporate investigations and scandals** |
| <img src="images/empires.webp" width="320" alt="A 2D animated executive in front of a city at dusk"> | **Business empires and strategic battles** |
| <img src="images/tech.webp" width="320" alt="A 2D animated engineer in a data centre"> | **Technology, power and infrastructure** |
| <img src="images/money.webp" width="320" alt="A 2D animated trader in front of market screens"> | **Money systems and economic shocks** |
| <img src="images/simulation.webp" width="320" alt="A 2D animated analyst in front of a network map"> | **Business simulations and what-if stories** |

## Built with

Python, FastAPI, SQLAlchemy and SQLite for the engine. Plain JavaScript and Three.js for the control app. FFmpeg for finishing. Publishing uses only the official YouTube, Instagram and Blogger interfaces.

## Where it stands

Films go out on YouTube and Instagram. The website and its standing pages are open, and the first articles are being written. The system runs on one computer, without paid services.

## See the work

- YouTube: [@thecase.2d](https://www.youtube.com/@thecase.2d)
- Instagram: [@thecase.2d](https://www.instagram.com/thecase.2d)
- Website: [thecase2d.blogspot.com](https://thecase2d.blogspot.com)

## Rights

© 2026 THE CASE 2D. All rights reserved. The text and artwork on this page may not be reused without permission. No licence to the software is granted.
