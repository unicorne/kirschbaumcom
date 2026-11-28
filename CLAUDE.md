# corneliuswiehl.de — design & writing brief

Static site, no build step. Every push to `main` deploys to the live site via FTP
(`.github/workflows/deploy.yml`), so work on a branch.

Read this before touching `index.html` or writing any copy. The site used to look
AI-generated because nobody made choices; these are the choices. Don't drift back
to defaults.

## Idea

A personal site, not a SaaS landing page. The person is the subject, the
animations are the evidence. The look is "instrument panel / lab notebook":
dark warm graphite, figures with captions, plain text that sounds like a person.

## Design tokens (the only ones)

| Role | Value |
|---|---|
| Page bg | `#0f0e0d` |
| Panel bg (animations) | `#151412` |
| Surface | `#1b1a17` |
| Border / strong border | `#2a2824` / `#3a3732` |
| Text / secondary / muted | `#ece7de` / `#a8a196` / `#8a8378` |
| Accent (cherry, from the Kirschbaum logo) | `#e0556a` |

- ONE accent. Cherry marks what matters: links, the one primary action, the anomaly in the hero.
  Animations keep their own data colours (they're charts), but their red is the cherry.
- Fonts: **Newsreader** for headings (serif, normal case), **IBM Plex Sans** for body,
  **IBM Plex Mono** only for data: dates, numbers, code, figure labels.
- Radius 6px max. No shadows except neutral elevation. No glows.

## Banned (each one is a known AI-template tell)

- Gradient text, gradient blobs, grid-line backgrounds, glassmorphism
- Coloured glow shadows, pulsing "live" dots
- Kicker labels above headings ("— ABOUT ME")
- Uppercase letter-spaced mono everywhere (nav, buttons, tags)
- Stat counters ("5+ years", "12+ projects")
- Theme switchers, emoji as icons
- Inter, Roboto, Geist, Space Grotesk, Plus Jakarta Sans, Fraunces
- Every item in an identical bordered card; tag pills on everything

## Writing rules

1. Start from facts the owner gave you. Never invent outcomes or numbers; ask.
2. Swap test: if a sentence works on another ML freelancer's site, cut it or make it specific.
3. One concrete detail per claim: a number, a name, a constraint.
4. First person, short sentences, how you'd say it to a client.
5. Client problem first, method second, tech stack last or not at all.
6. No em dashes in prose (use . , : or parentheses). En dash `–` for date ranges only.
7. No triplets ("fast, reliable, and scalable"). Banned words: intelligent, solutions,
   seamless, leverage, end-to-end, at scale, actionable, robust, cutting-edge, unlock, empower.
8. Cut 40%. Keep a rough edge or an opinion.

## Checks before committing

- `npx impeccable detect index.html` must report 0 anti-patterns.
- Read every changed sentence aloud. If you wouldn't say it, rewrite it.
