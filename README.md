# TPRM Docs Demo Portal

The docs site for the demo. This is the **target** repo — the companion
`tprm-docs-demo-api` repo opens automated pull requests here whenever its API
changes.

- API reference lives under `hyperproof-tprm/` (generated — don't hand-edit).
- Navigation is in `sidebars.yaml`; site config in `redocly.yaml`.

## Preview locally (optional)
```bash
npm start   # npx @redocly/cli preview
```

## Where the content comes from
Everything under `hyperproof-tprm/<entity>/` is generated from the FastAPI code
in `tprm-docs-demo-api`. To change the docs, change the API code there and push —
a PR will appear here.
