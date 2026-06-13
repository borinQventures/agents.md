## 2024-05-24 - Parallelize Network Requests in getStaticProps
**Learning:** In Next.js SSG functions like `getStaticProps`, using a `for...of` loop with sequential `await` statements for independent network requests creates a significant performance bottleneck during build and revalidation.
**Action:** Always use `Promise.all` with `Array.prototype.map` to run independent async operations (like API fetches for different items) concurrently to maximize build speed and reduce revalidation times.
