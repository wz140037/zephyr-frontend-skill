# Architecture and File Boundaries

## Project shape

    src/
    ├─ api/                  # entity-scoped endpoints + DTOs + mockRequest.ts
    ├─ assets/               # common, overview, projects, setting
    ├─ components/           # shared global components
    ├─ composables/          # useTheme, usePreferences
    ├─ constants/            # project.ts (fixed config), mock.ts (fixtures + mock helpers)
    ├─ router/               # routes.ts and title handling
    ├─ styles/               # tokens.css, base.css, tempo-ui.css
    ├─ types/                # entity and view-model types
    ├─ utils/                # csv.ts, format.ts
    └─ views/                # page modules with index.vue entries

## Routes and page modules

| Page | Path | Route name | Entry |
| --- | --- | --- | --- |
| 概览 | <code>/overview</code> | <code>overview</code> | <code>src/views/overview/index.vue</code> |
| 项目 | <code>/projects</code> | <code>projects</code> | <code>src/views/projects/index.vue</code> |
| 设置 | <code>/settings</code> | <code>settings</code> | <code>src/views/setting/index.vue</code> |

- <code>/</code> and unmatched paths redirect to <code>/overview</code>.
- Route components are lazy-loaded. <code>router.afterEach</code> sets the title to the page name plus <code>· Tempo</code>.
- Page folders mirror the existing names. <code>index.vue</code> is the route entry and page orchestrator.
- Put subpages, dialogs, drawers, forms, and page-only presentational components inside the same page folder, usually under <code>components/</code>. Import them explicitly with relative paths.
- Promote a component to <code>src/components</code> only when multiple pages use it. Existing shared components include <code>AppSidebar</code>, <code>AppTopbar</code>, <code>AppIcon</code>, <code>BrandMark</code>, <code>ThemeToggle</code>, and <code>TemploDialog</code>.
- <code>unplugin-vue-components</code> scans <code>src/components</code>. <code>_c</code> maps to <code>src/components</code> when an explicit import improves clarity. Both aliases <code>@</code> and <code>_c</code> must stay declared in <code>vite.config.ts</code> and <code>tsconfig.app.json</code>.
- The <code>vue/multi-word-component-names</code> rule is intentionally disabled so <code>index.vue</code> is valid. Do not re-enable it.

## API layer

<code>src/api</code> is the only page-facing request layer and is organized by database entity or resource.

| Module | Endpoints | Input | Output |
| --- | --- | --- | --- |
| <code>project.ts</code> | <code>getProjectList(params)</code> | <code>GetProjectListParams</code> | <code>GetProjectListResponse</code> |
| <code>project.ts</code> | <code>createProject(data)</code> | <code>CreateProjectRequest</code> | <code>CreateProjectResponse</code> |
| <code>project.ts</code> | <code>updateProjectStatus(data)</code> | <code>UpdateProjectStatusRequest</code> | <code>UpdateProjectStatusResponse</code> |
| <code>task.ts</code> | <code>getTodayTasks()</code> | none | <code>GetTodayTasksResponse</code> |
| <code>task.ts</code> | <code>getWeeklyTaskRhythm()</code> | none | <code>GetWeeklyTaskRhythmResponse</code> |
| <code>team.ts</code> | <code>getTeamFocusSummary()</code> | none | <code>GetTeamFocusSummaryResponse</code> |
| <code>user.ts</code> | <code>getCurrentUser()</code> | none | <code>GetCurrentUserResponse</code> |
| <code>user.ts</code> | <code>updateCurrentUser(data)</code> | <code>UpdateCurrentUserRequest</code> | <code>UpdateCurrentUserResponse</code> |

- Implement each endpoint once in its owning entity module. Multiple pages import the same function instead of duplicating requests.
- Do not create files for page aggregations. The overview page combines existing calls with <code>Promise.all</code>: current user, active project list, today tasks, weekly task rhythm, and team focus summary.
- Request/response DTOs stay in the API module and mirror endpoint field names and nesting. Base entity types such as <code>Project</code>, <code>ProjectCategory</code>, and <code>UserProfile</code> stay in <code>src/types</code>.
- New entities get a new singular file under <code>src/api</code>, for example <code>src/api/order.ts</code>.
- <code>src/api/mockRequest.ts</code> provides <code>mockRequest</code>, <code>MockRequestError</code>, and <code>wait</code>. API functions add a realistic 450–750ms delay, clone returned records, and return typed Promises.
- Session-mutating state such as <code>projectStore</code> and <code>userStore</code> lives in the API module. Fixtures remain immutable and are cloned before use.

## Constants and mock data

- <code>src/constants/project.ts</code> stores fixed runtime configuration: category options, lookup map, and tone options.
- <code>src/constants/mock.ts</code> stores all initial fixtures, shared people/workspace summaries, <code>mockLatency()</code>, <code>clone()</code>, and <code>getMockError()</code>.
- Do not create a separate <code>src/mocks</code> tree. Do not put binary assets or reactive state in <code>constants</code>.
- Mock errors are enabled by URL query <code>mockError</code>: <code>projects</code>, <code>projects-create</code>, <code>project-status</code>, <code>today-tasks</code>, <code>task-rhythm</code>, <code>team-focus</code>, <code>profile</code>, and <code>profile-save</code>.

## Composables, styles, and assets

- <code>useTheme.ts</code> owns theme state, DOM attributes, dark class, storage, and meta theme-color.
- <code>usePreferences.ts</code> owns compact display and reduced motion, persistence, and HTML data attributes.
- Only cross-page reactive logic belongs in <code>src/composables</code>. Keep page-specific request/state logic in the page entry or page-local composables.
- Styles live in <code>src/styles</code>. <code>tokens.css</code> is the single source for design tokens, <code>tempo-ui.css</code> holds Element Plus button/tag overrides and shared page primitives.
- Source-imported assets live under:

      src/assets/
      ├─ common/{images,icons,fonts,animations}/
      ├─ overview/
      ├─ projects/
      └─ setting/

- Create only the asset type folders that are actually used. Use lowercase kebab-case filenames. Import with <code>@/assets/...</code>.
- Fixed-URL files such as <code>favicon.ico</code>, <code>robots.txt</code>, and verification files stay in <code>public</code>.
