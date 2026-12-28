# uru-web-2 — agent guide

Org profile repo for uru-web-2 (Web 2 course (URU): final project and servlet exercises). The public profile page is rendered at
`https://github.com/orgs/uru-web-2` from `profile/README.md` — the only content
file. The rest is rsk scaffolding for the pinned skills (token-economy, unslop).

## Commands

- None — nothing to build, test or lint. After pushing, verify the rendered
  page at `https://github.com/orgs/uru-web-2`.

## Layout

- `profile/README.md`: the only content file; GitHub renders it as the org page.
- `.rsk/`: rsk manifest and generated digest; `CLAUDE.md`, `opencode.json`,
  `.mcp.json` and `.agents/` import it.

## Conventions

- Link only public repos; name private ones in prose without links.
- Keep the README in sync with the org's repo list, descriptions and topics.
- A root `README.md` does not render; only `profile/README.md` does.

## Boundaries

- Ask first: org description, topics, repo visibility changes.
- Never: commit the `.agents/skills/` symlinks (machine-specific, gitignored).
