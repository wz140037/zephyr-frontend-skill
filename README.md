# Zephyr Frontend Skill

[简体中文](#简体中文) | [English](#english)

## 简体中文

### 这是什么

<code>zephyr-frontend-skill</code> 是一份面向 Codex 与兼容 Agent Skills 环境的前端工程边界技能。它来自 Tempo Vue 3 + TypeScript 模板的实践，并进一步提炼为不依赖具体框架的前端开发规范。

它可以用于 Vue、React、Next.js、Nuxt、Svelte、Angular、小程序、uni-app、Electron 以及其他前端项目。技能不会要求你把项目迁移到 Vue，也不会强制使用 Element Plus、Pinia 或某一种目录结构。它要求 Agent 在项目现有技术栈中遵守统一的工程边界。

仓库内的 Tempo Vue 3 + TypeScript 内容是可选的参考映射，只在开发该类项目时读取。

### 它约束哪些内容

- 页面与功能模块边界，包括私有子页面、弹窗、抽屉、表单、骨架屏和局部组件
- 按业务实体划分 API，同一接口只实现一次，避免按页面命名接口文件
- 请求与响应 DTO 和真实接口契约保持一致，页面只组合视图模型
- 固定配置、模拟数据、请求传输工具和会话状态之间的边界
- 薄组件原则，直接使用原生控件或 UI 库基础组件，避免只转发属性的通用封装
- 设计令牌、静态样式与运行时样式的边界，禁止模板中的静态内联样式
- 第三方 UI 组件的命名空间与复合选择器覆盖方式
- 按模块与素材类型划分 <code>assets</code>，区分源码素材与固定公共文件
- 主题、深色模式、本地偏好和 DOM/UI 库同步
- 加载、空态、错误重试、请求竞态、防抖、重复提交、响应式、可访问性和减少动态效果
- 包管理器、类型检查、Lint、格式化、构建、文档更新和技能包交付

### 仓库内容

| 路径 | 说明 |
| --- | --- |
| <code>README.md</code> | 仓库说明、安装方式、调用示例与维护方式 |
| <code>SKILL.md</code> | Skill 入口，包含元数据、核心边界与参考文件路由 |
| <code>agents/openai.yaml</code> | 展示名称、简短描述、品牌色和默认调用提示 |
| <code>references/boundaries.md</code> | 框架无关的前端工程边界与多技术栈映射表 |
| <code>references/template-vue-reference.md</code> | Tempo Vue 3 + TypeScript + Element Plus 具体映射 |
| <code>references/delivery-checklist.md</code> | 通用交付检查表与 Tempo/Vue 专项检查项 |
| <code>zephyr-frontend-skill.skill</code> | 可直接下载的技能压缩包 |

这个仓库只包含 skill，不包含 Tempo 模板的项目源码。

### 安装方式

#### 方式一：克隆到 skills 目录

~~~sh
git clone https://github.com/wz140037/zephyr-frontend-skill.git ~/.codex/skills/zephyr-frontend-skill
~~~

PowerShell：

~~~powershell
git clone https://github.com/wz140037/zephyr-frontend-skill.git "$env:USERPROFILE\.codex\skills\zephyr-frontend-skill"
~~~

仓库根目录本身就是 skill，因此克隆后的目录名应保持为 <code>zephyr-frontend-skill</code>。

#### 方式二：导入技能包

下载仓库中的 <code>zephyr-frontend-skill.skill</code>，通过兼容的技能管理器导入，或解压到你的 skills 目录。压缩包内部结构如下：

~~~text
zephyr-frontend-skill/
├─ SKILL.md
├─ agents/openai.yaml
└─ references/
   ├─ boundaries.md
   ├─ delivery-checklist.md
   └─ template-vue-reference.md
~~~

<code>README.md</code> 用于 GitHub 仓库展示，不会放进 <code>.skill</code> 压缩包。

### 调用示例

显式调用：

~~~text
Use $zephyr-frontend-skill to define frontend boundaries for this React admin project.
~~~

其他场景：

~~~text
Use $zephyr-frontend-skill to review this Vue feature and refactor its API and component boundaries.
~~~

~~~text
Use $zephyr-frontend-skill to audit loading, error, accessibility, and responsive states for this page.
~~~

Skill 的描述具有明确适用边界，默认允许自动发现与自动调用。

### Skill 如何生效

1. Agent 先识别目标项目现有的框架、路由、状态管理和 UI 库。
2. 做结构决策前，读取 <code>references/boundaries.md</code> 中的通用边界。
3. 如果项目基于 Tempo Vue 3 + TypeScript 模板，再读取 <code>references/template-vue-reference.md</code>。
4. 完成任务前，读取 <code>references/delivery-checklist.md</code> 并执行项目真实存在的检查命令。

技能优先适配现有技术栈，不要求为了满足规范而迁移框架。例如 React + Next.js 项目会把页面入口映射到路由/功能模块，把接口映射到按实体划分的 API 文件，把样式覆盖映射到带命名空间的包装类或 CSS Modules/Tailwind 令牌；它不会要求安装 Vue 或 Element Plus。

### 维护与打包

1. 修改 <code>skills/zephyr-frontend-skill/</code> 下的技能源文件。
2. 使用 <code>skill-creator</code> 的校验脚本验证目录。
3. 将 <code>zephyr-frontend-skill/</code> 作为压缩包根目录打包为 <code>zephyr-frontend-skill.skill</code>。
4. 重新解压技能包并再次校验后发布。

---

## English

### What this is

<code>zephyr-frontend-skill</code> is a framework-agnostic frontend engineering boundary skill for Codex and other Agent Skills-compatible environments. It is distilled from the Tempo Vue 3 + TypeScript starter and generalized for frontend projects that use different frameworks and libraries.

It applies to Vue, React, Next.js, Nuxt, Svelte, Angular, mini-programs, uni-app, Electron, and other frontend projects. The skill does not ask you to migrate a project to Vue, and it does not require Element Plus, Pinia, or a particular folder name. It asks the agent to preserve clear boundaries inside the stack a repository already uses.

The Tempo Vue 3 + TypeScript content in this skill is an optional concrete reference. Load it when working in that starter or a project cloned from it.

### What the skill covers

- Feature ownership for pages, private subpages, dialogs, drawers, forms, skeletons, and local components
- Entity-based API modules, single-source endpoint reuse, and contract-shaped request/response DTOs
- Boundaries between fixed configuration, mock fixtures, transport helpers, and mutable session state
- Thin components that use native controls or UI-library primitives directly instead of pass-through wrappers
- Design tokens, class-based static styling, runtime CSS variables, and no static inline styles in templates
- Namespaced, compound selectors for customizing third-party UI internals
- Module-based assets grouped by media type, with source-imported assets separated from fixed public files
- Centralized theme, dark mode, persisted preferences, and DOM/UI-library synchronization
- Loading, empty, error/retry, stale-request guards, debounce, duplicate-submit locks, responsive layouts, accessibility, and reduced motion
- Package-manager discipline, type checking, linting, formatting, builds, documentation, and skill packaging

### Repository contents

| Path | Purpose |
| --- | --- |
| <code>README.md</code> | Repository overview, installation, usage examples, and maintenance instructions |
| <code>SKILL.md</code> | Required skill entrypoint with metadata, core boundaries, and reference routing |
| <code>agents/openai.yaml</code> | Display name, short description, brand color, and default invocation prompt |
| <code>references/boundaries.md</code> | Detailed framework-agnostic frontend boundaries and stack translation matrix |
| <code>references/template-vue-reference.md</code> | Concrete Tempo Vue 3 + TypeScript + Element Plus mapping |
| <code>references/delivery-checklist.md</code> | Universal delivery checks plus Tempo/Vue-specific verification details |
| <code>zephyr-frontend-skill.skill</code> | Downloadable packaged skill |

This repository contains only the skill and its packaged artifact. It does not include the Tempo template project source.

### Install and use

#### Option 1: Clone into a skills directory

~~~sh
git clone https://github.com/wz140037/zephyr-frontend-skill.git ~/.codex/skills/zephyr-frontend-skill
~~~

PowerShell:

~~~powershell
git clone https://github.com/wz140037/zephyr-frontend-skill.git "$env:USERPROFILE\.codex\skills\zephyr-frontend-skill"
~~~

The repository root is the skill itself, so keep the cloned folder named <code>zephyr-frontend-skill</code>.

#### Option 2: Import the packaged skill

Download <code>zephyr-frontend-skill.skill</code> from this repository and import it through a compatible skill manager, or extract it into your skills directory. The archive contains:

~~~text
zephyr-frontend-skill/
├─ SKILL.md
├─ agents/openai.yaml
└─ references/
   ├─ boundaries.md
   ├─ delivery-checklist.md
   └─ template-vue-reference.md
~~~

<code>README.md</code> exists for repository documentation and is intentionally excluded from the <code>.skill</code> archive.

### Invoke the skill

Explicit invocation:

~~~text
Use $zephyr-frontend-skill to define frontend boundaries for this React admin project.
~~~

Other examples:

~~~text
Use $zephyr-frontend-skill to review this Vue feature and refactor its API and component boundaries.
~~~

~~~text
Use $zephyr-frontend-skill to audit loading, error, accessibility, and responsive states for this page.
~~~

Automatic discovery and invocation are enabled by default through the discriminating skill description.

### How the skill is applied

1. The agent identifies the target repository's framework, router, state tools, and UI libraries.
2. Before structural decisions, it reads the universal rules in <code>references/boundaries.md</code>.
3. For projects based on the Tempo Vue 3 + TypeScript starter, it also reads <code>references/template-vue-reference.md</code>.
4. Before finishing, it applies <code>references/delivery-checklist.md</code> and runs commands that actually exist in the repository.

The skill adapts to the existing stack instead of forcing a migration. For example, a React + Next.js project maps route entries to route/feature modules, entity calls to entity-scoped API files, and style overrides to namespaced wrapper classes with CSS Modules or Tailwind tokens. It does not require Vue or Element Plus in that project.

### Maintain and package

1. Edit sources under <code>skills/zephyr-frontend-skill/</code>.
2. Validate the folder with the <code>skill-creator</code> validator.
3. Zip the folder so the archive root is <code>zephyr-frontend-skill/</code> and save it as <code>zephyr-frontend-skill.skill</code>.
4. Extract the archive once more and validate it again before publishing.
