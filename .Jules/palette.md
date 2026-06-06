## 2024-05-18 - Calculator Input Display Accessibility
**Learning:** Input fields (`<input type="text">`) used strictly as state displays for custom interactive components (like calculators) trigger unwanted mobile keyboard popups and confuse screen readers since they appear editable but are meant to be manipulated via separate on-screen buttons.
**Action:** Always add the `readonly` attribute and an appropriate `aria-label` (e.g., "Calculation result") to input fields used as pure displays in order to improve accessibility, maintain state synchronization, and prevent mobile keyboard interference.

## 2024-06-06 - Redundant Screen Reader Announcements on Timeline Images
**Learning:** Timeline illustrations (like those in the portfolio section) that are accompanied by highly descriptive adjacent text nodes (like titles and descriptions) cause redundant and noisy announcements for screen reader users if they have descriptive `alt` attributes.
**Action:** Treat these illustrative images as purely decorative by assigning `alt=""` and `aria-hidden="true"` to prevent screen readers from announcing them, relying instead on the adjacent semantic text for context.
