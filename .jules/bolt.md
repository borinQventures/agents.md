## 2025-07-07 - Add native lazy loading to offscreen images
**Learning:** Adding `loading="lazy"` to standard HTML `<img>` tags for images that are below the fold can provide an immediate performance boost by deferring their network requests until they approach the viewport, without needing to import heavyweight external components or make architectural changes.
**Action:** Before optimizing complex logic or React lifecycles, quickly scan for missing native HTML performance attributes (like lazy loading on images) that can yield high-impact, low-effort performance wins.
