<h1 align="center"><a href="https://www.guenola-sahut.fr/">Guénola SAHUT</a> : espace de travail</h1>

Workspace of [Guénola SAHUT](https://www.guenola-sahut.fr/), painter: every repository of the project, as Git submodules pinned to a known commit.

| Submodule | Repository | Content |
| --- | --- | --- |
| `website/` | [Guenola-SAHUT/website](https://github.com/Guenola-SAHUT/website) | Website (Astro, GitHub Pages) |
| `identite/` | [Guenola-SAHUT/identite](https://github.com/Guenola-SAHUT/identite) | Visual identity: logo, palette, business cards, invitations, workshop flyers |
| `oeuvres/` | [Guenola-SAHUT/oeuvres](https://github.com/Guenola-SAHUT/oeuvres) | Catalogue of the artwork: metadata, photograph corrections, web images |
| `formulaire/` | [Guenola-SAHUT/formulaire](https://github.com/Guenola-SAHUT/formulaire) | Contact form service and SMTP delivery |

## Get started

```sh
git clone --recurse-submodules https://github.com/Guenola-SAHUT/espace-de-travail.git
cd espace-de-travail
```

In an existing clone, `git submodule update --init` fetches the submodules, and `git submodule update --remote` moves them to the latest commit of their `main` branch (then commit the new pointers here).

Each repository is built and released on its own; see its README.

## About

Artwork, photographs of artwork and visual identity: all rights reserved to Guénola SAHUT. Code: [Alix ANNERAUD](https://alix.anneraud.fr/).
