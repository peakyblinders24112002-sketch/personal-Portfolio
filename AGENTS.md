# AGENTS — Portfolio Architecture Guide

## Project Type
Single-page cinematic portfolio built on TanStack Start (SSR React). All content lives on the root route (`/`).

## Key Directories

```
src/
  routes/
    __root.tsx          # Shell document (fonts, meta, body styles)
    index.tsx           # Main portfolio page — assembles all sections lazily
  components/
    AmbientBackground   # Canvas 2D particle + fog + grid animation loop
    IntroSequence       # GSAP curtain reveal intro (runs once on mount)
    Navigation          # Fixed nav with scroll progress bar
    HeroSection         # Full-viewport hero with parallax portrait
    ProjectsSection     # 4 project cards with 3D tilt hover
    SkillsSection       # Animated skill bars + tools grid
    AboutSection        # About text + certificates list
    CTASection          # Full-width call-to-action
    ContactSection      # Contact info + email form
  lib/
    utils.ts            # Tailwind class merge utilities
    useIsClient.ts      # SSR guard hook
  styles.css            # Design system: CSS vars, animations, component classes
```

## Design System

All design tokens are CSS custom properties in `src/styles.css`:
- Color palette: `--void`, `--deep`, `--surface`, `--amber`, `--gold-bright`, etc.
- Typography: `--font-display` (Syne), `--font-body` (Space Grotesk), `--font-mono` (DM Mono)
- Reusable CSS classes: `.btn-primary`, `.btn-secondary`, `.cinematic-panel`, `.display-xl`, etc.

## SSR Considerations

All client-only components (canvas, mouse events, GSAP) are wrapped in React `lazy()` + `Suspense`. The `AmbientBackground` canvas uses `useEffect` to initialize only on client.

## Animation Architecture

- **GSAP** handles sequential timelines (intro sequence, section reveals via ScrollTrigger)
- **Canvas 2D** drives the continuous ambient environment (particles, fog, grid, light sweeps)
- **CSS animations** handle floating elements (`.float-slow`, `.pulse-glow`, `.orbit-ring`)
- **React state + inline transforms** drive mouse parallax

## Content Updates

All portfolio content (projects, skills, certificates, contact info) is hardcoded in their respective component files. To update:
- Projects: `src/components/ProjectsSection.tsx` — `projects` array
- Skills: `src/components/SkillsSection.tsx` — `skillCategories` and `tools` arrays
- Certificates: `src/components/AboutSection.tsx` — `certificates` array
- Contact info: `src/components/ContactSection.tsx`
