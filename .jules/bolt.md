## 2025-06-10 - Concurrent API Fetching
**Learning:** `getStaticProps` in Next.js pages can be slowed down significantly by sequential `fetch` loops (especially to external APIs like GitHub). The original implementation fetched avatars and counts sequentially inside a sequential `for...of` loop.
**Action:** Always batch non-dependent async tasks in Next.js `getStaticProps` using `Promise.all` to reduce static site generation time, as long as it doesn't violate rate limits.
