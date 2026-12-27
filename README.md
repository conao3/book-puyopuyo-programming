<p align="center"><img src="docs/assets/banner.png" alt="book-puyopuyo-programming: Puyo Puyo Programming book examples rebuilt with React, TypeScript and Vite" width="880"></p>
<p align="center"><strong>Puyo Puyo Programming book examples rebuilt with React, TypeScript and Vite</strong></p>
<p align="center"><a href="https://github.com/conao3/book-puyopuyo-programming/actions/workflows/ci.yml"><img src="https://github.com/conao3/book-puyopuyo-programming/actions/workflows/ci.yml/badge.svg?branch=master" alt="CI"></a> <a href="LICENSE_APACHE_2_0"><img src="https://img.shields.io/github/license/conao3/book-puyopuyo-programming" alt="License"></a> <a href="https://github.com/conao3/book-puyopuyo-programming/stargazers"><img src="https://img.shields.io/github/stars/conao3/book-puyopuyo-programming?style=flat" alt="GitHub stars"></a></p>
<p align="center"><a href="#quick-start">Quick Start</a> | <a href="#stages">Stages</a> | <a href="#tech-stack">Tech Stack</a> | <a href="#license">License</a></p>

Following the Puyo Puyo Programming book exercises in a modern typed React environment requires organizing each stage cleanly with routing and reproducible tooling. `book-puyopuyo-programming` reimplements the book's progressive stages (`stage01` through `stage05`) using React 19, TypeScript, Vite 8, React Router 7, Tailwind CSS 4, and Biome.

## Quick Start

Requires Node.js >=26 and `pnpm`. Dependencies are managed with `pnpm`, and the dev server runs via `make` or `pnpm exec vite`:

```bash
git clone https://github.com/conao3/book-puyopuyo-programming.git
cd book-puyopuyo-programming
pnpm install
make dev
```

You can also invoke Vite directly:

```bash
pnpm exec vite
```

## Stages

Open the local Vite URL in your browser and switch between stages via React Router:

- `stage01` through `stage05`: incremental Puyo Puyo Programming book stages implemented as isolated routes so you can inspect and run each step side by side.

## Tech Stack

- **UI and routing**: React 19, TypeScript, and React Router 7.
- **Styling and bundling**: Tailwind CSS 4 and Vite 8.
- **Formatting and linting**: Biome.
- **Runtime**: Node.js >=26 with `pnpm`.

## License

Source code is licensed under the [Apache License 2.0](LICENSE_APACHE_2_0).
Puyo Puyo Programming assets and materials are subject to the [SEGA Puyo Puyo Programming Terms of Use](LICENSE_SEGA.txt).
