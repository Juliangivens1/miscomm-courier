## graphify

`/graphify` turns this repo into a knowledge graph in `graphify-out/` (local-only, not committed). `.claude/hooks/session-start.sh` installs it from https://github.com/Graphify-Labs/graphify.

- For codebase or architecture questions, when `graphify-out/graph.json` exists, first run `graphify query "<question>"` (or `graphify path "<A>" "<B>"` / `graphify explain "<concept>"`)
- If there is no graph, read the files directly: the site is one page, `index.html`. Build a graph only when the user asks (`/graphify .`)

## Skills go to the whole account

The user wants every skill made here available across their Claude account. Whenever a skill is created, installed or changed in this project:

- Package it as a plugin: a zip named `<name>.plugin` with `.claude-plugin/plugin.json` and `skills/<skill>/SKILL.md` inside. Leave out secrets, caches and tests. Raise the version when updating an existing plugin.
- `watch`, `agent-reach` and `find-skills` belong to the `miscomm-skills` plugin. Keep its name and include all of its skills each time, because saving replaces the old copy.
- Send the file with SendUserFile and ask the user to press "Save plugin" on its card. It is not in their account until they do.
- Say which programs or network access the skill needs, since saving it does not install those elsewhere.
