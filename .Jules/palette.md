## 2024-05-18 - Calculator Input Display Accessibility
**Learning:** Input fields (`<input type="text">`) used strictly as state displays for custom interactive components (like calculators) trigger unwanted mobile keyboard popups and confuse screen readers since they appear editable but are meant to be manipulated via separate on-screen buttons.
**Action:** Always add the `readonly` attribute and an appropriate `aria-label` (e.g., "Calculation result") to input fields used as pure displays in order to improve accessibility, maintain state synchronization, and prevent mobile keyboard interference.
## 2024-05-18 - Semantic HTML & Link Security improvement
**Learning:** Missing `<li>` tags around elements within `<ul>` can cause semantic and accessibility issues. Additionally, external links missing `rel="noopener noreferrer"` are a security and performance risk.
**Action:** Ensure all elements inside lists are properly wrapped in `<li>` tags, and all `target="_blank"` links have `rel="noopener noreferrer"`.
