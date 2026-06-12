## 2024-05-18 - Calculator Input Display Accessibility
**Learning:** Input fields (`<input type="text">`) used strictly as state displays for custom interactive components (like calculators) trigger unwanted mobile keyboard popups and confuse screen readers since they appear editable but are meant to be manipulated via separate on-screen buttons.
**Action:** Always add the `readonly` attribute and an appropriate `aria-label` (e.g., "Calculation result") to input fields used as pure displays in order to improve accessibility, maintain state synchronization, and prevent mobile keyboard interference.
## 2024-05-19 - Timeline Image Accessibility
**Learning:** Timeline illustrations or icons that are immediately accompanied by descriptive titles (e.g., "School Student", "Developer") cause redundant and annoying announcements for screen reader users if they have `alt` text.
**Action:** Treat such accompanying timeline/list images as purely decorative by setting `alt=""` and explicitly adding `aria-hidden="true"` to remove them from the accessibility tree, thereby streamlining the auditory experience.
