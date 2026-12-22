# The Research Ledger skill for AI assistants

This plugin lets AI assistants such as Claude and ChatGPT find, fetch and cite
figures from [The Research Ledger](https://theresearchledger.com), an
independent open-data site on who does UK research and who funds it. It covers
autism research in the UK, animal research and non-animal methods, and UK
nutrition.

The skill runs no code of its own and needs no API key or account. It is a
short set of instructions that tells the assistant where the site's data index
and data files are, how to report figures with their original sources, and how
to keep to the site's editorial principles.

## Install

Claude app: in Settings, open the plugin or skills settings, add a marketplace
from `vshepherd/research-ledger-skills`, then install
"The Research Ledger".

Claude Code:

```
/plugin marketplace add vshepherd/research-ledger-skills
/plugin install research-ledger@research-ledger-skills
```

Codex:

```
codex plugin marketplace add vshepherd/research-ledger-skills
codex plugin add research-ledger@research-ledger-skills
```

Other agents: copy `plugins/research-ledger/skills/research-ledger/` into the
agent's skills folder.

Start a new chat after installing.

## Licence

The Research Ledger's own compilations are shared under CC BY 4.0. Figures that
come from other organisations keep the licence their producers set; please
credit those producers when you reuse them.

## Corrections

Write to editor@theresearchledger.com.
