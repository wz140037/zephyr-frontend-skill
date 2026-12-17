# Element Plus, Styling, and Theme

## On-demand import

<code>vite.config.ts</code> registers both plugins with <code>ElementPlusResolver</code>:

- <code>unplugin-auto-import</code> handles Vue and Vue Router APIs plus Element Plus function APIs such as <code>ElMessage</code>.
- <code>unplugin-vue-components</code> resolves <code>El*</code> components and their CSS on demand, and also registers local components under <code>src/components</code>.
- Generated declarations are <code>src/auto-imports.d.ts</code> and <code>src/components.d.ts</code>. Do not edit them manually. They are excluded from ESLint and Prettier.
- Never add <code>app.use(ElementPlus)</code>, <code>import 'element-plus/dist/index.css'</code>, or global CSS imports for Element Plus components.
- <code>App.vue</code> uses auto-registered <code>ElConfigProvider</code> with the Chinese locale and <code>:z-index="3000"</code>.

## Thin components and no generic wrappers

- Use Element Plus controls directly in pages and page-private components: <code>ElButton</code>, <code>ElInput</code>, <code>ElForm</code>, <code>ElSelect</code>, <code>ElDatePicker</code>, <code>ElRadioGroup</code>, <code>ElSwitch</code>, <code>ElTag</code>, <code>ElDropdown</code>, <code>ElAlert</code>, <code>ElDialog</code>, and others.
- Do not create attribute-forwarding wrappers such as <code>BaseButton</code>, <code>BaseInput</code>, or <code>BaseDialog</code>.
- Business-level thin components are allowed when they add real behavior or visual structure. <code>TemploDialog</code> wraps <code>ElDialog</code> to provide a consistent header, icon slot, footer slot, teleported overlay, close events, and close locking while loading.
- Shared visual primitives use semantic HTML with template classes rather than extra wrapper components: avatars, cards, progress bars, metric blocks, and layout sections.

## Third-party style customisation

Use two style blocks when customising an Element Plus component.

1. A scoped block for the wrapper's own DOM.
2. A non-scoped block for Element Plus internals, overlay nodes, or teleported content.

Use a compound selector with a business class and the Element class so specificity is stable without <code>!important</code>.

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

Rules:

- Pass a unique business class through <code>class</code> and <code>modal-class</code>, for example <code>class="templo_dialog"</code> and <code>modal-class="templo_dialog_overlay"</code>.
- Prefer overriding <code>--el-*</code> CSS variables first, then target internal nodes.
- Use <code>.templo_dialog.el-dialog</code>, <code>.templo_dialog_overlay.el-overlay</code>, and descendant selectors rooted at these compounds.
- Never write bare global selectors such as <code>.el-dialog</code>, <code>.el-overlay</code>, or <code>.el-input</code>.
- Do not solve specificity with large numbers of <code>!important</code> declarations.
- Inside a scoped block, use <code>:deep()</code> for child component internals that remain under that component root, for example <code>.project-form :deep(.el-form-item\_\_label)</code>.

## Inline style rule

- Never add static <code>style="..."</code> attributes to templates. Move widths, heights, margins, border radii, static colors, skeleton shapes, and static chart heights into semantic classes in scoped SCSS.
- Prefer one more semantic class over inline CSS. Examples: <code>profile-skeleton__name</code>, <code>project-skeleton__mark</code>, <code>form-skeleton__subtitle</code>, <code>mini-bars__bar--4</code>, <code>progress--moss</code>.
- Use <code>:style</code> only for runtime values that cannot be represented by a small set of classes, such as <code>{ '--progress': value + '%' }</code>, chart <code>--h</code>, or a computed goal-line position.
- Do not concatenate static color values into inline style objects. Use tone classes such as <code>progress--coral</code> or CSS variables.

## Design tokens

- All brand colours, spacing, radii, shadows, and typography come from <code>src/styles/tokens.css</code>. Do not scatter new brand hex values through pages.
- Shared page primitives and Element Plus button/tag/switch overrides are in <code>src/styles/tempo-ui.css</code>.
- Tempo's coral accent is mapped to Element Plus <code>--el-color-primary</code> and its derived <code>light-3</code> through <code>light-9</code> and <code>dark-2</code> variables for both themes.
- Common button classes: <code>tempo-btn</code>, <code>tempo-btn--primary</code>, <code>tempo-btn--md</code>, <code>tempo-btn--sm</code>, <code>tempo-icon-btn</code>. Common tag classes: <code>tempo-tag</code> with <code>tempo-tag--coral|moss|gold|blue|violet|neutral</code>.

## Theme and local preferences

- <code>useTheme()</code> controls <code>data-theme="light|dark"</code>, <code>html.dark</code>, <code>localStorage['tempo-theme']</code>, and <code>meta[name="theme-color"]</code>.
- The inline script in <code>index.html</code> applies both attributes before first paint to avoid flashing and to initialise Element Plus dark variables.
- <code>src/main.ts</code> imports <code>element-plus/theme-chalk/dark/css-vars.css</code>.
- Theme controls in the top bar and settings page share the same composable state. Switching theme must not refetch data or reset forms.
- <code>usePreferences()</code> stores <code>{ compact, reducedMotion }</code> under <code>localStorage['tempo-preferences']</code> and applies <code>data-compact</code> and <code>data-motion</code> on <code>html</code>.
- Keep the reduced-motion CSS rules and the system <code>prefers-reduced-motion</code> media query intact.
