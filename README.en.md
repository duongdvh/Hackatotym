<div align="right">
  <a href="README.md"><img src="https://img.shields.io/badge/Tiếng_Việt-red" alt="Tiếng Việt"></a>
  <a href="README.en.md"><img src="https://img.shields.io/badge/English-blue" alt="English"></a>
</div>

# HieuUngTraiTym

Personalized greeting cards and interactive browser heart effects.


## Demo

<p align="center"><img src="images/figure.svg" width="880" alt="HieuUngTraiTym"></p>

Existing project illustration, not a screenshot.

[Open demo / view releases](https://duongdvh.github.io/HieuUngTraiTym/)

## Table of contents

- [Introduction](#introduction)
- [Features](#features)
- [Technology](#technology)
- [System requirements and installation](#system-requirements-and-installation)
- [Usage](#usage)
- [Configuration](#configuration)
- [Directory structure](#directory-structure)
- [Testing](#testing)
- [Roadmap](#roadmap)
- [Contributing](#contributing)
- [FAQ](#faq)
- [License and contact](#license-and-contact)

## Introduction

For anyone who wants to create a personal greeting and enjoy heart effects in a browser.

## Features

- Greeting personalized by recipient name.
- Yeu: pink heart and particles.
- Tym: full-screen Canvas animation.

## Technology

HTML, CSS, JavaScript, Canvas 2D.

## System requirements and installation

Requires a modern browser; no npm or build. For a local HTTP preview, install Git and Python 3, then run:

```bash
git clone https://github.com/duongdvh/HieuUngTraiTym.git
cd HieuUngTraiTym
python -m http.server 8080
```

Open http://localhost:8080/. On Windows, use `py -m http.server 8080` if needed.

## Usage

Open the home page, enter a name and view the card. Select [Yeu](https://duongdvh.github.io/HieuUngTraiTym/Yeu/) or [Tym](https://duongdvh.github.io/HieuUngTraiTym/Yeu/tym/) for other effects.

## Configuration

Edit the form and links in `index.html`, styling in `css/styles.css`, and colors/messages in the relevant HTML. No backend configuration.

## Directory structure

- `index.html`
- `heart.html`
- `css/`
- `images/`
- `Yeu/index.html`
- `Yeu/tym/index.html`

## Testing

Open the UI on desktop and mobile, exercise the primary flow, inspect console and asset paths.

## Roadmap

[CẦN BỔ SUNG] — official roadmap not confirmed.

## Contributing

Dedicated `CONTRIBUTING.md`: [CẦN BỔ SUNG]. Open an issue or PR, keep the scope focused, verify changes and do not commit tokens or private data.

## FAQ

**Is a server required?** No; static pages work via GitHub Pages. Preserve case-sensitive paths.

## License and contact

See the terms and scope in the [existing LICENSE](LICENSE). This documentation does not modify licensing or asset rights.

Repository owner / contact: [@duongdvh](https://github.com/duongdvh). Report issues via [Issues](https://github.com/duongdvh/HieuUngTraiTym/issues).

**Detailed documentation before standardization:** [README.en.md](https://github.com/duongdvh/HieuUngTraiTym/blob/c396a7424e19ce7b354ff0cb6fe831cc94d0cbf7/README.en.md). Retained for advanced instructions and prior conventions; recheck against current source.
