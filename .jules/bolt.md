## 2024-05-18 - Next.js `getStaticProps` Data Fetching Optimization
**Learning:** Sequential await calls in Next.js `getStaticProps` functions block data fetching operations, which needlessly inflates build times and blocks background revalidation (`ISR`).
**Action:** Always prefer concurrent fetching (`Promise.all()`) when individual data requests are independent.
