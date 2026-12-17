# Page Delivery Checklist

## Reference pages and behaviour

| Page | Entry | Core behaviour |
| --- | --- | --- |
| 概览 | <code>src/views/overview/index.vue</code> | Combines current user, active projects, today tasks, weekly rhythm, and team focus via <code>Promise.all</code>; exports CSV; links to new project |
| 项目 | <code>src/views/projects/index.vue</code> | Status filter, 250ms debounced keyword search, pagination, project cards, create dialog, archive/restore, CSV export |
| 设置 | <code>src/views/setting/index.vue</code> | Theme radio cards, compact and reduced-motion switches, profile summary with local avatar preview, profile validation and save |

Page entries own loading, error, and data state. Page-private components receive typed props and emit semantic events. Presentational components never fetch data.

## Required states and interactions

- Show static skeleton blocks during initial and query loading. Use <code>aria-busy="true"</code> on loading regions.
- Keep filters and search text visible when a result request fails. Show an error panel with a retry action.
- Use empty states with a concrete next action. Differentiate "no records" from "no matches after filters".
- Guard overlapping requests with a sequence token so stale responses cannot overwrite newer results.
- Create and status actions must prevent duplicate submission. Disable closing a submitting dialog. Keep inputs and show the server error when create or save fails.
- Use <code>ElMessage</code> for success and transient error feedback. Use inline <code>ElAlert</code> or error panels for errors that must stay visible.
- Open new-project dialogs from <code>/projects?new=1</code>, then remove the query parameter. Focus search from <code>?focus=search</code>.
- After opening a modal, focus the first meaningful field. Keep form labels visible and show field errors near controls.

## Forms

- Project dialog: name 2–40 characters; description 8–120 characters with counter; required category; optional date stored as <code>YYYY-MM-DD</code> or <code>null</code>; tone defaults from category and can be overridden.
- Profile form: name 2–20 characters; valid email; role 2–30 characters; timezone required. Save is disabled when unchanged, invalid, or submitting.
- Validation text and server error messages are in Chinese and describe how to recover.

## Responsive and accessibility

- Verify at 1440px, 1024px, 768px, and 390px. No horizontal overflow.
- At 768–1279px the sidebar collapses to a 76px icon rail. Below 768px it becomes a fixed three-item bottom navigation, with single-column page content.
- Use semantic landmarks, <code>aria-current</code> for navigation, <code>aria-label</code> on icon buttons, <code>aria-hidden="true"</code> on decorative icons, and <code>role="alert"</code> for error regions.
- Preserve keyboard focus rings, chart focus labels, dialog focus handling, and reduced-motion support.
- Preserve Element Plus dark-variable synchronisation through <code>html.dark</code>.
- Search templates for <code>style="..."</code> before finishing. Remove static inline styles and move them into semantic classes; keep only data-driven <code>:style</code> bindings.

## Before finishing

1. Run:

       pnpm type-check
       pnpm lint:check
       pnpm format:check
       pnpm build

2. Manually verify the relevant normal, empty, loading, and error states. Use <code>mockError</code> query values to exercise errors:

       projects | projects-create | project-status
       today-tasks | task-rhythm | team-focus
       profile | profile-save

3. Confirm pages still render at 1440px, 1024px, 768px, and 390px without horizontal scrolling.
4. If a convention or architecture rule changed, update <code>docs/DESIGN_SPEC.md</code>, README, and this skill's references, then rebuild the <code>zephyr-frontend-skill.skill</code> archive from <code>skills/zephyr-frontend-skill/</code>.
