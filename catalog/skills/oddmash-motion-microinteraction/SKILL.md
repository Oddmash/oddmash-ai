---
name: oddmash-motion-microinteraction
description: Design hover, press, focus, selection, toggle, tab, accordion and small interface microinteractions that communicate immediate feedback.
---

# Control microinteractions

Use [motion design](../oddmash-motion-design/SKILL.md) to name the user's action, response and committed state.

- Only animate a control that the user actually needs. Map relevant states before animating: default, hover, focus-visible, pressed, selected, disabled, pending and error. Keep focus and semantic state immediate; never rely only on motion or color.
- Use short explicit transitions, usually 100 to 180 ms, for color, border, opacity or an inner visual transform. Prefer 1 to 3 px press travel and subtle indicator movement. Do not animate the control's hit target.
- For tabs and segmented controls, move or blend the active indicator while the new panel becomes usable immediately; keep selected semantics, keyboard navigation, focus and copy targets consistent with the actual panel. Preserve layout while content changes.
- For recognizable standalone destination icons or prominent navigation affordances, prefer a legible muted neutral at rest and the destination's actual brand color (or theme-appropriate monochrome) on hover, focus-visible and press. Preserve a distinct focus ring and pressed response; color alone must not communicate the action or state.
- When the product calls for expressive hover motion, use a restrained scale response on the inner icon or visual only. A slow, gentle pulse between approximately 1.02 and 1.07 scale may repeat while a fine pointer remains over that action; stop on pointer exit, press, disable or loss of visibility and settle smoothly. Keep the hit target and surrounding layout fixed. Do not pulse every control, text block, whole card or keyboard-focused control. Do not start this loop on load, touch or reduced-motion settings; preserve the color and focus feedback without movement. Avoid hover-only information.
- Test keyboard and pointer interactions, rapid toggles, interruption, focus ring contrast, accessible state and static no-motion feedback. Use the actual component states instead of adding motion to every surface.

## Verify the transition and preview handoff

- In the rendered browser, observe before, during, and after the action. Use a short recording, sampled frames, or a deterministic browser assertion that observes a rendered intermediate state. Check both directions, interruption or rapid repeat where relevant, and immediate semantic state and focus independently. Compare the reduced-motion result and, where relevant, confirm that the indicator and focus stay visible in forced colors. Do not mandate an animation when the intended feedback is immediate or motion is reduced.
- An animated toggle passes if normal motion shows a visible transition while native checked state changes immediately, then settles after rapid reversal. It fails if a duration is declared but the checkmark pops in at the end, focus disappears, or the semantic state waits for animation. Endpoint assertions alone miss all three failures.
- For an autoplaying interactive preview, verify it separately from the direct guide example. Exercise the first click, tap, and keyboard action while playback is active: the real control must receive the action once without replacing its focus or requiring a second attempt. Mere hover is not proof of handoff. Verify the intended resume behavior after leaving, and verify that it does not resume while focus remains in the preview or a preview-owned overlay is open, including an overlay rendered outside the preview DOM. Preserve explicit pause and reduced-motion preferences. A preview fails if its replay layer intercepts the first action, or if leaving toward an open popup restarts playback and resets the user's selection.
- Record observed frames and handoff results by surface. Use [accessibility evidence](../oddmash-accessibility/SKILL.md#rendered-hit-targets) for hit testing and to distinguish browser, CI, and deployment evidence.
