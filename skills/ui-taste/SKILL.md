---
name: ui-taste
description: >-
  Design, build, or refine a visible web or desktop UI and its interactions,
  including UI rebuilds. Skip internal changes that preserve the existing experience.
---

# UI Taste & Anti-Slop Baseline

Start leaner than expected so the user iterates *forward* on visual taste instead of ripping out generated clutter. Aim for simple, calm, immediately understandable interfaces with a touch of craft and smooth, purposeful motion.

## Hard Anti-Slop Rules
- **Start with less:** Build only the views and controls required for the current core loop. Preserve the character and intentional details of a supplied design. Never add unrequested sidebars, settings panels, summary stat cards, onboarding banners, decorative badges, or "quick action" toolbars.
- **No unnecessary duplication:** Every status, label, or metric belongs in its single clearest location; repeat information only when it genuinely helps someone act in context. Never spam the same status dot, title, or number across header, sidebar, and cards.
- **No useless counts:** Do not render counts for small sets the user can visibly count at a glance. Show counts only when items are hidden, truncated, filtered, or genuinely large.
- **Kill divider & border soup:** Use whitespace, alignment, and typography weight/contrast to group elements before reaching for hairline separators, nested cards, or boxes inside boxes.
- **No decorative status dots or badge spam:** If a state is normal/idle, it usually needs no indicator at all; reserve visual signals for states the user actually needs to notice or act on.
- **Terse, non-AI copy:** Use short, plain labels and one-line explanations—no em-dash marketing paragraphs, three-part feature lists, or prose repeating what the visual already shows.
- **Spatial stability & restraint:** Keep controls, actions, and recurring metadata in fixed, aligned positions and stable ordering—never drifting with variable text lengths, reshuffling between opens, or shifting neighboring text on hover/edit. Weigh a shortcut's frequency against what it displaces on every use, and prefer letting people reverse an action right where they took it.

## Positive Craft & Motion
- **Idiomatic foundation:** On native platforms (e.g., SwiftUI on macOS), lean into native controls, materials, typography, keyboard shortcuts, and window ergonomics rather than reinventing custom chrome. On the web, keep DOM and CSS lean with clear type scale and breathing room.
- **Touch of personality, not noise:** One or two thoughtful craft details (crisp interactive states, tactile transitions, clean visual rhythm, intentional typography) beat ten generic widgets. Minimal means quiet visual cues, not hover-only mystery affordances.
- **Purposeful motion:** Add smooth, fast, interruptible animations and transitions (springs or crisp ease-out, typically 120–250ms) to clarify spatial change, selection, and state transitions—never slow, bouncy, or gratuitous. Always respect reduced-motion preferences.

## Mandatory Subtraction & Live Check
Before showing the UI to the user:
1. Inspect the rendered UI at pressure-test window sizes and states: use screenshots to judge appearance, and test **input, focus, and motion in the running product** (when matching a reference, compare the same action and transition in both).
2. Check every visible element against two questions:
   - *Is this information already shown somewhere else without helping an action here?* → Delete the duplicate.
   - *Does removing this element hurt clarity or the core action?* → If not, delete it.
3. When exploring a new direction, show one representative view at real size before scaling across the app.
