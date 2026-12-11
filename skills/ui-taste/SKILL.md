---
name: ui-taste
description: >-
  Use when designing, building, or polishing user interfaces (web or native SwiftUI/desktop)
  to prevent AI UI slop—eliminating visual clutter, duplicated data, redundant chrome,
  and starting lean with clean hierarchy and tasteful motion.
---

# UI Taste & Anti-Slop Baseline

Start leaner than expected so the user iterates *forward* on visual taste instead of ripping out generated clutter. Aim for simple, calm, immediately understandable interfaces with a touch of craft and smooth, purposeful motion.

## Hard Anti-Slop Rules
- **Start with less:** Build only the views and controls required for the current core loop. Never add unrequested sidebars, settings panels, summary stat cards, onboarding banners, decorative badges, or "quick action" toolbars.
- **One-place rule (no duplicated data):** Every status, label, or metric appears **once** in its single clearest location. Never repeat the same status dot, title, or number across a header, sidebar, and card simultaneously.
- **No useless counts:** Do not render counts for small sets the user can visibly count at a glance. Show counts only when items are hidden, truncated, filtered, or genuinely large.
- **Kill divider & border soup:** Use whitespace, alignment, and typography weight/contrast to group elements before reaching for hairline separators, nested cards, or boxes inside boxes.
- **No decorative status dots or badge spam:** If a state is normal/idle, it usually needs no indicator at all; reserve visual signals for states the user actually needs to notice or act on.
- **Terse, non-AI copy:** Use short, plain labels and one-line explanations—no em-dash marketing paragraphs, three-part feature lists, or prose repeating what the visual already shows.
- **Spatial stability & alignment:** Keep controls, actions, and recurring metadata in fixed, aligned positions and stable ordering—never drifting with variable text lengths, reshuffling between opens, or shifting neighboring text on hover/edit.

## Positive Craft & Motion
- **Idiomatic foundation:** On native platforms (e.g., SwiftUI on macOS), lean into native controls, materials, typography, keyboard shortcuts, and window ergonomics rather than reinventing custom chrome. On the web, keep DOM and CSS lean with clear type scale and breathing room.
- **Touch of personality, not noise:** One or two thoughtful craft details (crisp interactive states, tactile transitions, clean visual rhythm, intentional typography) beat ten generic widgets. Minimal means quiet visual cues, not hover-only mystery affordances.
- **Purposeful motion:** Add smooth, fast, interruptible animations and transitions (springs or crisp ease-out, typically 120–250ms) to clarify spatial change, selection, and state transitions—never slow, bouncy, or gratuitous. Always respect reduced-motion preferences.

## Mandatory Subtraction Pass
Before showing the UI to the user:
1. Render and visually inspect the live UI (browser screenshot or built native app).
2. Check every visible element against two questions:
   - *Is this information already shown somewhere else on screen?* → Delete the duplicate.
   - *Does removing this element hurt clarity or the core action?* → If not, delete it.
3. Verify motion feels snappy and layout stays clean at realistic window sizes before handing off for user taste feedback.
