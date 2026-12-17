# Zephyr Frontend Skill

<code>zephyr-frontend-skill</code> is a framework-agnostic frontend engineering boundary skill for Codex and other Agent Skills-compatible environments. It captures the conventions established while building the Tempo Vue 3 + TypeScript starter and generalizes them to Vue, React, Next.js, Nuxt, Svelte, Angular, mini-programs, Electron shells, and other frontend projects.

The skill does not require copying the Tempo template or migrating every project to Vue. It teaches an agent how to preserve clear boundaries inside the stack a repository already uses. The included Tempo starter mapping is one concrete implementation of the universal rules.

## What the skill covers

- Feature and page module ownership, including private subpages, dialogs, drawers, forms, and skeletons
- Entity-based API modules, single-source endpoint reuse, contract-shaped Request/Params/Response DTOs, and view-model composition
- Clear boundaries between constants, mock fixtures, transport helpers, and mutable session stores
- Thin components, direct use of native and UI-library primitives, and avoidance of pass-through wrappers
- Controlled styling with design tokens, no static inline styles, namespaced third-party UI overrides, and safe specificity
- Module-based asset folders and separation of source assets, style tokens, and fixed public files
- Centralized theme and persisted preferences with DOM/UI-library synchronization
- Loading, empty, error, retry, race-safety, form, dialog, responsive, accessibility, and reduced-motion rules
- Engineering delivery checks for package manager, type-check, lint, formatting, build, docs, and skill packaging

## Framework portability

The entrypoint and references are written as portable boundaries. A mapping table in <code>references/boundaries.md</code> shows how the rules translate across Vue, React/Next.js, Svelte/SvelteKit, Angular, and mini-program/uni-app/Electron projects.

The Tempo starter details live in <code>references/template-vue-reference.md</code> and are loaded only when working in the included Vue 3 + TypeScript template or a project cloned from it.

## Repository contents

| Path | Purpose |
| --- | --- |
| <code>SKILL.md</code> | Required skill entrypoint, frontmatter, core boundaries, and reference routing |
| <code>agents/openai.yaml</code> | Display name, short description, brand color, and default invocation prompt |
| <code>references/boundaries.md</code> | Detailed framework-agnostic engineering boundaries and stack translation matrix |
| <code>references/template-vue-reference.md</code> | Concrete mapping for the Tempo Vue 3 + TypeScript + Element Plus starter |
| <code>references/delivery-checklist.md</code> | Universal delivery checks plus Tempo/Vue-specific verification details |
| <code>zephyr-frontend-skill.skill</code> | Downloadable zip package containing the skill folder |

The repository contains only the skill and its packaged artifact. The sample Vue template source is not included here.

## Install and use

### Option 1: Clone into a skills directory

~~~sh
git clone https://github.com/wz140037/zephyr-frontend-skill.git ~/.codex/skills/zephyr-frontend-skill
~~~

PowerShell:

~~~powershell
git clone https://github.com/wz140037/zephyr-frontend-skill.git "$env:USERPROFILE\.codex\skills\zephyr-frontend-skill"
~~~

The repository root is the skill itself, so the clone folder name must remain <code>zephyr-frontend-skill</code>.

### Option 2: Import the packaged skill

Download <code>zephyr-frontend-skill.skill</code> from this repository and import it through a compatible skill manager, or extract it into your skills directory. Its archive structure is:

~~~text
zephyr-frontend-skill/
├─ SKILL.md
├─ agents/openai.yaml
└─ references/
   ├─ boundaries.md
   ├─ delivery-checklist.md
   └─ template-vue-reference.md
~~~

### Invoke the skill

Explicit invocation example:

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

Automatic invocation is enabled by default through the discriminating skill description.

## How the skill is applied

1. The agent identifies the target stack and existing conventions.
2. It reads <code>references/boundaries.md</code> for structural decisions.
3. For the Tempo Vue starter, it also reads <code>references/template-vue-reference.md</code>.
4. Before finishing, it applies <code>references/delivery-checklist.md</code> and runs the repository's real checks.

The skill prefers adaptation over migration. For example, React + Next.js maps feature entries to route/feature modules, API calls to entity modules, styling overrides to named wrappers with CSS Modules/Tailwind tokens, and state to the repository's existing state/query tools. It does not require Element Plus, Vue, Pinia, or any specific folder name outside the Tempo reference mapping.

## Maintain and package

1. Edit the sources under <code>skills/zephyr-frontend-skill/</code>.
2. Validate the folder with the <code>skill-creator</code> validator.
3. Zip the folder so the archive root is <code>zephyr-frontend-skill/</code> and save it as <code>zephyr-frontend-skill.skill</code>.
4. Re-extract the archive once and validate it again before publishing.

The packaged archive intentionally excludes this repository README. Only <code>SKILL.md</code>, <code>agents/</code>, and <code>references/</code> are included in the skill itself.
