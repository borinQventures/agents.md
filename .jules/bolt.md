## 2024-06-26 - Sequential API Fetching in getStaticProps
**Learning:** Sequential `await fetch` inside loops in `getStaticProps` can significantly slow down Next.js static generation time, as each request blocks the next one.
**Action:** Always use `Promise.all` to fetch data concurrently when building static pages if the requests do not depend on each other.
