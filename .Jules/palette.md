## 2024-05-18 - Calculator Input Display Accessibility
**Learning:** Input fields (`<input type="text">`) used strictly as state displays for custom interactive components (like calculators) trigger unwanted mobile keyboard popups and confuse screen readers since they appear editable but are meant to be manipulated via separate on-screen buttons.
**Action:** Always add the `readonly` attribute and an appropriate `aria-label` (e.g., "Calculation result") to input fields used as pure displays in order to improve accessibility, maintain state synchronization, and prevent mobile keyboard interference.
## 2024-06-03 - External Link Semantics and Security
**Learning:** Hardcoded HTML list items can sometimes be mistakenly formatted, removing essential structural tags like `<li>`. Additionally, external links missing `rel="noopener noreferrer"` present both a security vulnerability (tabnabbing) and performance issue in web views.
**Action:** Always verify `<ul>`/`<ol>` structures maintain `<li>` wrappers for all elements, and mandate `rel="noopener noreferrer"` on any `target="_blank"` anchor.
