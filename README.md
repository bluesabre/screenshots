screenshots
===========

Screenshot repository for use with AppStream/AppData, built with [Hugo](https://gohugo.io/).

Each project lives under `content/` as a page bundle (an `index.md`/`_index.md`
alongside its screenshots). Image URLs mirror the old directory structure
exactly (e.g. `https://screenshots.bluesabre.org/catfish/catfish.png`), since
they're referenced directly from AppData files in other repositories — don't
rename or move existing images without updating those references too.

## Running the site locally

You will need [Hugo](https://gohugo.io/) (extended edition, v0.160.1).

```sh
hugo server
```

Then open `http://localhost:1313/` in your browser.

### Using distrobox

If you use [distrobox](https://distrobox.it/), a manifest is provided to spin
up an Ubuntu 24.04 container with the exact Hugo extended version used by CI
([`distrobox.ini`](distrobox.ini)):

```sh
distrobox assemble create --file distrobox.ini
distrobox enter screenshots-bluesabre-org
hugo server
```

## Repository structure

```
content/        Project pages and screenshots (Hugo page bundles)
layouts/        Custom Hugo templates
static/         Static assets (favicon, CNAME)
scripts/        Screenshot positioning scripts for Greybird
hugo.toml       Site configuration
```
