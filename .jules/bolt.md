## 2024-07-04 - Native Image Lazy Loading Support
**Learning:** External image assets (like GitHub avatars) loaded below-the-fold cause unnecessary network requests on page load, which could delay critical resource rendering.
**Action:** When mapping over items that contain external image URLs and displaying them in lists below-the-fold, ensure `loading="lazy"` and `decoding="async"` are added to standard `<img>` tags.
