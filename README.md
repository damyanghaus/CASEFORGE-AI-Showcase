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
- **Two gates.** A topic is graded before work begins and a film is graded before it can go out. Both need 90 out of 100, and one critical fault blocks a film whatever its average.
- **Published means confirmed.** A film counts as published only after the platform itself says so.
- **Original pictures.** Characters, places and motion are drawn for the channel. They are representative and are not likenesses of real people.
- **Honest labels.** Narration uses a synthetic voice, and the films say so.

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

## See the work

- YouTube: [@thecase.2d](https://www.youtube.com/@thecase.2d)
- Instagram: [@thecase.2d](https://www.instagram.com/thecase.2d)
- Website: [thecase2d.blogspot.com](https://thecase2d.blogspot.com)

## Rights

© 2026 THE CASE 2D. All rights reserved. The text and artwork on this page may not be reused without permission. No licence to the software is granted.
