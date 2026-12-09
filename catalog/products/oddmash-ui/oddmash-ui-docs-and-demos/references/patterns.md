# Gallery and guide patterns

Use these patterns to classify every changed example. Select the simplest demonstration that explains native behavior before adding motion.

| Family | Representative treatment | Acceptance evidence |
| --- | --- | --- |
| Button, choices, Toggle Group and Switch | Give the real control a clear target and immediate feedback. Show the ordinary Switch track and thumb first. Teach any expressive Fold treatment as a named variant, not the default. | The first label or control activation changes exactly one intended value. On and off are distinguishable without relying only on color. The state does not reset when moving away or reading the code. |
| Text inputs, Select, Slider and date controls | Keep a real field, handle, list, or calendar in the stage. Explain supported gestures only where the control needs a cue. Preserve a live popup and any entry while owned by the user. | Typing and dragging update the same live control. Check popup focus or dismissal, label hit target, and long or localized values at narrow widths. |
| Tabs and previews with code | Use the product Tabs for same-context Preview and Code panels when the panels are alternatives. Keep the preview mounted or preserve the relevant state outside the panel. Keep route links, same-page anchors and gallery filters semantically distinct. Keep the snippet and live example in sync. | Change a live value or selected example tab, switch to Code and back, and verify the value, focus behavior, and relevant keyboard navigation. |
| Tooltip and hover cues | Show a decorative pointer moving to the trigger, dwelling, and leaving. Show the same cause and effect with a real hover or keyboard focus. Use a static hint for reduced motion. Keep essential information available without hover. | Observe entry, dwell and exit with no simulated click. Test user hover, focus and Escape with the real trigger, and check that touch is not advertised as hover. |
| Dialog, sheets, popover and transient feedback | Show the actual named trigger first. A decorative illustration may show a result only if it is clearly presentation, not an operable overlay. Do not steal focus or emit live announcements from a loop. | One activation opens or shows feedback; dismissal, focus restoration, Escape precedence, and announcement behavior match the live component. |
| Skeleton, Spinner and Progress | Distinguish content-shaped placeholders, indeterminate activity, and determinate progress. Keep the default Skeleton example in its loading state with believable reserved geometry. Teach loading to content separately when useful. Stop animation under reduced motion without hiding the placeholder. | The main Skeleton example stays recognizable across loops, fits, and does not fake completion. A determinate example makes the value legible and does not jump due to layout changes. |
| Table of Contents, Docs Navigation and other navigational demos | Show real links with real destinations. Demonstrate an in-page contents component with a short article and a visibly changing current section. Put document scaffolding in the document UI group, and distinguish a guide's own navigation from the demo. | Each contents link reaches a rendered heading in the intended container and the current marker matches the content. Check the compact navigation and ensure a sample does not accidentally navigate the host. |
| Display-only cards, code and data | Show one meaningful value or arrangement. Keep the title and details separate from the example. Do not add a fake button to enter a static state. Keep copy, sorting or other real affordances distinct when present. | The layout is readable and stable in both themes and narrow layouts. Observable input works directly and a display-only example does not promise an unavailable action. |

## Reference roles

- [UI Moments](https://guanmo-ai.github.io/ui-moments/) for gallery rhythm, recognizable gestures, and visually separate details.
- [Radix Themes](https://www.radix-ui.com/themes/docs/components/tabs) for representative examples, API structure, and the distinction between Tabs and page navigation.
- [Carbon](https://carbondesignsystem.com/patterns/loading-pattern/) for loading semantics and the distinction between a component state and a product flow.
- [Storybook Canvas](https://storybook.js.org/docs/api/doc-blocks/doc-block-canvas) for pairing a live example with corresponding source.

## Rendered review notes

Keep a short inventory of affected examples by family. For each family, retain a reproducible path and at least one before-and-after comparison for changed visual behavior. Check impact on neighboring cards, control and caption density, first-viewport usefulness, and focus and keyboard behavior. Treat new defaults as product choices, not generic accessibility requirements. Mark untested combinations and any genuinely complex or unmigrated card instead of implying a complete rollout.
