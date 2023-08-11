### tanstack/router **core** packages:

- [router-core](https://github.com/Theo-Steiner/tanstack-svelte-router/tree/beta/packages/router-core/src)
- [router-devtools](https://github.com/Theo-Steiner/tanstack-svelte-router/tree/beta/packages/router-devtools/src)
- [actions](https://github.com/Theo-Steiner/tanstack-svelte-router/blob/beta/packages/actions/src/index.ts)
- [loaders](https://github.com/Theo-Steiner/tanstack-svelte-router/blob/beta/packages/loaders/src/index.ts)
- [store](https://github.com/Theo-Steiner/tanstack-svelte-router/blob/beta/packages/store/src/index.ts)

### tanstack/**react**-router packages

- [react-router](https://github.com/Theo-Steiner/tanstack-svelte-router/blob/beta/packages/react-router/src/index.tsx)
    - exports
        - components
            - Link
            - lazyRouteComponent
        - hooks
            - useStore (react-store reexport)
            - useLinkProps
            - useRouterState
        - effects
            - Navigate
        - constants
            - matchIdsContext
            - routerContext
        - types
            - module '@tanstack/router-core’
                - RegisterRouteComponent
                - RegisterRouteErrorComponent
                - Route
            - SyncRouteComponent
            - AsyncRouteComponent
            - RouteErrorComponent
            - RouteErrorComponentProps
            - AnyRouteComponent
            - RouteComponent
            - LinkPropsOption
            - MakeUseMatchRouteOptions
            - MakeMatchRouteOptions
            - MakeLinkPropsOptions
            - MakeLinkOptions
            - PromptProps
            - LinkFn
            - RouterProps
    - dependencies:
        - internal
            - react-store
            - router-core
        - external
            - react
            - tiny-invariant
            - tiny-warning
- [react-actions](https://github.com/Theo-Steiner/tanstack-svelte-router/blob/beta/packages/react-actions/src/index.tsx)
- [react-loaders](https://github.com/Theo-Steiner/tanstack-svelte-router/blob/beta/packages/react-loaders/src/index.tsx)
- [react-store](https://github.com/Theo-Steiner/tanstack-svelte-router/blob/beta/packages/react-store/src/index.tsx)
- [react-start](https://github.com/Theo-Steiner/tanstack-svelte-router/tree/beta/packages/react-start/src)
    - astro-plugin-ssr
    → I think we can ignore this one for now
    - dependencies:
        - tanstack/react-router
        - [tanstack/bling](https://github.com/TanStack/bling)