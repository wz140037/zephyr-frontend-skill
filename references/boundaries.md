# Framework-Agnostic Frontend Boundaries

These rules are the portable core of Zephyr. Apply them to web SPAs, SSR/SSG applications, mini-programs, hybrid apps, Electron shells, and component-library projects. Translate each boundary into the target repository's existing conventions instead of copying one framework's file names or libraries.

## 1. Apply by role, not by tool

Before changing a project, identify six layers:

1. Route and feature entry layer
2. Feature-private UI layer
3. Shared component and shared state layer
4. Domain API and DTO layer
5. Mock, configuration, and transport layer
6. Styling, token, and asset layer

Use the framework's native mechanisms for each layer. Legacy repositories may need a gradual mapping, but new code should follow the boundary that matches its responsibility.

## 2. Feature and page boundaries

- Group code by business capability or route module. A page or feature folder is a vertical slice, not a bag of unrelated files.
- The route entry file, such as <code>index.vue</code>, <code>page.tsx</code>, <code>+page.svelte</code>, or a routed component, owns page composition, request state, and route-level interactions.
- Keep private subpages, route children, dialogs, drawers, forms, skeletons, and presentational blocks inside the owning feature. They consume the feature's types and API contracts.
- Promote a component to shared code only when at least two features use it or it implements a stable cross-cutting primitive. Avoid moving a feature component to shared code preemptively.
- Keep shared code neutral. Shared components must not import feature stores, feature types, or feature-specific copy.
- Name folders and files consistently with the project's dominant convention. Lowercase kebab-case for files and folders is the default recommendation unless the framework requires otherwise.
- Entry-file names such as <code>index</code> or <code>page</code> are valid. If a naming lint conflicts with route-entry conventions, relax that lint rule deliberately and document it.

## 3. API, entity, and DTO boundaries

### Organize by domain

- Put API functions under a single API layer, grouped by database entity or backend resource: <code>user</code>, <code>order</code>, <code>project</code>, <code>task</code>, <code>team</code>.
- A page is not a backend resource. Do not create <code>dashboard.ts</code>, <code>overview.ts</code>, or <code>home.ts</code> just because one page needs an aggregate view.
- Implement each endpoint once in its entity module. Multiple pages import the same function. If several pages need different subsets, compose from the existing entity responses before adding a new backend endpoint.
- New entities get a singular file matching the backend resource name, for example <code>api/order.ts</code> or <code>api/project.ts</code>.

### Keep contracts explicit

- Request parameter types use <code>XxxParams</code> for query/path parameters and <code>XxxRequest</code> for bodies. Responses use <code>XxxResponse</code>.
- DTO field names, nesting, nullability, and optionality must match the API contract. Do not rename fields in the page or pass partial UI objects directly as request bodies.
- Put request/response DTOs with the owning API module. Put reusable domain entities and enums in the domain types layer.
- Keep transport concerns in a low-level request helper: base URL, headers, interceptors, authentication, retries, cancellation, and response-envelope unwrapping.
- Unwrap envelopes such as <code>{ code, data, message }</code> once at the transport or API adapter boundary. Pages receive the typed domain response or a normalized error.
- Page-specific aggregates are view models. Build them in the page entry, a feature composable/hook, or a use-case layer from typed entity responses.

### Async behavior

- Return typed Promises (or the framework's equivalent async result abstraction) from API functions.
- Normalize errors into a stable human-readable shape once. Pages present the normalized message and recovery action.
- Prevent stale responses from overwriting newer ones using a request sequence, AbortController, query library key, or cancellation token.
- Mock implementations may live behind the same API functions. Replacing mocks with HTTP, GraphQL, tRPC, or a generated client should not change page imports.
- When using generated OpenAPI/GraphQL clients, keep generated code in a dedicated layer and expose entity-scoped wrappers. Do not leak generator-specific naming across pages.

## 4. Constants, mock data, and mutable state

- Fixed runtime configuration belongs in constants/config: enums, maps, options, route names, icon mappings, default theme tones.
- Initial fixtures, fake records, latency helpers, cloning, and error injection belong in a mock/fixture module. In a small project they may live together in one file such as <code>constants/mock.ts</code>. Keep that module replaceable and free of UI imports.
- Do not create a scattered <code>mocks</code> tree only to duplicate one file per entity. Split the mock module when fixtures become large enough to justify it.
- Keep fixtures immutable. Clone them before returning or mutating.
- Keep session-mutable copies, such as an in-memory project or user store, in the API/store layer rather than in the fixture file.
- Mock helpers can simulate deterministic latency and URL/flag-driven failure. Components must never contain raw <code>setTimeout</code> request simulation.
- In production or long-lived repos, prefer MSW, Storybook fixtures, or interface-level fakes. The same boundary applies: fake data is replaceable and separate from business constants and reactive state.

## 5. Component boundaries and avoiding over-wrapping

- Use platform primitives and the installed UI library directly: buttons, inputs, dialogs, selects, menus, forms, and feedback APIs.
- Do not create generic pass-through wrappers such as <code>BaseButton</code>, <code>BaseInput</code>, <code>BaseCard</code>, or <code>BaseDialog</code>. They hide native semantics and multiply props without adding value.
- Create thin business components only when they add real value: consistent slots and structure, accessibility defaults, validation orchestration, complex lifecycle, or repeated multi-element composition.
- A thin wrapper may standardize layout and styling while delegating state, focus, and behavior to the underlying component library primitive.
- Presentational components take typed props and emit/return intent. Network calls, route mutation, and global store side effects stay in the feature entry or feature state layer.
- Prefer slots/children/transclusion over huge configuration-object prop APIs. Expose native attributes and events unless a deliberate boundary is needed.
- Do not split every div into a component. Extract by responsibility, reuse, or independent state.
- Auto-registration/barrel exports are optional conveniences. Explicit imports are preferred when they clarify ownership or avoid global name collisions.

## 6. Styling, design tokens, and third-party UI

### Token and static style rules

- Store design tokens once: colors, typography, radii, shadows, spacing, z-index, motion, and theme variables.
- Write static styling in classes or dedicated style files. Do not write static <code>style="..."</code> attributes in templates.
- Use runtime inline style binding only for data-driven custom properties or computed values, such as progress percentages, chart heights, or translated coordinates. Prefer CSS variables over constructing color strings inline.
- Prefer semantic/component classes over one-off utility fragments when a visual pattern repeats. One extra meaningful class is better than inline CSS.
- Keep global styles limited to resets, tokens, base primitives, and deliberate third-party overrides. Feature styles stay with the feature.

### Third-party UI customisation

- Prefer the library's theme variables/tokens before overriding internal DOM classes.
- Namespace overrides with a unique owning class or wrapper. For example, style a dialog through <code>.templo_dialog.el-dialog</code> and its overlay through <code>.templo_dialog_overlay.el-overlay</code>.
- Keep a scoped/local style block for your own DOM and a separate global/unscoped block for library internals or teleported nodes when the framework supports both.
- In CSS Modules use <code>:global(...)</code> nested under a local namespace. In scoped CSS use <code>:deep(...)</code> only for internals that remain under the local root. In Tailwind/styled systems use a named wrapper class or component layer for third-party overrides.
- Never write bare global selectors such as <code>.el-dialog</code>, <code>.ant-modal</code>, or <code>.MuiDialog-root</code>.
- Do not use <code>!important</code> as a routine specificity fix. Raise specificity through intentional namespacing or use library variables.
- Preserve hover, focus-visible, disabled, invalid, loading, dark-theme, and mobile states when overriding.

## 7. Assets and public files

- Put source-imported assets under <code>src/assets</code> (or the framework equivalent) grouped by module first, then media type:

      assets/
      ├─ common/{images,icons,fonts,animations}/
      ├─ <feature-a>/{images,icons,fonts,animations}/
      └─ <feature-b>/

- Use a shared module such as <code>common</code> for cross-feature assets and feature folders for private assets.
- Create only the media-type folders that are used. Use lowercase kebab-case filenames.
- Source-imported assets are processed and fingerprinted by the bundler. Use the project's alias or relative import consistently.
- Files that need stable public URLs belong in <code>public</code>/<code>static</code>: favicon, robots.txt, verification files, web manifests, or large downloads.
- Keep CSS/tokens in the style layer, not in assets. Do not put binary assets in constants, stores, or page folders.
- Do not commit remote API media or user uploads to the repository. Use runtime URLs or object storage.

## 8. State, theme, and preferences

- Default to local feature state. Use a shared store/context only for state used across features, auth/session, layout shell, or cross-cutting user preferences.
- Separate server state from client UI state. Do not duplicate server data into multiple stores without a clear synchronization reason.
- Centralize theme state in one module that updates the document attribute/class, persisted storage, theme-color metadata, and UI-library dark variables together.
- Apply the saved theme before first paint when possible to prevent flashing.
- Theme switching must not trigger API requests or discard unsaved form state.
- Persisted preferences such as density or reduced motion use one storage key/schema, validate unknown values, and apply document-level data attributes. Respect system <code>prefers-reduced-motion</code>.
- With UI-library themes such as Element Plus, Ant Design, MUI, or Vuetify, map brand tokens to library variables and keep dark-mode class/attribute synchronization in the theme module.

## 9. Routing, async UX, accessibility, and responsiveness

- Keep route names and paths in a small route table or the framework's file-based convention. Document page names, paths, route names, and entry files.
- Lazy-load route modules. Use query parameters or route state for deep-linkable actions such as opening a create dialog or focusing search.
- Remove consumed action query parameters after handling them so refresh does not repeat the action.
- Every async surface supports loading, empty, error/retry, and busy states. Use static skeleton blocks, not flashing loops.
- Debounce search consistently, typically 200–300ms; support immediate Enter/clear actions.
- Disable duplicate submissions and block modal closing while submitting. Preserve form values and show inline errors after a failed request.
- Preserve semantic landmarks, native controls, visible labels, <code>aria-current</code>, icon-button labels, error live regions, focus rings, dialog focus management, and contrast.
- Verify at desktop, tablet, and mobile widths. Define explicit breakpoints and make navigation, grids, toolbars, tables, forms, and dialogs adapt without horizontal overflow.
- Respect reduced motion in both CSS transitions and animated charts.

## 10. Stack translation matrix

| Boundary | Vue 3 / TypeScript | React / Next.js | Svelte / SvelteKit | Angular | Mini-program / uni-app / Electron |
| --- | --- | --- | --- | --- | --- |
| Feature entry | <code>views/&lt;feature&gt;/index.vue</code> or routed view | <code>app/&lt;route&gt;/page.tsx</code> or <code>features/&lt;feature&gt;/index.tsx</code> | <code>routes/&lt;feature&gt;/+page.svelte</code> or feature entry | Routed feature component/module | <code>pages/&lt;feature&gt;/index</code> or feature module |
| Shared UI | <code>src/components</code>, auto-import optional | <code>src/components</code> / <code>shared/ui</code> | <code>$lib/components</code> or <code>src/components</code> | <code>shared/ui</code> or feature <code>ui</code> | <code>components</code> with module boundaries |
| Entity API | <code>src/api/&lt;entity&gt;.ts</code> | <code>src/api/&lt;entity&gt;.ts</code> or route handlers + client api layer | <code>$lib/api/&lt;entity&gt;.ts</code> | Injectable entity API services | Request adapter grouped by entity |
| State | Local refs + page composables + Pinia/global stores | Local state + hooks/context/TanStack Query/Redux/Zustand | Local state + Svelte stores/runes | Signals/NgRx/services | Page/feature store + app global store |
| Styling | Scoped SCSS + unscoped third-party layer | CSS Modules, Tailwind tokens, CSS-in-JS | Component styles + <code>:global</code> namespace | Component SCSS/encapsulation | WXSS/SCSS + class-based states |
| Assets | <code>src/assets/&lt;feature&gt;/&lt;type&gt;</code> | <code>src/assets</code>, Next static imports | <code>src/lib/assets</code> / <code>static</code> | <code>src/assets</code> | <code>assets/&lt;module&gt;/&lt;type&gt;</code> and platform public folder |
| Theme | CSS variables + <code>data-theme</code>/<code>dark</code> class | CSS variables + ThemeProvider/class | CSS variables + class/store | CSS vars/tokens + theme service | CSS variables/theme store; library-specific variables |

## 11. Common anti-patterns

- A page folder that imports another page's private dialog, form, or store.
- One request duplicated in three pages, or page-shaped API files such as <code>dashboard.ts</code>.
- API functions returning arbitrary UI-shaped objects or renamed DTO fields.
- Mock fixtures containing live mutable state, or pages calling <code>setTimeout</code> themselves.
- Generic wrapper components that only forward props and events.
- Static inline styles in templates, bare overrides of third-party UI internals, or widespread <code>!important</code>.
- Binary assets in constants/stores/views, or feature assets duplicated in shared folders.
- Theme changes that refetch data or wipe form input.
- Loading, error, empty, or disabled states added only for the happy path.
