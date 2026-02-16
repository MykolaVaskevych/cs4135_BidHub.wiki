# Setup Guide

## Prerequisites

| Tool | Version | Installation |
|------|---------|-------------|
| Node.js | 22 LTS | [nodejs.org](https://nodejs.org/) or via `nvm` / `fnm` |
| Java (OpenJDK) | 21 LTS | [adoptium.net](https://adoptium.net/) or via `sdkman` |
| Maven | 3.9+ | Bundled via `./mvnw` wrapper (no separate install needed) |
| Git | latest | With SSH key configured for GitHub |
| Lefthook | latest | [github.com/evilmartians/lefthook](https://github.com/evilmartians/lefthook) |
| Bruno | latest | [usebruno.com](https://www.usebruno.com/) (GUI + CLI for API testing) |
| Docker | latest | [docker.com](https://www.docker.com/) (optional, for containerised runs) |

### Version Managers (optional)

| Tool | Purpose |
|------|---------|
| `nvm` / `fnm` | Node.js version switching |
| `sdkman` | JDK version switching (Linux/macOS) |
| `jenv` | JDK switching (macOS) |
| `archlinux-java` | JDK switching (Arch Linux) |

## Clone the Project
```bash
# Clone with submodules (recommended)
git clone --recurse-submodules git@github.com:MykolaVaskevych/cs4135_BidHub.git
cd cs4135_BidHub

# Or if already cloned without submodules
git submodule update --init --recursive
```

## Install Git Hooks
```bash
# In the parent repo root
lefthook install
```

This sets up automatic submodule updates on `post-checkout` and `post-merge`.

## Running the Frontend
```bash
cd cs4135_frontend
npm install
npm run dev
```

The dev server starts at **http://localhost:5173** with hot module replacement.

### Frontend Commands

| Command | Description |
|---------|-------------|
| `npm run dev` | Start Vite dev server |
| `npm run build` | Production build to `dist/` |
| `npm run preview` | Preview production build locally |
| `npm run lint` | Run ESLint |
| `npm run lint:fix` | Auto-fix ESLint issues |
| `npx playwright test` | Run E2E tests |

## Running the Backend
```bash
cd cs4135_backend
./mvnw spring-boot:run
```

The API starts at **http://localhost:8080**. By default, it uses an in-memory H2 database (no setup required).

### Backend Commands

| Command | Description |
|---------|-------------|
| `./mvnw spring-boot:run` | Start the application |
| `./mvnw test` | Run unit tests |
| `./mvnw spotless:check` | Check code formatting |
| `./mvnw spotless:apply` | Auto-fix code formatting |
| `./mvnw clean package` | Build JAR |

## Code Formatting

### Backend — Spotless + Google Java Format

Spotless runs automatically in CI. To check/fix locally:
```bash
cd cs4135_backend
./mvnw spotless:check   # check for violations
./mvnw spotless:apply   # auto-format
```

### Frontend — ESLint
```bash
cd cs4135_frontend
npm run lint       # check for violations
npm run lint:fix   # auto-fix
```

## API Testing with Bruno

API collections are stored in the `docs/` or `bruno/` folder (if configured). To run API tests:

1. Open Bruno GUI and import the collection
2. Or run from CLI:
```bash
npx @usebruno/cli run --env dev
```

## Working with Submodules

### Making Changes in a Submodule
```bash
cd cs4135_frontend   # or cs4135_backend
git checkout development
# make changes...
git add .
git commit -m "your message"
git push origin development
```

### Updating the Parent Repo

After committing in a submodule, update the parent pointer:
```bash
cd ..   # back to parent repo root
git add cs4135_frontend   # or cs4135_backend
git commit -m "Update frontend submodule"
git push origin development
```

### Pulling Latest (All Repos)
```bash
git pull --recurse-submodules
git submodule update --remote --merge
```

## Deployment

Create a PR from `development` → `main`. CI must pass before merge.
```bash
gh pr create --base main --head development
```