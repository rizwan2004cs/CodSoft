## 2024-05-18 - Calculator Input Display Accessibility
**Learning:** Input fields (`<input type="text">`) used strictly as state displays for custom interactive components (like calculators) trigger unwanted mobile keyboard popups and confuse screen readers since they appear editable but are meant to be manipulated via separate on-screen buttons.
**Action:** Always add the `readonly` attribute and an appropriate `aria-label` (e.g., "Calculation result") to input fields used as pure displays in order to improve accessibility, maintain state synchronization, and prevent mobile keyboard interference.

## 2024-05-18 - Missing External Link Security and Semantic HTML
**Learning:** Found social media links opening in new tabs (`target="_blank"`) without the `rel="noopener noreferrer"` attribute, and a list item missing its wrapper `<li>` tag within an `<ul>`. This poses security risks and violates semantic HTML standards, affecting screen reader announcements.
**Action:** Always ensure links opening in new tabs include `rel="noopener noreferrer"` and that all items within an unordered list are properly wrapped in `<li>` tags.
