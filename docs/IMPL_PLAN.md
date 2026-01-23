# Implementation Plan

## Overview
This plan outlines how to recreate the marketing site for Ulim using SvelteKit, Tailwind v4, and shadcn-svelte, with layout and content structure based on `reference/audiobookify-website-mockup-1` and dark mode palette inspired by `reference/audiobookify-website-mockup-2`.

## Plan
- Audit reference mockups and extract system tokens (colors, type scale, spacing, radii, shadows, motion) into CSS variables and Tailwind utilities; decide light/dark theme mapping.
- Set global foundations: fonts, base styles, layout containers, scroll behavior, section spacing helpers, and shared UI primitives (buttons, badges, cards).
- Implement core page sections in Svelte components following mockup-1 layout (Header, Hero, Voice/Audio demo, How It Works, Reader Showcase, Features, Pricing, Testimonials, FAQ, Final CTA, Footer).
- Add interactions/functionalities: sticky header on scroll, audio demo playback/progress mock, FAQ accordion, pricing highlight state, animated UI accents.
- Apply dark mode theme using mockup-2 palette; validate contrast and visual parity across sections.
- Wire navigation, a11y, and responsiveness; ensure mobile layouts and animations are polished.
- QA and cleanup: cross-browser check, performance pass, linting/typecheck, and visual review.
