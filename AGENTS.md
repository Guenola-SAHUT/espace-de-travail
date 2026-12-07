# AGENTS.md

This is the **workspace** of Guénola SAHUT (guenola-sahut.fr), a French painter of oil, watercolour and sanguine who also teaches painting workshops. It gathers the repositories of the [Guenola-SAHUT](https://github.com/Guenola-SAHUT) organisation as Git submodules and contains no code of its own. Each submodule has its own `AGENTS.md`: follow that file when working inside a submodule.

## Layout

| Submodule | Repository | Owns |
| --- | --- | --- |
| `website/` | Guenola-SAHUT/website | The website: Astro, GitHub Pages. Replaces the former Odoo website |
| `identite/` | Guenola-SAHUT/identite | Visual identity: logo, palette, cards, invitations, flyers, and the scripts that generate them |
| `oeuvres/` | Guenola-SAHUT/oeuvres | Catalogue of the artwork: metadata, declarative photograph corrections, web images |
| `formulaire/` | Guenola-SAHUT/formulaire | Contact form service and SMTP delivery |

The original photographs, scans and documents are in `/home/alix_anneraud/Documents/Guénola SAHUT` (13 GB), outside every repository.

## Commands

- `git submodule update --init`: fetches the submodules.
- `git submodule update --remote`: moves every submodule to the latest commit of its `main` branch; then commit the new pointers here (`chore: update the submodules`). Dependabot opens the same update weekly.

## Rules

- Change code in the submodule's own repository: commit and push there first, then commit the new pointer here.
- Commit directly on `main`. Messages follow Conventional Commits (`chore(website): ...`), in English. Do not mention AI tools or assistants, and add no `Co-Authored-By` or "Generated with" lines.
- User-facing content is in French; never use the em dash or the en dash (the long dashes).
- Never commit the original photographs or anything from `Contacts/` or `Devis & Factures/`: they are heavy or hold private client data.
- Do not use `/tmp`. Put scratch files in `~/.cache/guenola-sahut-scratch/`.
