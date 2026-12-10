# nuxt-advanced-fetch

[![npm version](https://img.shields.io/npm/v/nuxt-advanced-fetch.svg)](https://www.npmjs.com/package/nuxt-advanced-fetch)
[![npm downloads](https://img.shields.io/npm/dm/nuxt-advanced-fetch.svg)](https://www.npmjs.com/package/nuxt-advanced-fetch)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](https://opensource.org/licenses/MIT)
[![CI](https://github.com/Daisigu/nuxt-advanced-fetch/actions/workflows/ci.yml/badge.svg)](https://github.com/Daisigu/nuxt-advanced-fetch/actions/workflows/ci.yml)

**Global and per-call interceptors for Nuxt `$fetch` with composable handler management, execution order control, and isolated API client instances.**

## Why not just native `$fetch`?

Native Nuxt `$fetch` and ofetch's `$fetch.create()` have limitations when building real-world apps that need shared interceptors (auth, logging, error handling):

| Feature | `$fetch` / `$fetch.create()` | Nuxt `createUseFetch()` | `nuxt-advanced-fetch` |
|---------|------------------------------|-------------------------|----------------------|
| **Global interceptors** | ❌ No shared hooks across calls | ✅ Via factory defaults | ✅ Via `addHandler()` |
| **Per-call hooks preserve globals** | ❌ Per-call hooks **replace** instance defaults ([ofetch#319](https://github.com/unjs/ofetch/issues/319)) | ❌ Per-call hooks **replace** factory defaults | ✅ Both run, globals first |
| **Runtime add/remove handlers** | ❌ Hooks set at `create()` time only | ❌ Factory-time only | ✅ `addHandler()` / `removeHandler()` anytime |
| **Execution order control** | ❌ No ordering | ❌ No ordering | ✅ `order` option (lower runs first) |
| **Multiple handlers per stage** | ✅ Array of hooks | ✅ Array in factory | ✅ Unlimited `addHandler()` calls |
| **Isolated instances** | ✅ `$fetch.create()` | ✅ `createUseFetch()` | ✅ `$api.create()` with own handlers |
| **Works with plain `$fetch` calls** | ✅ | ❌ Requires `useFetch` composable | ✅ Drop-in `$api()` replacement |

**Key differences verified from source:**

- **ofetch** (v1.5.x): `resolveFetchOptions` merges headers and query params but **replaces hooks**. Per-call `onRequest` completely replaces the instance's `onRequest` default ([source](https://github.com/unjs/ofetch/blob/v1.5.0/src/utils.ts#L91-L111)).
- **Nuxt createUseFetch** (since 4.3.0, [PR#32300](https://github.com/nuxt/nuxt/pull/32300)): Factory-time defaults are great for `baseURL` and static options, but per-call hooks **replace** factory hooks (not merged). The PR discussion explicitly noted this limitation, leaving it unresolved.

**When to use `nuxt-advanced-fetch`:**

- You need a **global auth interceptor** that runs on every API call, even when individual calls add their own `onRequest` handler
- You want to **add/remove interceptors at runtime** (e.g., after login/logout)
- You need **deterministic execution order** (e.g., set auth header before logging, logging before retry logic)
- You want **isolated API clients** per backend (e.g., separate auth for internal API vs third-party services)

**When native solutions are enough:**

- You only need static instance defaults (baseURL, headers) and never override hooks per call → use `$fetch.create()`
- Your app uses `useFetch` / `useAsyncData` and factory defaults cover all cases → use `createUseFetch()`

---

## Features

- **Global handlers** — Register shared interceptors via `$api.addHandler()` that run on every call
- **Non-replacing per-call hooks** — Per-call `onRequest` / `onResponse` options **add to** (not replace) global handlers
- **Runtime handler management** — `addHandler()` and `removeHandler()` anytime (not just at setup)
- **Execution order control** — `order` option (default `0`, lower runs first) for both global and per-call handlers
- **Isolated instances** — `$api.create({ baseURL, ... })` with independent handler lists (no global inheritance)
- **Full TypeScript support** — Typed `ApiClient`, `ApiFetchOptions`, `HandlerContextTypes`
- **Nuxt 3 & 4 compatible** — Works with Nuxt >=3.0.0

---

## Installation

```bash
npm install nuxt-advanced-fetch
# or
pnpm add nuxt-advanced-fetch
# or
yarn add nuxt-advanced-fetch
```

Add the module to your Nuxt config:

```ts
// nuxt.config.ts
export default defineNuxtConfig({
  modules: ['nuxt-advanced-fetch'],
})
```

---

## Quick Start

```ts
const { $api } = useNuxtApp()

// Global interceptors (run on every call)
$api.addHandler('onRequest', (ctx) => {
  const token = useCookie('auth-token').value
  if (token) {
    ctx.options.headers.set('Authorization', `Bearer ${token}`)
  }
})

$api.addHandler('onResponseError', ({ response }) => {
  if (response?.status === 401) {
    navigateTo('/login')
  }
})

// Per-call hooks ADD TO global handlers (don't replace them)
const data = await $api('/api/todos/1', {
  onResponse: (ctx) => {
    console.log('Todo fetched:', ctx.response?._data)
  },
})
// Both the global auth handler AND the per-call log handler run
```

---

## API Reference

### `$api` (type `ApiClient`)

Injected via `useNuxtApp().$api`. Drop-in replacement for `$fetch`.

#### `$api<T>(url, options?): Promise<T>`

Performs a request. Runs global handlers first (by order), then per-call hooks (by order).

```ts
const user = await $api<User>('/api/user/me')
```

#### `addHandler<K>(type, handler, options?): void`

Registers a global handler. `type` is `'onRequest' | 'onRequestError' | 'onResponse' | 'onResponseError'`.

```ts
$api.addHandler('onRequest', (ctx) => {
  ctx.options.headers.set('X-Request-ID', crypto.randomUUID())
}, { order: 0 }) // Lower order = runs first
```

**Options:**

- `order?: number` — Execution order (default `0`). Lower values run first within the same phase.

#### `removeHandler<K>(type, handler): void`

Unregisters a global handler by reference.

```ts
const authHandler = (ctx) => { /* ... */ }
$api.addHandler('onRequest', authHandler)
// Later:
$api.removeHandler('onRequest', authHandler)
```

#### `create(defaultOptions?): ApiClient`

Returns a new API client with its own handler list. **Does not inherit global handlers.**

```ts
const backendApi = $api.create({
  baseURL: 'https://api.example.com',
})
backendApi.addHandler('onRequest', (ctx) => {
  ctx.options.headers.set('X-Client', 'backend')
})

await backendApi('/users') // Only runs backendApi's handlers, not $api's
```

---

## Examples

### Auth with token refresh

```ts
// plugins/api-auth.ts
export default defineNuxtPlugin(() => {
  const { $api } = useNuxtApp()
  const authToken = useCookie('auth-token')
  const refreshToken = useCookie('refresh-token')

  // Add auth header to every request
  $api.addHandler('onRequest', (ctx) => {
    if (authToken.value) {
      ctx.options.headers.set('Authorization', `Bearer ${authToken.value}`)
    }
  }, { order: 0 }) // Run first

  // Handle 401 with token refresh
  $api.addHandler('onResponseError', async ({ response, request, options }) => {
    if (response?.status === 401 && refreshToken.value) {
      try {
        const { token } = await $fetch('/api/auth/refresh', {
          method: 'POST',
          body: { refreshToken: refreshToken.value },
        })
        authToken.value = token
        // Retry original request with new token
        options.headers.set('Authorization', `Bearer ${token}`)
        return await $fetch(request, options)
      }
      catch {
        authToken.value = null
        refreshToken.value = null
        navigateTo('/login')
      }
    }
  })
})
```

### Multiple API backends

```ts
// plugins/api-clients.ts
export default defineNuxtPlugin(() => {
  const { $api } = useNuxtApp()

  // Internal API with auth
  const internalApi = $api.create({
    baseURL: useRuntimeConfig().public.internalApiUrl,
  })
  internalApi.addHandler('onRequest', (ctx) => {
    const token = useCookie('internal-token').value
    if (token) ctx.options.headers.set('Authorization', `Bearer ${token}`)
  })

  // Third-party API with API key
  const thirdPartyApi = $api.create({
    baseURL: 'https://api.thirdparty.com',
  })
  thirdPartyApi.addHandler('onRequest', (ctx) => {
    ctx.options.headers.set('X-API-Key', useRuntimeConfig().public.thirdPartyKey)
  })

  return {
    provide: {
      internalApi,
      thirdPartyApi,
    },
  }
})
```

### Ordered execution

```ts
// plugins/api-interceptors.ts
export default defineNuxtPlugin(() => {
  const { $api } = useNuxtApp()

  // Order: 0 = auth (runs first)
  $api.addHandler('onRequest', (ctx) => {
    ctx.options.headers.set('Authorization', getToken())
  }, { order: 0 })

  // Order: 10 = logging (runs after auth)
  $api.addHandler('onRequest', (ctx) => {
    console.log('[API]', ctx.request, ctx.options)
  }, { order: 10 })

  // Order: 20 = analytics (runs last)
  $api.addHandler('onRequest', (ctx) => {
    trackApiCall(ctx.request)
  }, { order: 20 })
})

// Per-call hooks can also specify order
await $api('/api/data', {
  onRequest: [
    { handler: (ctx) => { /* priority */ }, order: -10 }, // Runs before all globals
    { handler: (ctx) => { /* normal */ }, order: 5 },     // Runs between auth and logging
  ],
})
```

---

## TypeScript

All types are exported from the module:

```ts
import type {
  ApiClient,
  ApiFetchOptions,
  HandlerContextTypes,
  GlobalHandlerOptions,
  LocalHandlerOptions,
} from 'nuxt-advanced-fetch'
```

Type-safe handler contexts:

```ts
// HandlerContextTypes['onRequest'] = FetchContext
// HandlerContextTypes['onResponseError'] = FetchContext & { response: FetchResponse }

$api.addHandler('onRequest', (ctx) => {
  ctx.options.headers.set('X-Custom', 'value') // ✅ Typed
})

$api.addHandler('onResponseError', ({ response }) => {
  response?.status // ✅ number | undefined
  response?._data  // ✅ Typed response body
})
```

---

## Handler Execution Order

1. **Global handlers** for the current phase, sorted by `order` (ascending)
2. **Per-call handlers** for the current phase, sorted by `order` (ascending)

Phases run in this sequence:

1. `onRequest` (before fetch)
2. `onRequestError` (if request setup fails)
3. `onResponse` (after successful response)
4. `onResponseError` (if response status >= 400 or fetch fails)

---

## Compatibility

- **Nuxt:** >=3.0.0 (Nuxt 3 and Nuxt 4)
- **TypeScript:** >=5.0.0
- **ofetch:** Bundled with Nuxt (no direct dependency)

---

## Repository

[GitHub — Daisigu/nuxt-advanced-fetch](https://github.com/Daisigu/nuxt-advanced-fetch)

---

## License

[MIT](./LICENSE)
