## 2024-06-30 - Memoization of static markdown parsed contents
**Learning:** When a component has static or rarely changing expensive props (like long markdown strings) but frequent state updates (like copied-to-clipboard flags), unmemoized parsing causes unnecessary CPU spikes and garbage collection during re-renders.
**Action:** Always wrap expensive string parsing operations (like Markdown parsing) in `useMemo` when rendering inside interactive components with local state.
