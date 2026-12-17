# Delivery Checklist

Use this checklist for any frontend stack. The Tempo/Vue section adds concrete checks for the included starter.

## 1. Scope and boundaries

- Confirm the business feature, route entry, existing conventions, and user constraints before moving code.
- Keep feature-private files inside the owning feature. Remove cross-feature imports of private components, dialogs, forms, or stores.
- Keep shared code neutral. Promote only code with multiple real consumers or a stable cross-cutting contract.
- Keep API files grouped by domain entity/resource. Remove page-shaped API files such as <code>dashboard.ts</code> or duplicated endpoint calls.
- Verify DTO names and fields match the API contract. Pages should not redefine request/response shapes or rename API fields silently.
- Keep fixed configuration, mock fixtures, and mutable session state separate. Mock helpers should not live in UI components.
- Keep source-imported assets under the module-based assets tree, public files in the public/static root, and binary assets out of constants/stores/views.

## 2. Implementation quality

- Native controls and UI-library primitives are used directly. Any wrapper adds slots, validation, lifecycle, accessibility, or real business behavior.
- Presentational components receive typed inputs and emit intent. Data fetching stays in feature entries, hooks/composables/stores, or use-case modules.
- No static inline <code>style="..."</code> attributes remain in templates. Static styling lives in classes or style files. Only runtime values such as progress percentages, chart geometry, or computed coordinates use inline style binding, preferably via CSS custom properties.
- Third-party UI overrides are namespaced and specific. No bare global library selectors or routine <code>!important</code> fixes.
- Colors, spacing, typography, radii, shadows, z-index, and motion come from the project's token layer. Theme switches do not refetch data or reset forms.
- Search is debounced consistently, overlapping requests are guarded, duplicate submissions are blocked, and close is blocked while submitting.
- Loading/skeleton, empty, error/retry, busy, and success states exist where relevant. Error messages are actionable and remain visible when user input must be preserved.
- Keyboard flow, focus-visible rings, dialog focus, labels, ARIA roles/names, contrast, reduced motion, and responsive layouts are preserved.

## 3. Verification

Run the target repository's actual commands. For a Node/Vite project with scripts, a typical set is:

~~~sh
pnpm install --frozen-lockfile
pnpm type-check
pnpm lint:check
pnpm format:check
pnpm build
~~~

- Do not switch package managers or regenerate a lockfile with a different manager.
- Run existing tests when present. Do not add unit-test scaffolding unless requested.
- Manually inspect relevant routes at desktop, tablet, and mobile widths. Check no horizontal overflow.
- Exercise loading, empty, error, and retry states. In the Tempo starter, use <code>mockError</code> values:

      projects | projects-create | project-status
      today-tasks | task-rhythm | team-focus
      profile | profile-save

## 4. Tempo starter (Vue 3 + TypeScript + Element Plus)

- Page entries are <code>src/views/overview/index.vue</code>, <code>projects/index.vue</code>, and <code>setting/index.vue</code>. Private components stay in each page's <code>components/</code> directory.
- Shared components are auto-registered from <code>src/components</code>. <code>_c</code> is an optional explicit-import alias and must stay aligned with <code>vite.config.ts</code> and <code>tsconfig.app.json</code>.
- API modules are <code>src/api/user.ts</code>, <code>project.ts</code>, <code>task.ts</code>, and <code>team.ts</code>. Overview uses <code>Promise.all</code> over those entity APIs.
- Fixtures and mock helpers live in <code>src/constants/mock.ts</code>. Fixed project/tone options live in <code>src/constants/project.ts</code>. Do not recreate <code>src/mocks</code> or <code>src/services</code>.
- Element Plus uses <code>ElementPlusResolver</code> through auto-import. Do not add global <code>app.use(ElementPlus)</code> or full CSS imports. Generated <code>src/auto-imports.d.ts</code> and <code>src/components.d.ts</code> stay untouched.
- <code>TemploDialog</code> demonstrates the required third-party style pattern: a scoped block for its own DOM and an unscoped block for Element Plus internals, with selectors such as <code>.templo_dialog.el-dialog</code> and <code>.templo_dialog_overlay.el-overlay</code>.
- Tokens live in <code>src/styles/tokens.css</code>; shared Element Plus and page primitives live in <code>src/styles/tempo-ui.css</code>. Element Plus primary color variables follow the coral Tempo theme in both light and dark modes.
- <code>useTheme</code> and <code>usePreferences</code> keep <code>data-theme</code>, <code>html.dark</code>, <code>data-compact</code>, <code>data-motion</code>, and local storage synchronized. Theme controls never reset forms.
- Source assets belong under <code>src/assets/&lt;common|overview|projects|setting&gt;/&lt;type&gt;/</code>. Fixed public files stay in <code>public</code>.
- Do not reintroduce <code>design/</code>, <code>playwright-core</code>, or test scaffolding unless requested.

## 5. Before closing the task

- If a project convention changed, update its README/design spec and this skill's references.
- Rebuild <code>zephyr-frontend-skill.skill</code> from <code>skills/zephyr-frontend-skill/</code>.
- Validate the skill directory with <code>quick_validate.py</code> and verify the packaged archive extracts to a valid skill.
- Confirm the final diff contains no unrelated edits, secrets, local caches, generated build output, or leftover temporary backups.
