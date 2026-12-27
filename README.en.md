# RefactorScore

![.NET 8](https://img.shields.io/badge/.NET-8.0-512BD4) ![Vue 3](https://img.shields.io/badge/Vue-3-42B883) ![MongoDB](https://img.shields.io/badge/MongoDB-47A248) ![Ollama](https://img.shields.io/badge/LLM-Ollama-000000) ![MIT](https://img.shields.io/badge/license-MIT-blue)

[Português](README.md) | **English**

RefactorScore uses AI to analyze the commits of a Git repository and shows how code quality changes over time, based on the principles of *Clean Code* by Robert C. Martin (Uncle Bob).

It does more than point out problems. For each file it gives justified scores, suggests a fix and **names the chapter of the book that explains the concept**.

## Why it exists

Many people starting out in programming have no access to a mentor. RefactorScore began as a study project (a final degree project in Information Systems at UNESP, Brazil) to help fill that gap: developers see where they slip most, how to fix it and what to study next.

For anyone following a project, the commit-level view shows how quality evolves.

## The 5 pillars

Each file gets a score from 1 to 10 on each pillar. The overall score is the average of the five.

| Pillar | What it checks | Suggested reading (*Clean Code*) |
| --- | --- | --- |
| Variable names | Clear, consistent names | Ch. 2: Meaningful Names |
| Function size | Small functions with a single focus | Ch. 3: Functions |
| Comments | Code that explains itself without needless comments | Ch. 4: Comments |
| Cohesion | Classes and methods with a single responsibility | Ch. 10: Classes |
| Dead code | Redundant or unused code | Ch. 17: Smells and Heuristics |

After scoring, the AI writes up to 3 suggestions focused on the weakest pillars. Each has a description, priority, difficulty and study material. The analysis text is generated in Portuguese.

## How it works

```mermaid
flowchart LR
    A[Git repository] --> B[.NET 8 Worker]
    B <--> C[Local LLM - Ollama]
    B --> D[(MongoDB)]
    D --> E[Node.js API]
    E --> F[Vue 3 dashboard]
```

1. The **Worker** reads the repository's commits and picks out the source files.
2. Each file goes to the **LLM**, which returns scores, justifications and suggestions.
3. Results are stored in **MongoDB**. Commits already analyzed are not processed again.
4. The **API** feeds the **dashboard**, with statistics, charts and details by commit and by project.

By default the model runs on your machine, so **the analyzed code never leaves it**.

## Tech stack

| Part | Technologies |
| --- | --- |
| Worker | C#, .NET 8, Clean Architecture, DDD, LibGit2Sharp, Serilog, health checks |
| AI | Ollama with `qwen2.5-coder:7b` |
| Data | MongoDB |
| API | Node.js, TypeScript, Express |
| Dashboard | Vue 3, TypeScript, Pinia, Vue Router, Chart.js |
| Tests | xUnit, NSubstitute, FluentAssertions, Bogus, Testcontainers |

## Running it

**Requirements:** [.NET 8 SDK](https://dotnet.microsoft.com/download/dotnet/8.0), Docker, Node.js 20.19+ and, ideally, an NVIDIA GPU. Without one, remove the `deploy` section of the `ollama` service in `docker-compose.yml`; analysis will be much slower.

**1. Start MongoDB and Ollama and download the model**

```bash
git clone https://github.com/GustavoCarvalho25/RefactorScore.git
cd RefactorScore/Backend/Worker
docker compose up -d
docker exec refactorscore-ollama ollama pull qwen2.5-coder:7b-instruct
```

**2. Choose the repository and start the Worker**

In `src/RefactorScore.WorkerService/appsettings.json`, point `Git:RepositoryPath` to the repository you want to analyze. `Ollama:Model` must match the model you downloaded.

```bash
dotnet run --project src/RefactorScore.WorkerService
```

The Worker analyzes commits from the last 400 days and repeats the cycle every hour.

**3. Start the API** (in another terminal, from the project root)

```bash
cd Backend/API
cp .env.example .env
npm install
npm run dev
```

In `.env`, use the credentials from `docker-compose.yml`:

```env
MONGODB_URI=mongodb://admin:admin123@localhost:27017/?authSource=admin
```

**4. Start the dashboard** (in another terminal, from the project root)

```bash
cd Front/refactor-score-frontend
npm install
npm run dev
```

Open <http://localhost:5173>. The credentials above are for local development only.

## Tests

```bash
cd Backend/Worker
dotnet test
```

Integration tests use Testcontainers, so Docker must be running.

## Using another AI model

The domain only knows the `ILLMService` interface. There are two options:

- **Another Ollama model:** change `Ollama:Model` in `appsettings.json`.
- **Another provider, such as a commercial API:** implement `ILLMService` and register the class in `InfrastructureServiceExtensions`. The rest of the system stays the same.

This extension point is what allows the same analysis to run in a corporate setting with larger models.

## Structure

```
Backend/
  Worker/   commit analysis (.NET 8): src/ and tests/
  API/      reads the results (Node.js)
Front/
  refactor-score-frontend/   dashboard (Vue 3)
```

More detail, in Portuguese: [Worker](Backend/Worker/README.md), [API](Backend/API/README.md) and [dashboard](Front/refactor-score-frontend/README.md).

## Limits

Scores come from a language model: they can vary and contain mistakes. Use them to support study and code review, not to replace either.

## Authors

- [Gustavo Carvalho](https://github.com/GustavoCarvalho25)
- [Cauet Menezes](https://github.com/Cauet-Menezes)

[MIT](Backend/Worker/LICENSE) license.
