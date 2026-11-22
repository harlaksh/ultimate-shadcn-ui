# Ultimate shadcn/ui List ✨

A curated, up-to-date reference for **shadcn/ui** — covering the modern 2026 ecosystem (Base UI / Radix / React Aria primitives, Tailwind CSS v4, React 19, `shadcn/cli` v4, Registry 2.0, AI Elements, and MCP/Skills for coding agents).

> **For AI Coding Agents:** Read [`AGENTS.md`](./AGENTS.md) first for CLI v4 commands, project-context inspection (`npx shadcn@latest info --json`), MCP configuration, and strict component composition rules.

## Table of Contents

- [Official Resources & AI Context](#official-resources--ai-context)
- [What's New in Modern shadcn/ui (2025–2026)](#whats-new-in-modern-shadcnui-20252026)
- [AI Agent Tooling (MCP, Skills & AI Elements)](#ai-agent-tooling-mcp-skills--ai-elements)
- [Installation & CLI Workflows](#installation--cli-workflows)
- [Registries & Ecosystem](#registries--ecosystem)
- [Guides & Deep Dives](#guides--deep-dives)
- [Contributing](#contributing)
- [License](#license)

---

## Official Resources & AI Context

| Resource | Purpose | Link |
| :--- | :--- | :--- |
| **Official Documentation** | Core components, theming, blocks, and charts | [ui.shadcn.com/docs](https://ui.shadcn.com/docs) |
| **`llms.txt`** | LLM-optimized index of official documentation | [ui.shadcn.com/llms.txt](https://ui.shadcn.com/llms.txt) |
| **CLI Reference** | `init`, `add`, `search`, `view`, `docs`, `diff`, `info`, `build`, `migrate` | [ui.shadcn.com/docs/cli](https://ui.shadcn.com/docs/cli) |
| **Changelog** | Release history including CLI v4, Tailwind v4, and AI Elements | [ui.shadcn.com/docs/changelog](https://ui.shadcn.com/docs/changelog) |
| **`components.json` Spec** | Project aliases, Tailwind config, and namespaced registries | [ui.shadcn.com/docs/components-json](https://ui.shadcn.com/docs/components-json) |

---

## What's New in Modern shadcn/ui (2025–2026)

- **Multi-Base Primitive Support (Base UI Default):** New projects default to **Base UI** (as of July 2026), while **Radix UI** (`shadcn init -b radix`) and **React Aria** (`shadcn init -b aria`) remain first-class supported options ([shadcn/ui Components Guide](https://www.pegasusdesignsystem.com/blog/shadcn-ui-components)).
- **Tailwind CSS v4 & OKLCH Theming:** Full support for `@theme` and `@theme inline`, OKLCH color tokens (replacing HSL in new projects), and `tailwind-merge` v3 in the `cn` utility ([Tailwind v4 Docs](https://ui.shadcn.com/docs/tailwind-v4), [CLI Docs](https://ui.shadcn.com/docs/cli)).
- **React 19 Compatibility:** Removed `forwardRef` wrappers in favor of direct `ref` props, added `data-slot` attributes to every primitive for targeted styling, deprecated `default` style in favor of `new-york`, and deprecated `toast` in favor of `sonner` ([Tailwind v4 & React 19 Changelog](https://ui.shadcn.com/docs/changelog/2025-02-tailwind-v4), [React 19 Docs](https://ui.shadcn.com/docs/react-19)).
- **`shadcn/cli` v4 (March 2026):** Introduced `shadcn/skills`, presets, `--dry-run` and `--diff` flags for safe updates, monorepo support, and `shadcn migrate` helpers (`cn`, `icons`, `base-color`) ([CLI v4 Changelog](https://ui.shadcn.com/docs/changelog/2026-03-cli-v4), [CLI Docs](https://ui.shadcn.com/docs/cli)).
- **Private GitHub Registries (August 2026):** Support for private GitHub repositories as component registries alongside namespaced `@namespace` registries and environment-variable authentication ([Changelog](https://ui.shadcn.com/docs/changelog), [MCP Server Docs](https://ui.shadcn.com/docs/mcp)).

---

## AI Agent Tooling (MCP, Skills & AI Elements)

### 1. Official shadcn MCP Server
Connect Claude Code, Cursor, VS Code, Codex, or OpenCode directly to public, third-party, or private registries so agents can browse, search, and install components with natural language ([MCP Server Docs](https://ui.shadcn.com/docs/mcp)):

```bash
pnpm dlx shadcn@latest mcp init --client claude
```

### 2. `shadcn/skills`
Install project-aware agent context that automatically runs `shadcn info --json`, enforces composition patterns (`FieldGroup`, `ToggleGroup`, semantic tokens), and matches your configured base primitive (`base`, `radix`, or `aria`) ([Skills Docs](https://ui.shadcn.com/docs/skills)):

```bash
pnpm dlx skills add shadcn/ui
```

### 3. AI Elements (Agentic UI Patterns)
21 copy-paste compositions built on `Trace` and `shadcn/ui` primitives for agentic and AI chat interfaces — including `Chain of Thought`, `Chat`, `Checkpoint`, `Confirmation`, `Context`, `File Tree`, `Inline Citation`, `Message`, `Model Selector`, `Plan`, `Prompt Input`, `Queue`, `Reasoning`, `Sources`, `Stack Trace`, `Subagent`, `Suggestion`, `Task`, `Terminal`, `Test Results`, and `Tool` ([AI Elements Docs](https://ui.shadcn.com/docs/ai-elements), [October 2026 Changelog](https://ui.shadcn.com/docs/changelog/2026-10-ai-elements)).

### 4. Community MCP Servers
- [Jpisnice/shadcn-ui-mcp-server](https://github.com/Jpisnice/shadcn-ui-mcp-server) — Multi-framework MCP server (React, Svelte 5, Vue, React Native) with v4 component, block, and demo retrieval.

---

## Installation & CLI Workflows

- **Vite + Tailwind v4:** [Vite Installation Guide](https://ui.shadcn.com/docs/installation/vite) | [Step-by-Step Vite + Tailwind v4 Walkthrough](https://shadcnstudio.com/blog/how-to-set-up-shadcn-with-tailwind-4-using-vite/)
- **Manual Setup:** [Manual Installation Guide](https://ui.shadcn.com/docs/installation/manual)
- **Safe Component Upgrades:** Always preview changes before overwriting customized components ([Components Guide](https://www.pegasusdesignsystem.com/blog/shadcn-ui-components)):

```bash
npx shadcn@latest add button --dry-run
npx shadcn@latest add button --diff
```

---

## Registries & Ecosystem

- **Registry Directory:** Discover community and third-party registries ([Registry Directory](https://ui.shadcn.com/docs/directory?page=3))
- **Registry MCP Support:** Guide for registry authors exposing components to AI assistants ([Registry MCP Docs](https://ui.shadcn.com/docs/registry/mcp))
- **Agent-Ready Registry Architecture:** Practical guide to namespaces, `.md` doc URLs, `llms.txt`, and private registries ([HextaUI Guide](https://hextaui.com/blog/agent-ready-shadcn-registry))
- **Design System Integration with MCP:** Understanding what MCP gives an agent vs. design-system tokens ([Supernova.io Analysis](https://www.supernova.io/blog/shadcn-mcp-design-system))

---

## Guides & Deep Dives

- [shadcn/ui Components Explained: The CLI, Registry, and Theming](https://www.pegasusdesignsystem.com/blog/shadcn-ui-components) — Clear breakdown of ownership, Base UI vs. Radix, and merge-based updates.
- [React 19 Compatibility Overview](https://deepwiki.com/shadcn-ui/ui/10.2-react-19-compatibility) — DeepWiki breakdown of `forwardRef` removal, `data-slot`, and OKLCH migration.

---

## Contributing

Contributions are welcome! To add a resource or fix a link:

1. Fork the repository.
2. Create a feature branch (`git checkout -b feature/your-addition`).
3. Verify every URL points to a live, canonical resource (no placeholder or tracking links).
4. Commit your changes and open a Pull Request.

---

## License

This project is licensed under the MIT License. See [`LICENSE`](./LICENSE) for details.
