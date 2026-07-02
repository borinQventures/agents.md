## 2026-07-02 - Memoize expensive markdown parsing in CodeExample
**Learning:** In `CodeExample.tsx`, updating the `copied` state triggers a re-render. Previously, this caused the relatively expensive `parseMarkdown(md)` function to execute synchronously during the re-render. While not noticeable for small strings, it's an unnecessary performance drain for larger markdown blocks.
**Action:** Use `React.useMemo` to cache the parsed nodes based on the `md` dependency, preventing redundant parsing on unrelated state changes.
