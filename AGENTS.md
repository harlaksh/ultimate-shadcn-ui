# AGENTS.md — shadcn/ui Agent Instructions

This guide gives AI coding agents (Claude Code, Cursor, Codex, OpenCode, VS Code Copilot) the exact commands, conventions, and guardrails for working in **shadcn/ui** repositories.

---

## 1. Always Inspect Project Context First

Before generating or editing UI code, inspect the project's actual configuration rather than guessing framework, Tailwind version, or primitive library:

```bash
npx shadcn@latest info --json
```

Read `components.json` to check:
- **Base library:** `base` (Base UI, default for new projects since July 2026), `radix` (`-b radix`), or `aria` (`-b aria`) ([Components Guide](https://www.pegasusdesignsystem.com/blog/shadcn-ui-components), [Skills Docs](https://ui.shadcn.com/docs/skills)).
- **Aliases & Paths:** `@/components/ui`, `@/lib/utils`, CSS file path.
- **Registries:** Configured `@namespace` URLs ([components.json Docs](https://ui.shadcn.com/docs/components-json)).

---

## 2. Prefer Official Discovery & CLI Tools

Do not hand-write component boilerplate from memory when the CLI or MCP server can fetch the exact, version-matched source:

- **Use the shadcn MCP Server** if configured (`.mcp.json`, `.cursor/mcp.json`, `.vscode/mcp.json`, or `~/.codex/config.toml`) ([MCP Server Docs](https://ui.shadcn.com/docs/mcp)):
  ```bash
  pnpm dlx shadcn@latest mcp init --client claude
  ```
- **Install the official skill** for project-aware composition rules ([Skills Docs](https://ui.shadcn.com/docs/skills)):
  ```bash
  pnpm dlx skills add shadcn/ui
  ```
- **Use CLI discovery & safe install commands** ([CLI Docs](https://ui.shadcn.com/docs/cli)):
  - `npx shadcn@latest search <query>` — search registries
  - `npx shadcn@latest view <item>` — inspect source before installing
  - `npx shadcn@latest add <item> --dry-run` / `--diff` — preview changes to customized files before overwriting
- **Fetch `llms.txt`** when you need up-to-date API docs: `https://ui.shadcn.com/llms.txt` ([llms.txt](https://ui.shadcn.com/llms.txt)).

---

## 3. Modern Code & Styling Rules (2025–2026)

- **Tailwind CSS v4:** Use `@import "tailwindcss";`, `@theme` / `@theme inline`, and OKLCH CSS variables. Do not introduce Tailwind v3 `tailwind.config.js` patterns in a v4 project ([Tailwind v4 Docs](https://ui.shadcn.com/docs/tailwind-v4)).
- **React 19:** Pass `ref` directly as a prop — do **not** wrap new components in `React.forwardRef` ([React 19 Compatibility](https://deepwiki.com/shadcn-ui/ui/10.2-react-19-compatibility)).
- **`data-slot` Attributes:** Preserve `data-slot="..."` attributes on primitives so parent selectors and styling hooks continue to work ([Tailwind v4 Changelog](https://ui.shadcn.com/docs/changelog/2025-02-tailwind-v4)).
- **Deprecations to Avoid:**
  - Use `sonner` instead of the deprecated `toast` component ([Tailwind v4 Docs](https://ui.shadcn.com/docs/tailwind-v4)).
  - Use `new-york` style tokens rather than the deprecated `default` style ([Tailwind v4 Docs](https://ui.shadcn.com/docs/tailwind-v4)).
  - Use semantic color tokens (`bg-background`, `text-foreground`, `bg-muted`, `border-border`) instead of hardcoded hex/slate values ([Skills Docs](https://ui.shadcn.com/docs/skills)).
- **Building Agentic UIs?** Use **AI Elements** (`Chat`, `Message`, `Message Scroller`, `Reasoning`, `Tool`, `Plan`, `Trace`, `Confirmation`, `Code Block`) rather than inventing custom chat wrappers ([AI Elements Docs](https://ui.shadcn.com/docs/ai-elements)).

---

## 4. Verification Checklist Before Finishing

1. Run your project's type checker (`tsc --noEmit`) and build/lint checks.
2. Confirm no unrequested overwrites occurred to existing `components/ui/*` customizations (use `--diff` if re-adding).
3. Verify dark mode and responsive behavior using semantic tokens.
