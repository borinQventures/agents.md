## 2024-07-06 - [Lazy Loading External Images]
**Learning:** When opting out of `next/image` to render standard `<img>` tags for external images (to avoid proxying/optimization overhead or complex configuration), the native `loading="lazy"` attribute is critical to avoid eager fetching of off-screen assets.
**Action:** Always verify `loading="lazy"` is present when manually adding `<img>` tags for images rendered below the fold.
