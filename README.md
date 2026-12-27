# EA examples

Example enterprise architectures built with **ea-factory**, a TOGAF-inspired
architecture-as-code toolkit. Each example keeps its source JSON, organized by
ADM phase, together with an architecture brief. The schemas, the metamodel,
the templates, the generators and the authoring skills live in the separate
**ea-factory** repository.

| Architecture | Group | Description |
| --- | --- | --- |
| [Odido](_config/architectures/telecom/odido/_architecture/ARCHITECTURE.md) | telecom | Illustrative TOGAF-style EA for a Dutch converged telecom operator consolidating three BSS stacks, 2026-2029 |
| [BUX](_config/architectures/financial-services/bux/_architecture/ARCHITECTURE.md) | financial-services | Illustrative TOGAF-style EA for a Dutch neobroker integrating into the ABN AMRO group, 2026-2029 |
| [ABN AMRO Group Platforms](_config/architectures/financial-services/abn-amro-group/_architecture/ARCHITECTURE.md) | financial-services | Small illustrative EA of the shared platforms a banking group offers its subsidiaries, 2026-2030; the group-side counterpart of BUX |
| [Adobe](_config/architectures/software/adobe/_architecture/ARCHITECTURE.md) | software | Illustrative EA of one shared foundation under Adobe's four enterprise product families, 2026-2029; the portfolio view beside the Adobe productscapes |

The examples are illustrative. They use public facts as framing and invent the
internal architecture. Each brief says which is which.

## Build the examples

You need Python 3.10+. Nothing needs to be installed, and no API key is
required. Put the two repositories next to each other:

```text
workspace/
  ea-factory/
  ea-examples/
```

From `ea-examples`, run:

```sh
python3 eascapes.py list
python3 eascapes.py validate --all
python3 eascapes.py build --all
python3 -m http.server 8000 --directory docs
```

Then open <http://localhost:8000/>. The site has a catalog of architectures. For
each architecture it has a start page with the ADM cycle, one page per phase
(Preliminary, Vision, Business, Data, Applications, Technology, Roadmap,
Governance) and one page per repository element.

To work on one architecture:

```sh
python3 eascapes.py validate odido --strict
python3 eascapes.py stats odido
python3 eascapes.py build odido --sections applications elements
```

If your toolkit checkout is in another location, set `EASCAPES_HOME` to its
path. When `eascapes.json` records a revision, the launcher checks that the
toolkit is at that commit. Set `EASCAPES_ALLOW_UNPINNED=1` only when you are
deliberately testing toolkit changes.

## Related views

The Odido architecture is the portfolio-centric view of Odido. Its customer-centric
view is the Odido domain in **productscape-examples**. **unified-architecture-examples** links
the two and checks both against (synthetic) evidence. It reads the site built
here, `docs/telecom/odido/repository.js`, so rebuild Odido before rebuilding the
unified architecture.

## Create or extend an architecture

```sh
python3 eascapes.py new my-architecture --group my-group --name "My Architecture"
python3 eascapes.py skills --target .agents/skills
```

Ask your coding assistant to use the installed `new-architecture` skill. It works
through the ADM phases in order and fills the new source tree. `new` only creates
an empty scaffold: it never researches or invents an organization. Run
`python3 eascapes.py info` to find the toolkit's metamodel, schemas and skills.
