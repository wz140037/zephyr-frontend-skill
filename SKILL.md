---
name: zephyr-frontend-skill
description: "Develop, extend, or review Vue 3 + TypeScript pages in the Zephyr frontend template (Tempo starter) using its page-module boundaries, entity-based API layer, Element Plus on-demand import, theming, mock, and asset conventions. Use for implementation, refactor, or convention review inside projects cloned from this template; do not activate for unrelated frameworks or projects with different conventions."
metadata:
  short-description: Zephyr Vue 3 frontend template conventions
---

# Zephyr Frontend Skill

Use these project constraints when creating or changing pages in the Zephyr frontend template (Tempo starter). Inspect the target files first and preserve unrelated user changes.

## Read the relevant reference

- Before adding or moving routes, pages, components, APIs, types, mocks, or assets, read [references/architecture.md](references/architecture.md).
- Before using Element Plus, changing styles, editing theme or preferences, or creating dialog and drawer wrappers, read [references/element-plus-and-theme.md](references/element-plus-and-theme.md).
- Before implementing or finishing a page, read [references/delivery-checklist.md](references/delivery-checklist.md).

## Non-negotiable rules

- Use pnpm only. Keep <code>packageManager</code> and <code>pnpm-lock.yaml</code> aligned. Do not run npm or Yarn installs.
- A page is a folder under <code>src/views/&lt;page&gt;/</code>. <code>index.vue</code> is its route entry and orchestrator. Keep private subpages, dialogs, drawers, forms, and local components inside that page folder. Only cross-page components belong in <code>src/components</code>.
- <code>src/components</code> is auto-registered by <code>unplugin-vue-components</code>; <code>_c</code> is an optional explicit-import alias for the same folder.
- API files live in <code>src/api</code> and follow database entities, such as <code>user.ts</code>, <code>project.ts</code>, <code>task.ts</code>, and <code>team.ts</code>. Reuse one entity endpoint across pages. Do not create page-shaped API files such as <code>dashboard.ts</code> or <code>overview.ts</code>.
- Match API inputs and outputs to the endpoint contract. Put <code>XxxParams</code> or <code>XxxRequest</code> and <code>XxxResponse</code> DTOs in the owning API module. Put shared entity types in <code>src/types</code>.
- Pages call <code>src/api</code> only. Initial fixtures, latency, cloning, and error injection belong in <code>src/constants/mock.ts</code>. The low-level request helper stays in <code>src/api/mockRequest.ts</code>. Session-mutable copies live inside API modules. Do not recreate <code>src/services</code> or <code>src/mocks</code>.
- Element Plus uses on-demand auto import through <code>ElementPlusResolver</code>. Do not call <code>app.use(ElementPlus)</code> or import <code>element-plus/dist/index.css</code>.
- Use design variables from <code>src/styles/tokens.css</code>. For Element Plus internals, use the split style pattern and compound selectors such as <code>.templo_dialog.el-dialog</code>. Never write bare global <code>.el-dialog</code> selectors or rely on <code>!important</code>.
- Do not write static <code>style="..."</code> attributes in Vue templates. Extract widths, heights, margins, spacing, static colors, skeleton geometry, and static bar heights into semantic classes and scoped SCSS. Keep <code>:style</code> only for data-driven CSS variables or values such as progress percentages, chart bar heights, and goal-line positions. Prefer an extra class over inline CSS.
- Theme state is shared through <code>useTheme</code> and must keep <code>data-theme</code> and <code>html.dark</code> in sync. Local preferences use <code>usePreferences</code>. Theme changes do not call APIs or reset forms.
- Source-imported images, icons, fonts, and animations belong under <code>src/assets/&lt;common|overview|projects|setting&gt;/&lt;type&gt;/</code>. Styles stay in <code>src/styles</code>. Fixed-URL files such as <code>favicon.ico</code> stay in <code>public</code>.
- Do not reintroduce <code>design/</code>, <code>playwright-core</code>, or unit-test scaffolding unless the user explicitly requests it. The existing three pages are the reference implementation; maintain their loading, empty, error, responsive, and accessibility behavior.
- Before completion, run <code>pnpm type-check</code>, <code>pnpm lint:check</code>, <code>pnpm format:check</code>, and <code>pnpm build</code>. When a project convention changes, update <code>docs/DESIGN_SPEC.md</code>, the relevant skill reference, and rebuild <code>zephyr-frontend-skill.skill</code>.
