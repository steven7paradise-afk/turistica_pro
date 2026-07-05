# Palette's Journal - UX & Accessibility Learnings

## 2025-07-09 - Localized Accessibility in Shift Management
**Learning:** In highly visual, grid-based applications like shift planners, standard `aria-label`s (like "Cell") are insufficient. Providing human-readable, localized context (e.g., "Dipendente, Giorno: Turno") is critical for screen reader users to navigate complex schedules without losing their place. Additionally, visible keyboard shortcut hints (Ctrl+Z) significantly improve discoverability for power users.
**Action:** Always use `assignmentLabel`-style utilities to generate descriptive ARIA labels for calendar cells and append shortcut hints to action buttons in the primary language of the UI.
