---
name: oddmash-ui-docs-and-demos
description: Design, audit, or improve the Oddmash UI documentation site, component gallery, live examples, playground, and motion demos. Use for Oddmash UI tasks about Try it overlays, demo autoplay and input ownership, preview and code tabs, in-page navigation, empty or loading examples, or browser-based comparisons with UI Moments and design-system docs. Use oddmash-ui-development for package behavior, tokens, exports, and release work.
---

# Oddmash UI docs and demos

Read the product agreements and inspect the current public or local rendered site and the code that actually produced it. Keep a diagnosis-only request read-only. For implementation, group requested changes by interaction family and reuse the smallest contract that holds across them. Read [the gallery and guide patterns](references/patterns.md) before auditing or implementing a batch. Use [Oddmash UI development](../oddmash-ui-development/SKILL.md) for any verified package-level change.

## Give each surface one job

- Make the gallery browseable and immediately operable. Use [UI Moments](https://guanmo-ai.github.io/ui-moments/) as the reference for visual hierarchy, compact stages, and cause-and-effect cues. Compare rendered density, first obvious action, and detail discovery at equivalent viewport and scroll positions. Do not copy its branding, import demos, or assume every control belongs in our layout.
- Make the component guide answer what the component does, when to use it, how to try it, and how to adopt it. Keep the representative live example near the matching copyable code. Make API and accessibility details discoverable and keep stable section destinations.
- Let the static reference explain public contracts and let the package own behavior. Verify the same issue in the guide or an isolated public export before treating a gallery defect as a package regression.

## Keep the visible control in charge

- Use the same mounted control for interaction and any compatible demonstration. Deliver the first eligible click, tap, drag or key action directly. Do not hide a live control with opacity, substitute an inert lookalike, or require a card-wide Try it overlay. Do not remove real component triggers while removing the intermediate gate.
- Let genuine input own state ahead of playback. When interactive previews auto-resume, wait for the relevant gesture, focus or popup ownership to end. Do not overwrite a deliberate selection, typed value, or first touch commit on release. Prefer a brief marked walkthrough or a manual restart when an idle loop would misrepresent or erase real input. Hover alone must not hide the demo or interrupt unrelated playback.
- Where passive motion teaches something, keep the card's pause control accessible and visually secondary. Avoid motion chrome on genuinely static examples. Suspend nonessential playback offscreen and respect reduced motion without disabling the live interaction.
- Show what caused a response. Render a decorative pointer or comparable action cue for a hover or drag walkthrough, clearly separate it from the real pointer, and relinquish it during direct interaction. Never synthesize clicks, steal focus, open real modals, or emit announcements merely to run autoplay.

## Verify the experience

- Record before and after or baseline and candidate observations. Use a built browser at representative desktop and 320 px widths, light and dark, and reduced motion. Check each changed interaction family with the applicable pointer, touch and keyboard paths. Preserve localized control names and report which locales and browsers were actually tested.
- Verify first input delivery, state retention, scene changes, focus, pause and resume, dismissal, and valid destinations where applicable. In preview and code Tabs, verify switching back restores the live example state. Check primary controls and detail links separately.
- Separate visual findings from functional checks and record the tested revision or URL. Do not claim all cards, all browsers, or production when only representative examples, CI, or a local build were checked.
