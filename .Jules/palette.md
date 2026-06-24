## 2024-05-18 - Calculator Input Display Accessibility
**Learning:** Input fields (`<input type="text">`) used strictly as state displays for custom interactive components (like calculators) trigger unwanted mobile keyboard popups and confuse screen readers since they appear editable but are meant to be manipulated via separate on-screen buttons.
**Action:** Always add the `readonly` attribute and an appropriate `aria-label` (e.g., "Calculation result") to input fields used as pure displays in order to improve accessibility, maintain state synchronization, and prevent mobile keyboard interference.

## 2024-05-18 - Treat Accompanied Images as Decorative
**Learning:** Images (like project previews or timeline icons) that are immediately followed by descriptive titles or textual content cause redundant screen reader announcements if they retain descriptive `alt` text, cluttering the auditory experience.
**Action:** When an image serves as a visual complement to adjacent text, treat it as purely decorative by explicitly setting `alt=""` and `aria-hidden="true"`. This prevents screen readers from redundantly announcing the image contents.
