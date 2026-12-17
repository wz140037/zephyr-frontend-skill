---
name: zephyr-frontend-skill
description: "Apply framework-agnostic frontend engineering boundaries to Vue, React, Next.js, Nuxt, Svelte, Angular, mini-program, Electron, and other frontend projects. Covers feature modules, entity-based APIs and DTO contracts, mock and constants boundaries, thin components, assets, styling, state, theme, accessibility, and delivery checks. Use for architecture, implementation, refactors, or reviews; the included Vue 3 + TypeScript template is a concrete reference, not a required stack."
metadata:
  short-description: Framework-agnostic frontend boundaries and delivery rules
---

# Zephyr Frontend Boundaries

Use these rules to shape or review any modern frontend project. They are stack-independent engineering boundaries. Map each rule to the framework, router, state library, styling system, and UI library already used by the target repository. Do not migrate a project to another stack merely to satisfy this skill.

## Read the relevant reference

- Before choosing structure, adding features, moving files, defining APIs, mocks, assets, or shared code, read [references/boundaries.md](references/boundaries.md).
- Before implementing or reviewing the included Tempo starter (Vue 3 + TypeScript + Element Plus), read [references/template-vue-reference.md](references/template-vue-reference.md). Treat it as one concrete mapping of the universal rules.
- Before finishing any task, read [references/delivery-checklist.md](references/delivery-checklist.md).

## Non-negotiable boundaries

1. **Feature ownership.** Organize code by business capability or route module. Each route entry owns orchestration and state for its feature. Keep private subpages, dialogs, drawers, forms, skeletons, and local components inside the feature. Promote code to shared layers only when there is a real second consumer or a stable cross-cutting contract.
2. **API by domain entity.** Organize request functions by database entity or backend resource, such as <code>user</code>, <code>order</code>, <code>project</code>, or <code>task</code>. Implement each endpoint once and reuse it across pages. Do not create page-shaped API files such as <code>dashboard.ts</code> or <code>overview.ts</code>. Assemble page view models from entity calls in the page or a use-case/composable layer.
3. **Contract-shaped DTOs.** Name request types <code>XxxParams</code> or <code>XxxRequest</code> and response types <code>XxxResponse</code>. Match endpoint field names, types, optionality, and nesting. Keep domain entities in the domain model, transport helpers in the transport layer, and DTOs with the owning API module. Normalize response envelopes once at the transport or API boundary.
4. **Mock and constant separation.** Fixed business configuration and simulated backend data are different concerns. Keep fixtures, latency, cloning, and error injection in a small replaceable mock module. In small projects this may be one file such as <code>constants/mock.ts</code>. Keep mutable session stores in the API/store layer, never in fixtures or page components.
5. **Thin components and direct primitives.** Use native platform controls and the installed UI library directly. Do not add attribute-forwarding wrappers such as <code>BaseButton</code>, <code>BaseInput</code>, or <code>BaseDialog</code>. Create a business component only when it adds layout, slots, validation, lifecycle, or behavior. Presentational components receive typed inputs and emit intent; they do not fetch data.
6. **Controlled styling.** Keep design tokens in one source. Write static styling in classes or style files, never as static inline <code>style</code> attributes. Use runtime <code>:style</code> only for data-driven CSS variables or computed values. When overriding third-party UI internals, namespace the override to the owning component and use stable, specific selectors. Prefer CSS variables, avoid bare global third-party selectors, and avoid <code>!important</code>.
7. **Assets by module.** Put source-imported images, icons, fonts, and animations under an assets root grouped by feature module, then by media type. Put cross-feature assets in a common folder. Keep styles in the style layer and fixed-URL public files in the public/static root. Do not mix binary assets into constants, stores, or page source.
8. **State, theme, and persistence.** Keep feature state local by default. Put only genuinely cross-feature client state in shared stores. Centralize theme and persisted preferences in one module that synchronizes DOM attributes/classes, storage, and UI-library theme variables. Theme changes must not refetch data or reset unsaved forms.
9. **Async UX and accessibility.** Every data surface supports loading, empty, error, retry, and busy states. Guard race conditions, debounce search consistently, lock duplicate submissions, focus dialogs correctly, and keep keyboard, labels, focus visibility, contrast, and reduced-motion support intact across responsive breakpoints.
10. **Delivery hygiene.** Use one package manager and lockfile per repository. Run the project's type-check, lint, format-check, build, and relevant tests before finishing. Do not reintroduce removed design artifacts or test scaffolding unless requested. When an architecture rule changes, update the project docs, this skill's references, and the packaged skill.
