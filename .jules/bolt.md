## 2025-02-18 - Parallelize GitHub API fetches in getStaticProps
**Learning:** During Static Site Generation (SSG) in Next.js, making sequential API calls inside a `for...of` loop can significantly increase build times and background revalidation latency.
**Action:** Always parallelize independent network requests using `Promise.all` both at the map level (iterating over items) and within each item (when fetching multiple endpoints for the same item) to reduce the latency from O(N) to O(1) in terms of round trips.
