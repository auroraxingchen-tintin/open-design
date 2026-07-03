---
name: Aurora Discovery Design System
description: Reusable Claude Design skill package for Aurora Discovery family nature-discovery and travel-education artifacts, with source-backed tokens, fonts, preview cards, UI kit components, and implementation guidance.
user-invocable: true
---

# Aurora Discovery Design System

Use this skill to create or extend artifacts for **Aurora Discovery**, a family nature-discovery and travel-education brand founded in Dali in 2022. The system is built from the preserved brand guideline, uploaded fonts and images, and a captured Western Sichuan Nomad Camp landing-page repository.

The design posture is natural but not rustic, childlike but not childish, premium but not cold, and poetic only when the copy remains grounded in real camp details.

## What's inside

| Path | What it provides |
| --- | --- |
| `DESIGN.md` | Canonical design-system specification: product context, visual atmosphere, color, typography, spacing, layout, components, motion, voice, anti-patterns, and source limitations. |
| `colors_and_type.css` | Reusable CSS package with OKLch color tokens, `@font-face` declarations, type scale, spacing scale, radius tokens, shadow tokens, and utility classes. |
| `README.md` | Human package guide with product overview, package tree, preview manifest, reuse workflow, design highlights, and limitations. |
| `assets/` | Source-backed brand files and representative imagery: Chinese brand guideline markdown, cloud reference, brand color-standard image, Tagong grassland photo, and black-tent camp photo. |
| `fonts/` | Preserved font files: `SIMYOU.TTF` for `YouYuanHeavyCN` (幼圆-粗) and `AuroraSheetSans-Regular.ttf` for English display text. |
| `preview/` | Focused HTML review cards for colors, typography, spacing, buttons, cards, and visible brand assets. Each card links the real `colors_and_type.css` file. |
| `ui_kits/app/` | Applied React UI kit that loads `../../colors_and_type.css`, imports modular component files from `components/`, and mounts a composed camp-booking / parent-update interface. |
| `source_examples/` | Substantive preserved source examples, including the captured Sichuan camp landing page and repository README. |
| `provenance/` | Evidence notes and confidence/limitation records. |
| `context/` | Full source intake and repository snapshot. Treat this as evidence, not as the primary reusable package surface. |

## Source context

This package is source-backed. Do not replace these artifacts with invented prose or tiny placeholder stubs.

- `assets/Aurora品牌设计规范与品牌描述.md` is the main brand guideline source for audience, voice, color intent, typography, imagery, and experience principles.
- `source_examples/landing-sichuancamp-index.html` preserves the original Western Sichuan Nomad Camp landing-page implementation captured from `auroraxingchen-tintin/Sichuancamp5Days`.
- `context/github/auroraxingchen-tintin-Sichuancamp5Days/files/repo/` preserves the broader repository snapshot for deeper source inspection.
- `fonts/SIMYOU.TTF` and `fonts/AuroraSheetSans-Regular.ttf` are real package fonts used by `colors_and_type.css`.
- `assets/auroradiscovery-标准色.png`, `assets/Image-2.png`, `assets/tagong-grassland-00001.jpg`, and `assets/black-tent-camp-00001.jpg` are visible brand/image references outside `context/`.

If a future audit reports missing runtime or build assets, copy representative originals byte-for-byte from the captured source snapshot into root-level package folders such as `build/`, then update `preview/brand-assets.html` and `README.md` to visibly reference them. Do not satisfy asset findings with prose only.

## When to use this skill

Use this skill when the artifact belongs to Aurora Discovery or a directly adjacent camp/travel-education surface:

- Responsive camp landing pages with immersive nature-first storytelling.
- Social posters, parent handbooks, wayfinding cards, or camp task cards.
- Booking, itinerary, pricing, parent-update, or teacher-communication app screens.
- Extensions of the Western Sichuan Nomad Camp page or new destination pages under the same brand.
- Design-system package maintenance, audits, previews, or reusable UI-kit work for this package.

Do not use this system for generic outdoor-adventure, kindergarten, luxury travel, or AI-product visuals. Those directions conflict with the source brand.

## How to use

1. Read `DESIGN.md` first. It is the source of truth for visual principles, component rules, motion, copy voice, and known limitations.
2. Link `colors_and_type.css` before project-specific CSS. Keep the relative font paths intact so `YouYuanHeavyCN` and `AuroraSheetSans` load.
3. Start from source-backed package surfaces: `preview/*.html` for token/component review, `ui_kits/app/` for React product UI, and `source_examples/` for original landing-page structure.
4. Preserve real evidence outside `context/` when adding package materials. Representative originals belong in `assets/`, `source_examples/`, `fonts/`, `build/`, or another reusable root package folder.
5. For UI-kit work, keep `ui_kits/app/index.html` loading `../../colors_and_type.css`, loading modular files from `ui_kits/app/components/`, and mounting the composed `App` interface.
6. For README or skill edits, keep the file tree, preview manifest, and reuse guidance synchronized with the actual package structure.
7. Before shipping, run the package audit with warnings treated as failures:

   ```bash
   "$OD_NODE_BIN" "$OD_BIN" tools connectors design-system-package-audit --path . --fail-on-warnings
   ```

8. Treat every audit warning as blocking. Fix the real package artifacts instead of suppressing the audit, deleting evidence, or rewriting only explanatory prose.

## Design system highlights

- **Brand promise:** "把最好的教育，放进最美的自然里" and "把世界慢慢翻给孩子看." Use poetic phrasing only when paired with concrete destination, itinerary, pricing, or activity details.
- **Color:** OKLch palette anchored by `--deep-green`, `--grass`, `--brick`, `--sun`, `--surface`, `--ink`, and `--muted`. Avoid default indigo/violet gradients and generic beige nature palettes.
- **Typography:** `YouYuanHeavyCN` (幼圆-粗) for Chinese display/body moments, `AuroraSheetSans` for English display, and readable system fallbacks for longer English copy.
- **Layout:** Photo-led, breathable, 8px-grid spacing, `8px` default radius, `999px` pills, structured itinerary/pricing modules, and one decisive flourish per screen.
- **Motion:** Gentle drift, fade, and scroll-linked parallax. Hero transitions should feel like mountain, cloud, mist, and grassland layers moving naturally; respect reduced-motion preferences.
- **Components:** Primary deep-green pills, transparent secondary pills, numbered day/module cards, structured pricing/rules tables, and product-specific booking/itinerary/parent-update modules.
- **Voice:** Gentle but decisive, romantic but specific, premium without gloss, child-centered without cutesy language. Avoid empty education claims, "甩娃", "爆款", "全网最低", and invented performance metrics.

## Package quality checklist

- [ ] `DESIGN.md`, `README.md`, `SKILL.md`, `colors_and_type.css`, `preview/`, `ui_kits/`, `source_examples/`, `assets/`, and `fonts/` describe the same package structure.
- [ ] Preview cards visibly load real package tokens/assets instead of screenshots of missing files.
- [ ] UI kit loads modular component files and mounts a composed interface.
- [ ] Source examples are substantive captured originals, not name-only stubs.
- [ ] Brand and build/runtime assets requested by audit findings are preserved outside `context/`.
- [ ] No default indigo accents, emoji feature icons, left-border AI cards, invented metrics, or filler copy.
- [ ] Package audit passes with `--fail-on-warnings`.

## Provenance

Formalized by Open Design from candidate b6590d21-c7ff-4f74-941b-890671f08ce8.
