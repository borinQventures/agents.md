## 2026-06-22 - Next.js getStaticProps Sequential Fetching
**Learning:** Found that `getStaticProps` was executing network requests sequentially using a `for...of` loop, unnecessarily blocking on slower HTTP responses and increasing build and revalidation times.
**Action:** Always inspect array iterations that include `await` for independent external requests. Convert sequential loops into parallel operations using `Promise.all()` with `Array.map()` to optimize I/O bound wait times.
