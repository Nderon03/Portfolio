# Nderon Beqiri | Portfolio

My personal portfolio site: a single page that shows my work as a Computer Science graduate (BSc (Hons), University of Nottingham) and software developer.

## What's on the page

| Section | What it shows |
|---|---|
| **Hero** | Intro, links to my CV, GitHub and LinkedIn, and headline stats |
| **01 Matchday** | My main project: a cross-platform football organisation and stats app (Expo, React Native, TypeScript, Supabase, Stripe), with a walkthrough video and a link to [matchdayapp.org](https://matchdayapp.org/) |
| **02 About** | A short bio, quick facts, and skills (languages, frameworks and tools, practices) |
| **03 Projects** | Connect 4 with a Minimax AI, Snake, an OpenGL scene and a PHP/MySQL movie database, each with a demo video or screenshot. Below them are my coursework reports and papers (constraint solving, hyper-heuristics, machine learning, security, databases, AI ethics), each linking to the PDF. Four show at first; a button reveals the rest |
| **04 Experience** | Matchday, CiiSec, degree and A-levels |
| **Contact** | Email (with a copy button), LinkedIn and GitHub |

There is also a separate **[Matchday case study](https://nderon-beqiri-portfolio.netlify.app/matchday/)** page (`matchday/index.html`): the problem, how it's built, three hard problems (team balancing, payments, data privacy), testing, and what's next.

## How it's built

Plain HTML, CSS and JavaScript, with no framework or build step.

- `index.html`: all page content, plus Open Graph and Twitter tags so shared links show a preview card (`assets/og-image.png`)
- `style.css`: every colour, font and radius is a variable in `:root`. Layout is CSS grid and adapts down to a 375px phone without sideways scrolling
- `script.js`: sticky nav and mobile menu, scroll-progress bar, reveal-on-scroll, current-section highlighting, cursor spotlight on the background grid, and demo videos that play while on screen and pause when off it
- `assets/`: demo videos, screenshots, CV and report PDFs
- `assets/fonts/`: Inter, trimmed to the characters the site uses (SIL Open Font License, see `OFL.txt`)

Motion respects `prefers-reduced-motion`, and keyboard focus is always visible.

## Running locally

Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server
```

## Links

- [LinkedIn](https://www.linkedin.com/in/nderon-beqiri-362b8831a/)
- [GitHub](https://github.com/Nderon03)

## License

This portfolio is for personal use and presentation. All code and assets are owned by Nderon Beqiri.
