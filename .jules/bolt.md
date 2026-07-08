## 2025-07-08 - Added lazy loading to avatars
**Learning:** Added `loading="lazy"` and `decoding="async"` attributes to standard `<img>` tags for elements that render below the fold.
**Action:** Always check images for lazy loading opportunities, especially if they are lower down on a long landing page. Also ensure any explanatory comments in JSX loops use regular `//` comments if placed inside a map rather than `{/* */}` block to avoid typescript compile issues.
