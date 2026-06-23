## 2024-05-18 - Calculator Input Display Accessibility
**Learning:** Input fields (`<input type="text">`) used strictly as state displays for custom interactive components (like calculators) trigger unwanted mobile keyboard popups and confuse screen readers since they appear editable but are meant to be manipulated via separate on-screen buttons.
**Action:** Always add the `readonly` attribute and an appropriate `aria-label` (e.g., "Calculation result") to input fields used as pure displays in order to improve accessibility, maintain state synchronization, and prevent mobile keyboard interference.

## 2026-06-23 - Decorative Images with Descriptive Titles
**Learning:** Images (like timeline illustrations or project previews) that are immediately accompanied by descriptive titles or textual content cause redundant, noisy screen reader announcements if given descriptive `alt` texts.
**Action:** Treat such images as purely decorative by applying `alt="" aria-hidden="true"` to streamline the screen reader experience.
