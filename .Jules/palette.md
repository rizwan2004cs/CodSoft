## 2024-05-18 - Calculator Input Display Accessibility
**Learning:** Input fields (`<input type="text">`) used strictly as state displays for custom interactive components (like calculators) trigger unwanted mobile keyboard popups and confuse screen readers since they appear editable but are meant to be manipulated via separate on-screen buttons.
**Action:** Always add the `readonly` attribute and an appropriate `aria-label` (e.g., "Calculation result") to input fields used as pure displays in order to improve accessibility, maintain state synchronization, and prevent mobile keyboard interference.
## 2026-06-11 - Timeline Decorative Images Accessibility
**Learning:** When images in a timeline are accompanied by titles or descriptions that convey the exact same information, setting standard alt text causes redundant and annoying screen reader announcements.
**Action:** Treat such timeline illustrations as purely decorative by explicitly setting `alt=""` and `aria-hidden="true"` on the `<img >` elements to provide a cleaner audio experience.
