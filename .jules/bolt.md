## 2024-05-09 - Sequential Network Fetches in getStaticProps
**Learning:** `getStaticProps` in Next.js builds/server rendering can be significantly delayed by sequential API fetches within a loop. Here, two calls per GitHub repo were fetched sequentially across multiple repos.
**Action:** Always look for independent network requests in loops during server-side data fetching and parallelize them using `Promise.all` to reduce build and page generation latency.
