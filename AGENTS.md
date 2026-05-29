# AGENTS.md

Guidance for AI agents working in this repository.

## Project status

**mydream** is currently a greenfield stub. The only tracked file is `README.md` (`# mydream`). There is no application source, dependency manifest, Docker config, or test suite yet.

## Cursor Cloud specific instructions

### Services

| Service | Required | Notes |
|---------|----------|-------|
| *(none)* | — | No dev servers, databases, or background processes are defined in this repo |

### Dependencies

No language runtime or package manager is pinned by the repository. Nothing needs to be installed for day-to-day work until manifests (e.g. `package.json`, `requirements.txt`) are added.

### Lint / test / build / run

Not applicable until application code and tooling are committed. When those exist, document the standard commands here and in `README.md`.

### Gotchas

- Do not assume a stack (Node, Python, etc.) until manifests appear in the repo.
- End-to-end or “hello world” demos require implementing an application first.
