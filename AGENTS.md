# AGENTS.md

## Project context
- Ulim is a premium app for turning EPUB/PDF ebooks into audiobooks using high-quality TTS voices.
- The marketing site should highlight the combined reader + audiobook experience (import, choose voice, listen anywhere).
- Primary design reference: `reference/audiobookify-website-mockup-1` (layout, copy cadence, light theme).
- Dark mode color reference: `reference/audiobookify-website-mockup-2` (palette and dark UI treatment).

## Design reference notes
- Layout from mockup 1: header, hero with device mockup, voice demo/player, 3-step "How it works", reader showcase, features grid, pricing (3 tiers with center highlight), testimonials, FAQ accordion, final CTA, footer.
- Typography from mockup 1: Fraunces for headings, Manrope for body; serif headlines with warm editorial tone.
- Light palette from mockup 1 (Tailwind tokens): ink (#0F172A, #1E293B), paper (#FDFBF7, #F7F5F0, #EFECE5), clay accent (#BC5636, #A6482B).
- Dark palette from mockup 2: ink 950 #050608, ink 900 #0b0d14, ink 800 #151926, ink 700 #23293b, ink 400 #94a3b8; paper 50 #faf9f6, paper 100 #f5f2eb, paper 200 #e6e0d2; accent #d97706 (hover #b45309, light #fcd34d).
- Motion/texture cues: subtle fade/slide-in, soft glow gradients, optional noise overlay, rounded 2xl/3xl cards, glassy panels, gentle shadows.

## Commit messages
- Prefix the subject with one of: `feat: `, `fix: `, `misc: `, `docs: `.
- Keep the subject short, specific, and descriptive.
- Include a brief commit body with bullet points describing the key changes.

Example:

```
feat: add landing hero section

- create hero layout and typography styles
- add CTA button styles
- wire up base spacing tokens
```
