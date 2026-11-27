# Project Rules for agent-rules-kit

## 1. Confirm That Action Is Needed

If the user only asks for a review, audit, comparison, or advice on this repository, return findings and recommendations only. Do not edit files unless asked.

When the user asks to add, refine, or fix templates or documentation, proceed directly within the requested scope.

## 2. Maintain Bilingual Parity

Keep `README.md` and `zh-CN/README.md`, as well as every category under `English/` and `zh-CN/`, structurally aligned:

- Match directory names, file sets, numbered rule headings, and `Default Rules` / `默认规则` summary items across both languages.
- Write idiomatic English and Simplified Chinese rather than literal word-for-word translations.

## 3. Keep Templates Pure and Portable

Every `AGENTS.md` template under `English/*/` and `zh-CN/*/` must work out of the box across agent tools:

- Use plain Markdown without tool-proprietary frontmatter.
- Keep shared behavioral defaults concise; do not embed project-specific commands or links to nonexistent files inside the template `AGENTS.md` files themselves.
- Put customization snippets and tool-specific setup examples in the accompanying `README.md` files.

## 4. Verify Compatibility Claims Against Official Sources

Agent tool filenames, hierarchy rules, and precedence change over time:

- Verify compatibility statements against official documentation or official repositories before adding or changing entries in the compatibility table.
- Distinguish native `AGENTS.md` support from `@AGENTS.md` imports or configuration-based filename mappings, and cite primary sources.

## 5. Preserve Links, Case Sensitivity, and Repository Hygiene

- Use exact case-sensitive relative paths (such as `Resource/cover.png`) so links work on both macOS and case-sensitive platforms like GitHub and Linux.
- Update relative `#anchor` fragments in both languages whenever section headings change.
- Never commit OS metadata files (`.DS_Store`, `Thumbs.db`, `Desktop.ini`) or sensitive data.
- Verify local links, heading anchors, bilingual structure, and repository hygiene before claiming completion.

## Default Rules

- **Review or audit request** → Analyze only; do not edit files.
- **Template or doc change** → Update `English/` and `zh-CN/` together.
- **Template `AGENTS.md` content** → Keep portable, concise, and ready to use out of the box.
- **Tool compatibility claim** → Verify and cite official docs.
- **Heading or path change** → Re-verify case-sensitive paths and `#anchor` links.
