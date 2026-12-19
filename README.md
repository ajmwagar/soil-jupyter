# Soil Jupyter

Jupyter kernels, journals, notebooks, and notebook execution evidence for
[Soil](https://github.com/ajmwagar/soil).

This repository was split out of `ajmwagar/soil` so the canonical language
repository stays focused on the compiler, standard library, WIT contracts,
examples, tests, and site. Soil remains the single source of truth for the
language and libraries; this repository pins it as the `soil/` submodule and
exposes the canonical paths (`core/`, `std/`, `lib/`, `packages/`, `tools/`,
`spores/`, `tests/`, `wit/`) through symlinks so existing notebook kernels,
journal manifests, and scripts keep their original layout.

## Layout

| Path | What it is |
|---|---|
| `integrations/jupyter/` | Soil and Loam Jupyter kernels, launch/install helpers, examples, journals, tests |
| `artifacts/` | Executed journal evidence, browser qualification output, screenshots, and media |
| `scripts/` | Journal/notebook generators, renderers, qualifiers, and browser checks |
| `docs/receipts/` | Journal execution receipts moved from the Soil repository |
| `docs/libraries/` | Symlink to the Soil library reference in `soil/docs/libraries` |
| `data/observatory/` | Captured Project Analytics and Fleet Observatory snapshots |
| `journals-runtime.tend.soil` | Tend manifest for the Journals runtime and libraries |
| `tend.lock.json`, `tend.context.soil` | Verified Tend lock/context for the Journals runtime |
| `soil/` | Pinned `ajmwagar/soil` submodule |

## Getting started

```sh
git submodule update --init --recursive
python3 integrations/jupyter/journals/verify.py
sh integrations/jupyter/journals/ci.sh
```

The `journals` GitHub workflow runs the notebook language gate, journal tests,
and catalog verification.

## Relationship to Soil

- Soil owns the language, compiler, runtime contracts, standard libraries,
  package manifests, and core tooling.
- This repository owns Jupyter integration, journal notebooks, notebook
  execution evidence, and journal qualification tooling.
- Do not copy Soil library source here; update the `soil/` submodule pin instead.
