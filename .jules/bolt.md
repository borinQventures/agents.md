## 2025-02-23 - [Lazy loading contributor avatars]
**Learning:** The frontend makes multiple requests to GitHub for contributor avatars, and these image tags were lacking  which blocks the initial page load.
**Action:** Adding `loading="lazy"` and `decoding="async"` to below-the-fold images is a simple and effective performance optimization.
