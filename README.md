# SA4C-REPO

Public hosting for the SA4C signed package repository. Nothing is built here: the **SA4C-PACKAGES** repository builds and signs, then publishes the result to the `pub` branch of this repository.

| Branch | Content |
|---|---|
| `main` | This README and the docs |
| `pub` | Generated: `repo/` (signed apt repository), `bootstrap/` (bootstrap zips + signed manifest), `sa4c.gpg`, `bootstrap-ec-pub.pem`, download page. Do not edit by hand, it is force-pushed on every publish |

Served at: `https://raw.githubusercontent.com/SA4C-Hacking-Lab/SA4C-REPO/pub`

This repository must stay **public**: phones download packages without logging in.

See `docs/PUBLISHING.md` for the one-time setup.
