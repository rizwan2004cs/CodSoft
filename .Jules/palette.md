## 2024-05-18 - Calculator Input Display Accessibility
**Learning:** Input fields (`<input type="text">`) used strictly as state displays for custom interactive components (like calculators) trigger unwanted mobile keyboard popups and confuse screen readers since they appear editable but are meant to be manipulated via separate on-screen buttons.
**Action:** Always add the `readonly` attribute and an appropriate `aria-label` (e.g., "Calculation result") to input fields used as pure displays in order to improve accessibility, maintain state synchronization, and prevent mobile keyboard interference.

## 2026-07-05 - Semantic HTML in Footer Social Links
**Learning:** When adding external links to list-based structures like footers (e.g., social media icons/links), it is critical to ensure they are properly wrapped in list item tags (`<li>`) rather than placed as direct children of the `<ul>` or `<ol>`. Unwrapped elements break screen reader item counting and navigation.
**Action:** Always verify the structure of list containers and ensure all interactive elements or links inside them are properly nested within `<li>` tags. Additionally, continue applying `rel="noopener noreferrer"` to all external links.
