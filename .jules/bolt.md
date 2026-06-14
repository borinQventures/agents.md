## 2024-06-14 - Parallel API Fetching in ISG
**Learning:** Next.js `getStaticProps` functions doing sequential fetching in `for...of` loops drastically slow down the build and ISG revalidation process when network requests are I/O bound.
**Action:** When updating data for multiple independent resources in `getStaticProps`, use `Promise.all` alongside `map` instead of awaiting them sequentially in a `for...of` loop.
