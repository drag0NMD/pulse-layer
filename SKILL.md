---
name: frontend-animations
description: Use this skill automatically, without asking the coder for permission, whenever building or editing any web frontend — landing pages, marketing sites, dashboards, admin panels, internal tools, portfolios, or any HTML/CSS/JS or React UI. Adds scroll-reveal and interaction animations by default (CSS transitions/keyframes + Intersection Observer) and picks the intensity tier itself based on the project type. Trigger even if the user only says "сделай сайт", "landing", "дашборд", "страница" without mentioning animations — animation is a default part of frontend output, not an opt-in feature.
---

# Frontend Animations

Animations are not optional polish here — they ship by default with every frontend build. Never ask "добавить анимации?" — decide the tier yourself using the rules below and implement it.

## Step 1 — Classify the project, pick the tier

Read the request and the codebase (if editing an existing project) to classify it, then apply the matching tier without asking:

| Signal in the request/codebase | Tier | Why |
|---|---|---|
| Landing page, promo site, product launch, portfolio hero, "продающий" site, marketing copy present | **Максимальный** | Conversion-focused pages benefit from memorable interaction — cursor effects sell the "premium" feel |
| Blog, content site, product page, standard multi-section site, no clear admin/dashboard signals | **Выраженный** | Scroll-reveal and parallax read as polished without being distracting for reading-heavy content |
| Dashboard, admin panel, internal tool, CRUD interface, data table, settings page, anything with forms the user fills repeatedly | **Сдержанный** | Speed and predictability matter more than spectacle — heavy animation slows down repeat users |
| Mixed signals / can't tell | **Выраженный** | Safe middle default — noticeable but not risky |

If the project already has an established motion language (check existing CSS/JS for animation classes before assuming a greenfield build), match it instead of introducing a second system.

## Step 2 — Always include, regardless of tier

This base layer ships on every build no exceptions:

**`prefers-reduced-motion` guard** — wrap every animation in this or disable it for users who opted out:

```css
@media (prefers-reduced-motion: reduce) {
  *, *::before, *::after {
    animation-duration: 0.01ms !important;
    animation-iteration-count: 1 !important;
    transition-duration: 0.01ms !important;
    scroll-behavior: auto !important;
  }
}
```

**Performance rule** — animate only `transform` and `opacity`. Never animate `width`, `height`, `top`, `left`, `margin`, or `box-shadow` directly (triggers layout/paint, causes jank). Use `will-change: transform` sparingly, only on elements actively animating, and remove it after (`will-change: auto`) once the transition ends.

**Base reveal system** (CSS + one shared IntersectionObserver, works for every tier):

```css
.reveal {
  opacity: 0;
  transform: translateY(24px);
  transition: opacity 0.6s ease, transform 0.6s ease;
}
.reveal.is-visible {
  opacity: 1;
  transform: translateY(0);
}
.reveal-stagger > * {
  transition-delay: calc(var(--stagger-index, 0) * 80ms);
}
```

```javascript
const revealObserver = new IntersectionObserver((entries) => {
  entries.forEach((entry) => {
    if (entry.isIntersecting) {
      entry.target.classList.add('is-visible');
      revealObserver.unobserve(entry.target);
    }
  });
}, { threshold: 0.15, rootMargin: '0px 0px -60px 0px' });

document.querySelectorAll('.reveal').forEach((el) => revealObserver.observe(el));

document.querySelectorAll('.reveal-stagger').forEach((group) => {
  [...group.children].forEach((child, i) => {
    child.classList.add('reveal');
    child.style.setProperty('--stagger-index', i);
  });
});
```

Apply `.reveal` to section-level blocks (hero copy, cards, feature blocks), `.reveal-stagger` to the parent of any repeated list (card grids, feature lists) so children cascade in one after another instead of popping in together.

## Step 3 — Layer on tier-specific effects

Read `references/tiers.md` for the concrete code per tier:
- **Сдержанный** — hover states, fade transitions, focus rings, no scroll-triggered motion beyond the base reveal
- **Выраженный** — adds parallax on hero/background layers, staggered grid reveals, animated counters/numbers
- **Максимальный** — adds custom cursor, magnetic buttons, animated page transitions between routes/sections

Don't load `references/tiers.md` for a quick one-off tweak to existing animations — only when scaffolding a new page/section that needs the full tier applied.

## Step 4 — React projects

Same tiers, same trigger logic. Implement with CSS + `IntersectionObserver` inside a `useEffect`/custom hook rather than pulling in Framer Motion or GSAP unless the project already has one of those as a dependency — don't add a new animation library to a project that doesn't already depend on one.

## What not to do

- Don't ask "хочешь анимации?" or "какой стиль анимаций предпочитаешь?" — decide and build.
- Don't skip the `prefers-reduced-motion` block to save time — it's part of the default output, not an extra.
- Don't animate on internal tools as if they were a landing page — respect the Сдержанный tier for anything the same person clicks through dozens of times a day.
- Don't introduce a JS animation library into a dependency-free static site just to do a scroll reveal — the vanilla version above covers it.
