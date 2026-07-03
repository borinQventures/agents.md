## 2025-02-14 - Memoize Markdown Parsing in React Components
**Learning:** In components like `CodeExample` where complex string parsing (e.g., `parseMarkdown`) happens on every render, local state changes (like showing a "copied" checkmark) trigger re-parsing. This can block the main thread unnecessarily.
**Action:** Always memoize the result of expensive synchronous parsing operations (like `parseMarkdown(md)`) using `useMemo` when local state that doesn't affect the input string changes frequently.
