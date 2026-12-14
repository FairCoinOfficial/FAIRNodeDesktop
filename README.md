# FAIRNode Desktop monorepo (Bun)

Workspaces:
- `packages/common` — shared types & constants
- `packages/ui` — Vite + React + Tailwind renderer
- `packages/electron` — Electron main & preload

Scripts (root):
- `bun install` — install deps & link workspaces
- `bun run dev` — Vite dev server + Electron (hot reload)
- `bun run build` — renderer build + type-check main/preload
- `bun run dist` — package app via electron-builder

Notes:
- Uses Bun everywhere (`bun`, `bunx`).
- electron-builder outputs to `dist/`. Extra resources pulled from `resources/bin/<platform>`.

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE) for the full text.

The bundled `faircoind` binaries are distributed with the FairCoin `COPYING` file (MIT License), placed next to them in the packaged app.
