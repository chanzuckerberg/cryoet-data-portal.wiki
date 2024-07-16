We store all of our global state in URL parameters via the [`useSearchParams()`](https://remix.run/docs/en/main/hooks/use-search-params) hook in Remix. The benefit of this is it allows us to have global state + permalinks through one API. All query parameter keys are stored in the `QueryParams` enum in the [`app/constants/query.ts`](https://github.com/chanzuckerberg/cryoet-data-portal/blob/main/frontend/packages/data-portal/app/constants/query.ts) module.

## Future of state management

In the future we may refactor our state to be stored in [`jotai`](https://jotai.org/), a global state management library using the atom pattern. Storing our state in `useSearchParams()` has performance implications that are described in https://github.com/chanzuckerberg/cryoet-data-portal/issues/879.