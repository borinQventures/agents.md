## 2024-05-15 - [Sequential GitHub API fetch bottleneck]
**Learning:** `getStaticProps` in Next.js fetches multiple API calls sequentially in a loop, resulting in network waterfall and slow build/revalidation times.
**Action:** Always consider `Promise.all` for parallel fetching when iterating over arrays of independent data fetching tasks.
