# Workspace Behavior Guidelines

## Generated content

- **Do not include the local machine username in generated content unless strictly necessary.** Use generic placeholders instead: `yourusername`, `用户名`, `username`, or `<your-user>`. Applies to blog posts, docs, code examples, and command-output snippets. Source: .learnings/LEARNINGS.md#LRN-20261222-001

## Sidebar tab ordering

- **Order `_tabs/*.md` by cognitive path, never by creation time.** Using the `order` front matter, keep this group sequence: 浏览（分类 → 标签 → 归档）→ 语言与工程（HTML → CSS → JavaScript → Python → 软件工程）→ AI 与 Agent（Vibe Coding → Agent Tools → Agent Skills → DeepSeek Harness 插件）→ 关于（置底）.
- **When adding a new tab, insert it into its group and renumber `order` values accordingly** (or leave numeric gaps to make future insertion cheap); do not just append the next highest number. Keep `site.tabs.sort_by: order` and the Chirpy sidebar template unchanged unless the user explicitly asks for hierarchical/collapsible navigation.
- Source: .learnings/LEARNINGS.md#LRN-20261224-002
