## graphify

`/graphify` turns this repo into a knowledge graph in `graphify-out/` (local-only, not committed). `.claude/hooks/session-start.sh` installs it from https://github.com/Graphify-Labs/graphify.

- For codebase or architecture questions, when `graphify-out/graph.json` exists, first run `graphify query "<question>"` (or `graphify path "<A>" "<B>"` / `graphify explain "<concept>"`)
- If there is no graph, read the files directly: the site is one page, `index.html`. Build a graph only when the user asks (`/graphify .`)
