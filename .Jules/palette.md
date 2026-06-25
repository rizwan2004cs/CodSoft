## 2024-05-18 - Calculator Input Display Accessibility
**Learning:** Input fields (`<input type="text">`) used strictly as state displays for custom interactive components (like calculators) trigger unwanted mobile keyboard popups and confuse screen readers since they appear editable but are meant to be manipulated via separate on-screen buttons.
**Action:** Always add the `readonly` attribute and an appropriate `aria-label` (e.g., "Calculation result") to input fields used as pure displays in order to improve accessibility, maintain state synchronization, and prevent mobile keyboard interference.

## 2025-02-12 - Decorative Images with Adjacent Descriptive Text Accessibility
**Learning:** Images (like project previews) that are immediately followed by or accompanied by descriptive headings/text cause redundant and verbose screen reader announcements if they have their own descriptive `alt` text. This slows down navigation and duplicates information for visually impaired users.
**Action:** Treat such images as purely decorative by setting `alt=""` and adding `aria-hidden="true"` to prevent redundant screen reader announcements while maintaining visual context.
