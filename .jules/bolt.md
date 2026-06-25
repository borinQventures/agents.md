## 2024-07-25 - Sequential API Calls in getStaticProps
**Learning:** The `getStaticProps` function in `pages/index.tsx` fetches contributor data sequentially using a `for...of` loop, leading to slow static page generation (~1500ms).
**Action:** Replaced the `for...of` loop with `Promise.all` and `Array.map` to fetch data concurrently, significantly reducing execution time to ~480ms. Always look out for sequential asynchronous network requests that can be parallelized.
