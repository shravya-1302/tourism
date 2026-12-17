# tourism
# Tourism – AI & Blockchain Smart Tourism Platform

## Tech Stack

| Component | Technology |
|---|---|
| Frontend | React.js + Vite |
| Backend | Node.js + Express.js |
| Database | MongoDB |
| Database Containerization | Docker |
| Blockchain | Solidity + Hardhat |
| AI Services | Python + FastAPI |
| Maps | Google Maps API |
| Weather | Weather API |
| Translation | Translation API |
| Version Control | Git + GitHub |

## Project Structure

```text
tourism/
│
├── frontend/
├── backend/
├── blockchain/
├── ai/
│   ├── recommendations/
│   ├── chatbot/
│   └── translation/
│
├── docs/
├── .env.example
├── .gitignore
├── .dockerignore
├── docker-compose.yml
└── README.md
```

## Prerequisites

Install the following before starting:

- Git
- Node.js (LTS)
- Python 3
- Docker Desktop
- VS Code

Verify installations:

```bash
git --version
node --version
npm --version
python --version
docker --version
docker compose version
```

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/shravya-1302/tourism.git
cd tourism
```

### 2. Configure environment variables

Create your local `.env` file:

**Windows PowerShell:**

```powershell
Copy-Item .env.example .env
```

**Linux / macOS:**

```bash
cp .env.example .env
```

Update the values in `.env` according to your local setup.

Never commit `.env` or expose API keys and passwords.

### 3. Start Docker Desktop

Make sure Docker Desktop is running.

Check Docker:

```bash
docker info
```

### 4. Start MongoDB

```bash
docker compose up -d
```

Check running containers:

```bash
docker compose ps
```

View MongoDB logs:

```bash
docker compose logs -f mongodb
```

### 5. Stop Docker

```bash
docker compose down
```

To rebuild containers after Docker configuration changes:

```bash
docker compose up -d --build
```

**Note:** MongoDB data is persisted through the Docker volume `mongodb_data`. Do not use `docker compose down -v` unless you intentionally want to delete the database volume.

---

## GitHub Collaboration Workflow

All contributors must follow the branch-based workflow.

### 1. Get the latest code

Before starting work:

```bash
git checkout main
git pull origin main
```

### 2. Create your own feature branch

Never work directly on `main`.

```bash
git checkout -b feature/your-module-name
```

Examples:

```bash
git checkout -b feature/frontend
git checkout -b feature/backend
git checkout -b feature/blockchain
git checkout -b feature/ai-chatbot
```

### 3. Make your changes

Develop your assigned module and test it locally.

Check changed files:

```bash
git status
```

### 4. Commit your changes

```bash
git add .
git commit -m "Describe your changes"
```

### 5. Push your branch

```bash
git push -u origin feature/your-module-name
```

### 6. Create a Pull Request

1. Open the GitHub repository.
2. Select Compare & Pull Request.
3. Set the base branch to `main`.
4. Set the compare branch to your feature branch.
5. Submit the Pull Request.
6. Wait for review and approval before merging.

### 7. Update your local repository

After changes are merged into `main`:

```bash
git checkout main
git pull origin main
```

If your dependencies or Docker configuration changed:

```bash
docker compose up -d --build
```

---

## Common Troubleshooting

### Docker is not running

Error: Cannot connect to the Docker daemon.

Solution:
- Open Docker Desktop.
- Wait until Docker Engine is running.
- Retry `docker info`.

### Port 27017 is already in use

Another MongoDB instance may already be using the port.

Solution:
- Stop the other MongoDB service, or
- Change the host port mapping in `docker-compose.yml`.

### MongoDB container is not starting

Check logs:

```bash
docker compose logs mongodb
```

Check container status:

```bash
docker compose ps -a
```

### Environment variables are missing

Make sure `.env` exists in the project root.

```powershell
Copy-Item .env.example .env
```

### Git says there are merge conflicts

Run:

```bash
git status
```

Open the conflicting files, resolve the conflicts, then:

```bash
git add .
git commit -m "Resolve merge conflicts"
```

### Local changes prevent pulling

Save your work first by committing it, or temporarily stash it:

```bash
git stash
git pull origin main
git stash pop
```

Resolve any conflicts if necessary.

### Docker containers are behaving unexpectedly

Restart the services:

```bash
docker compose down
docker compose up -d --build
```

Avoid deleting Docker volumes unless you intentionally want to remove stored database data.

---

## Important Rules for Contributors

- Never push directly to `main`.
- Always pull the latest changes before creating a feature branch.
- Use meaningful branch names and commit messages.
- Never commit `.env`, passwords, API keys, or private keys.
- Do not modify another contributor's module without coordination.
- Test your changes before creating a Pull Request.
- Inform the team before changing shared Docker or database configurations.

## Development Status

**Status:** Initial Development

Individual modules and services will be integrated progressively.

---

**Repository:** https://github.com/shravya-1302/tourism
