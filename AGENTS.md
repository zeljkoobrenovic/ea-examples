# Enterprise architecture data project

This project owns `_config/architectures/<group>/<architecture-id>/` and the
generated `docs/`. Use lowercase IDs, globally unique architecture IDs, and groups
discovered from disk. Preserve uncommitted source changes and inspect generated
changes before rebuilding.

The scripts, schemas, metamodel, templates and canonical skills belong to the
separate **ea-factory** toolkit. Run `python3 eascapes.py info` to locate it.
`eascapes.json` records its relative checkout path and pinned commit;
`EASCAPES_HOME` may override the path. After updating the toolkit checkout, run
`python3 eascapes.py pin`. Keep shared implementation changes in the toolkit; the
local `eascapes.py` only forwards commands.

Author architectures with the toolkit's `skills/new-architecture/SKILL.md`, which
walks the TOGAF ADM phases in order, and route smaller edits through
`skills/enterprise-architecture/SKILL.md`. The element types, relation types and
vocabularies are in the toolkit's `_config/_shared/ea-metamodel.json`; file shapes
are in `_config/_schema/`. In skills, source and output paths refer to this project;
`skills/`, `_templates/`, `_wiring/` and `_config/` refer to the toolkit.

```sh
python3 eascapes.py new my-architecture --group my-group
python3 eascapes.py validate my-architecture
python3 eascapes.py build my-architecture
python3 -m http.server 8000 --directory docs
```

`new` creates an empty scaffold; it never invents an organization. When an
architecture is illustrative, say so in `start/config.json` `disclaimer` and in
`_architecture/ARCHITECTURE.md`, and keep sourced facts, inferences and inventions
distinct. Templates use HTML, CSS and vanilla JavaScript; generated pages must
work as static files.
