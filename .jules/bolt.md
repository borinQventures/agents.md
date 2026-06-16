## 2024-05-18 - [Parallelize API Fetching in getStaticProps]
**Learning:** Sequential network requests in Next.js `getStaticProps` can severely block the build step or background revalidation (ISR), leading to slow generation times.
**Action:** When making multiple independent network requests (e.g., across multiple repositories or endpoints), always use `Promise.all` to parallelize them unless strict ordering is required.
