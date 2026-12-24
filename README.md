# backstage-templates

[Русская версия](README_RUS.md)

Backstage templates for new as-platform services. A new service gets CI/CD and security checks from the start.

## Quickstart

Pick a template in the portal. To test the templates locally:

```bash
npm ci
npm test
```

## Features

- **Stacks:** Go, FastAPI, React and a monorepo.
- **Registration:** creates the repository and adds it to the catalog.
- **Deploy:** opens a pull request to the GitOps repository.

## Usage

Set these secrets in every new repository by hand: `ZOT_USER`, `ZOT_PASSWORD`, `COSIGN_PRIVATE_KEY`, `COSIGN_PASSWORD`, `PLATFORM_TOKEN`.

## Structure

```text
.
├── scaffolder
│   ├── back-go/template.yaml        # Go backend service
│   ├── back-python/template.yaml    # Python backend service (FastAPI)
│   ├── front-react/template.yaml    # React frontend (Vite, TypeScript)
│   └── monorepo/template.yaml       # API (Go or Python) and React frontend in one repository
├── skeletons
│   ├── back-go/                     # Go service skeleton
│   ├── back-python/                 # Python service skeleton
│   ├── front-react/                 # React skeleton and its static server
│   ├── monorepo/                    # root of the monorepo: ci.yml, README, catalog
│   ├── _shared/ci/                  # ci.yml and renovate.json shared by the service templates
│   └── _shared/platform-pr/         # values.yaml for the pull request to k3s
├── scripts                          # render.mjs, check-rendered.sh
└── tests                            # fixtures and npm test
```

## License

[MIT](LICENSE)
