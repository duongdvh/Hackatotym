<p align="right"><a href="./README.md"><img alt="Tiếng Việt" src="https://img.shields.io/badge/VN-Ti%E1%BA%BFng%20Vi%E1%BB%87t-138c78?style=for-the-badge"></a> <a href="./README.en.md"><img alt="English" src="https://img.shields.io/badge/EN-English-355d91?style=for-the-badge"></a></p>

# Hiệu ứng Trái Tim
<p align="center"><strong>Interactive browser greeting cards and heart effects.</strong></p>
<p align="center">[Visit website](https://duongdvh.github.io/HieuUngTraiTym/) · [GitHub](https://github.com/duongdvh/HieuUngTraiTym)</p>
<p align="center"><img src="images/figure.svg" alt="Hiệu ứng Trái Tim" width="880"></p>
<p align="center"><sub>Existing illustration from this project.</sub></p>

| Highlight | Details |
|---|---|
| 01 | Personalized card |
| 02 | Canvas effects |
| 03 | Heart variations |

---


Interactive browser greeting cards and heart effects.

## Features
- Personalized card
- Canvas effects
- Heart variations

## Getting started
Open [the project website](https://duongdvh.github.io/HieuUngTraiTym/).

Read the [detailed guide](README.md) for configuration and privacy limitations.


---

## Detailed English guide

## About

HieuUngTraiTym is a browser based collection of greeting cards and heart effects. It includes the name-personalized greeting page, the Yeu pink heart with particles, and the Tym full-screen Canvas animation.

## Use

1. Open the [main page](https://duongdvh.github.io/HieuUngTraiTym/) to enter a name and view the personalized card.
2. Choose either additional effect from the main page, or open [Yeu](https://duongdvh.github.io/HieuUngTraiTym/Yeu/) and [Tym](https://duongdvh.github.io/HieuUngTraiTym/Yeu/tym/) directly.
3. No installation or build is required; this is a static website.

## Structure

- `index.html`, `heart.html`, `css/`, and `images/`: the existing HieuUngTraiTym greeting page.
- `Yeu/index.html`: the pink heart and particle animation.
- `Yeu/tym/index.html`: the Tym Canvas effect.

## Customize

- Edit the form and page links in `index.html`; form styling is in `css/styles.css`.
- Change each effect, colors, or message in its corresponding HTML file.


## Naming and commit conventions

These notes describe the current structure and suggest a consistent approach for new changes; existing file names and history are not automatically renamed or rewritten.

### Naming

- Preserve the case-sensitive `Yeu/index.html`, `Yeu/tym/index.html`, and `css/styles.css` paths and existing links.
- Prefer descriptive names for new files and folders; use lowercase kebab-case where appropriate, without overriding framework conventions or existing Python/module names. Paths are case-sensitive; update references if a rename is necessary.
- New branch names may describe their purpose, e.g. `feat/short-description` or `fix/short-description`; keep the existing default branch.

### Commits

Recent history mainly uses direct English descriptions. Use a concise imperative subject for new commits, e.g. `Add image preview`, `Fix mobile layout`, `Update setup guide`; do not rewrite existing history.

- Keep each commit focused; inspect `git status`, `git diff`, and `git diff --cached`, then run the checks relevant to the change.
- Never commit secrets, real `.env` files, private data, or unnecessary generated files. Check third-party licenses and retain required notices and attribution.
- Add a `Co-authored-by: Name <email>` trailer only for a real consenting co-author; do not rewrite shared history. On GitHub use **Commit changes…**, or stage specific files and use `git commit -m "Describe the change"`.
