# Tempo Starter Reference (Vue 3 + TypeScript + Element Plus)

This file maps the universal rules in <code>boundaries.md</code> to the included Tempo starter. Use it when working in this starter or a project cloned from it. Other stacks should follow the universal rules with their own native mechanisms.

## Routes and page modules

| Page | Path | Route name | Entry |
| --- | --- | --- | --- |
| 概览 | <code>/overview</code> | <code>overview</code> | <code>src/views/overview/index.vue</code> |
| 项目 | <code>/projects</code> | <code>projects</code> | <code>src/views/projects/index.vue</code> |
| 设置 | <code>/settings</code> | <code>settings</code> | <code>src/views/setting/index.vue</code> |

- <code>/</code> and unmatched paths redirect to <code>/overview</code>.
- Routes are lazy-loaded. <code>router.afterEach</code> sets titles to the page name plus <code>· Tempo</code>.
- <code>src/views/&lt;page&gt;/index.vue</code> is the route entry and orchestrator. Private subpages, dialogs, drawers, forms, skeletons, and sections remain inside that page folder.
- <code>vue/multi-word-component-names</code> is intentionally disabled so <code>index.vue</code> is accepted. Do not re-enable it.
- Deep-link actions use <code>/projects?new=1</code> to open the create dialog and <code>/projects?focus=search</code> to focus search; consumed query parameters are removed after handling.

## Directory contract

    src/
    ├─ api/                  # entity endpoints + DTOs + mockRequest.ts
    ├─ assets/               # common, overview, projects, setting
    ├─ components/           # shared global components
    ├─ composables/          # useTheme, usePreferences
    ├─ constants/
    │  ├─ mock.ts            # fixtures, latency, clone, error injection
    │  └─ project.ts         # category options/map, tone options
    ├─ router/
    ├─ styles/
    ├─ types/
    ├─ utils/
    └─ views/
       ├─ overview/
       ├─ projects/
       └─ setting/

## API and mock mapping

<code>src/api</code> is the only page-facing API layer. Do not introduce <code>src/services</code> or page-shaped API files.

| Module | Endpoint function | Input | Output |
| --- | --- | --- | --- |
| <code>project.ts</code> | <code>getProjectList(params)</code> | <code>GetProjectListParams</code> | <code>GetProjectListResponse</code> |
| <code>project.ts</code> | <code>createProject(data)</code> | <code>CreateProjectRequest</code> | <code>CreateProjectResponse</code> |
| <code>project.ts</code> | <code>updateProjectStatus(data)</code> | <code>UpdateProjectStatusRequest</code> | <code>UpdateProjectStatusResponse</code> |
| <code>task.ts</code> | <code>getTodayTasks()</code> | none | <code>GetTodayTasksResponse</code> |
| <code>task.ts</code> | <code>getWeeklyTaskRhythm()</code> | none | <code>GetWeeklyTaskRhythmResponse</code> |
| <code>team.ts</code> | <code>getTeamFocusSummary()</code> | none | <code>GetTeamFocusSummaryResponse</code> |
| <code>user.ts</code> | <code>getCurrentUser()</code> | none | <code>GetCurrentUserResponse</code> |
| <code>user.ts</code> | <code>updateCurrentUser(data)</code> | <code>UpdateCurrentUserRequest</code> | <code>UpdateCurrentUserResponse</code> |

- Overview composes existing entity calls with <code>Promise.all</code>; it has no page-specific API file.
- DTOs live in the owning API module and mirror endpoint contracts. Entity types such as <code>Project</code>, <code>ProjectCategory</code>, and <code>UserProfile</code> live in <code>src/types</code>.
- <code>src/api/mockRequest.ts</code> provides <code>mockRequest</code>, <code>MockRequestError</code>, and <code>wait</code>.
- <code>src/constants/mock.ts</code> owns all initial fixtures, shared workspace/people records, <code>mockLatency()</code>, <code>clone()</code>, and <code>getMockError()</code>. Do not recreate <code>src/mocks</code>.
- Session-mutable copies (<code>projectStore</code>, <code>userStore</code>) stay in API modules. Fixtures stay immutable and are cloned.
- Mock error query values are <code>projects</code>, <code>projects-create</code>, <code>project-status</code>, <code>today-tasks</code>, <code>task-rhythm</code>, <code>team-focus</code>, <code>profile</code>, and <code>profile-save</code>.

## Shared and private components

- <code>src/components</code> is scanned by <code>unplugin-vue-components</code> and auto-registered. <code>_c</code> maps to the same folder when an explicit import is preferred. Keep <code>_c</code> and <code>@</code> aligned in both <code>vite.config.ts</code> and <code>tsconfig.app.json</code>.
- Shared components: <code>BrandMark</code>, <code>AppIcon</code>, <code>ThemeToggle</code>, <code>AppSidebar</code>, <code>AppTopbar</code>, and <code>TemploDialog</code>.
- Page-private components live under <code>src/views/&lt;page&gt;/components/</code> and are explicitly imported with relative paths.
- Overview private components: <code>MetricCard</code>, <code>RhythmChart</code>, <code>TodayFocusCard</code>, <code>OngoingProjectsCard</code>, <code>OverviewSkeleton</code>.
- Projects private components: <code>ProjectCard</code>, <code>ProjectDialog</code>, <code>ProjectSkeleton</code>.
- Settings private components: <code>AppearanceSettings</code>, <code>ProfileSummaryCard</code>, <code>ProfileFormCard</code>.

## Element Plus on-demand import

- <code>vite.config.ts</code> registers <code>ElementPlusResolver</code> in both <code>AutoImport</code> and <code>Components</code>.
- Vue and Vue Router APIs and Element Plus feedback APIs such as <code>ElMessage</code> auto-import. Element Plus components and their CSS resolve on demand.
- Never add <code>app.use(ElementPlus)</code> or <code>import 'element-plus/dist/index.css'</code>.
- <code>src/auto-imports.d.ts</code> and <code>src/components.d.ts</code> are generated files. Do not edit them by hand. They are excluded from ESLint and Prettier.
- <code>App.vue</code> uses auto-registered <code>ElConfigProvider</code> with the Chinese locale and <code>:z-index="3000"</code>.
- Use Element Plus components directly: <code>ElButton</code>, <code>ElInput</code>, <code>ElForm</code>, <code>ElSelect</code>, <code>ElDatePicker</code>, <code>ElRadioGroup</code>, <code>ElSwitch</code>, <code>ElTag</code>, <code>ElDropdown</code>, <code>ElAlert</code>, <code>ElDialog</code>. Do not build pass-through <code>Base*</code> wrappers.

## Styling and third-party customisation

Tempo uses two style blocks for components that wrap third-party UI such as <code>TemploDialog</code>.

1. A scoped block for the wrapper's own DOM.
2. A non-scoped block for Element Plus internal or teleported nodes.

    <!-- 项目组件样式 -->
    <style lang="scss" scoped>
    .templo_dialog__head {
      display: grid;
    }
    </style>

    <!-- 三方组件样式 -->
    <style lang="scss">
    .templo_dialog_overlay.el-overlay {
      background: var(--scrim);
    }

    .templo_dialog_overlay.el-overlay .el-overlay-dialog {
      display: flex;
      padding: 24px;
    }

    .templo_dialog.el-dialog {
      --el-dialog-bg-color: var(--surface);
      border-radius: 25px;
    }

    .templo_dialog.el-dialog .el-dialog__header {
      padding: 0;
    }
    </style>

- Pass a unique business class via <code>class</code> and <code>modal-class</code>.
- Use compound selectors such as <code>.templo_dialog.el-dialog</code>, <code>.templo_dialog_overlay.el-overlay</code>, and descendants rooted at them.
- Never write bare global <code>.el-dialog</code>, <code>.el-overlay</code>, <code>.el-input</code>, or similar selectors.
- Prefer <code>--el-*</code> variables first. Do not solve specificity with large numbers of <code>!important</code> declarations.
- Inside scoped blocks, use <code>:deep()</code> for child component internals still under that root, for example <code>.project-form :deep(.el-form-item\_\_label)</code>.
- Tokens live in <code>src/styles/tokens.css</code>. Shared page primitives and UI overrides live in <code>src/styles/tempo-ui.css</code>. Coral accent colors are mapped to Element Plus <code>--el-color-primary</code> and derived variables for both themes.
- Common classes: <code>tempo-btn</code>, <code>tempo-btn--primary</code>, <code>tempo-btn--md</code>, <code>tempo-btn--sm</code>, <code>tempo-icon-btn</code>, <code>tempo-tag</code>, <code>tempo-tag--coral|moss|gold|blue|violet|neutral</code>, <code>progress--coral|moss|gold|blue|violet|neutral</code>.

### No static inline styles

- Do not write static <code>style="..."</code> in Vue templates.
- Move widths, heights, margins, border radii, static colors, skeleton geometry, and static bar heights into semantic classes in scoped SCSS.
- Keep <code>:style</code> only for runtime data such as <code>{ '--progress': value + '%' }</code>, chart bar height <code>--h</code>, or computed goal-line position.
- Example classes: <code>profile-skeleton__name</code>, <code>form-skeleton__subtitle</code>, <code>project-skeleton__mark</code>, <code>mini-bars__bar--4</code>, <code>skeleton-bars__bar--7</code>, <code>progress--moss</code>.

## Theme and preferences

- <code>useTheme()</code> controls <code>data-theme="light|dark"</code>, <code>html.dark</code>, <code>localStorage['tempo-theme']</code>, and <code>meta[name="theme-color"]</code>.
- The inline bootstrap in <code>index.html</code> sets both attributes before first paint. <code>src/main.ts</code> imports <code>element-plus/theme-chalk/dark/css-vars.css</code>.
- <code>ThemeToggle</code> and <code>AppearanceSettings</code> share the same theme state. Theme changes never refetch data or reset forms.
- <code>usePreferences()</code> stores <code>{ compact, reducedMotion }</code> in <code>localStorage['tempo-preferences']</code> and applies <code>data-compact</code> / <code>data-motion</code> on <code>html</code>.
- Keep <code>prefers-reduced-motion</code> support and the reduced-motion CSS overrides.

## Assets

    src/assets/
    ├─ common/{images,icons,fonts,animations}/
    ├─ overview/
    ├─ projects/
    └─ setting/

- Source-imported assets live under <code>src/assets</code> by module, then media type. Create only folders that are used. Use lowercase kebab-case filenames and <code>@/assets/...</code> imports.
- Styles remain in <code>src/styles</code>. Fixed-URL files such as <code>favicon.ico</code> and <code>robots.txt</code> live in <code>public</code>.
- Do not put binary assets in <code>src/constants</code> or <code>src/views</code>.

## Explicitly absent

The current starter intentionally has no <code>design/</code> folder, <code>playwright-core</code>, <code>src/services</code>, <code>src/mocks</code>, or unit-test scaffolding. Do not reintroduce any of these unless the user explicitly asks.
