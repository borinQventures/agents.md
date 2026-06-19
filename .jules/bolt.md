## 2025-02-18 - Optimized getStaticProps API Fetching
**Learning:** Sequential `for...of` loops in ISR/build functions block generation time. The Next.js generation was waiting unnecessarily due to chained GitHub API requests inside the `getStaticProps` loop on the landing page.
**Action:** Replaced sequential API requests with concurrent fetching using `Promise.all` inside Next.js data fetching methods (`getStaticProps`) to reduce build times and ISR re-generation windows.
