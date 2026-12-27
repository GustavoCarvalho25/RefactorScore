# RefactorScore

![.NET 8](https://img.shields.io/badge/.NET-8.0-512BD4) ![Vue 3](https://img.shields.io/badge/Vue-3-42B883) ![MongoDB](https://img.shields.io/badge/MongoDB-47A248) ![Ollama](https://img.shields.io/badge/LLM-Ollama-000000) ![MIT](https://img.shields.io/badge/licen%C3%A7a-MIT-blue)

**Português** | [English](README.en.md)

O RefactorScore analisa os commits de um repositório Git com IA e mostra a qualidade do código ao longo do tempo, com base nos princípios do livro *Clean Code*, de Robert C. Martin (Uncle Bob).

Ele não aponta só o problema. Para cada arquivo, dá notas justificadas, sugere como corrigir e **indica o capítulo do livro que explica aquele conceito**.

## Por que existe

Muita gente começando na programação não tem acesso a um mentor. O RefactorScore nasceu como projeto de estudo (TCC de Sistemas de Informação na UNESP) para ajudar a preencher essa falta: o desenvolvedor vê onde mais erra, como corrigir e o que estudar em seguida.

Para quem acompanha um projeto, a visão por commit mostra como a qualidade evolui.

## Os 5 pilares

Cada arquivo recebe uma nota de 1 a 10 em cada pilar. A nota geral é a média dos cinco.

| Pilar | O que avalia | Leitura sugerida (*Clean Code*) |
| --- | --- | --- |
| Nomes de variáveis | Clareza e consistência dos nomes | Cap. 2: Nomes significativos |
| Tamanho das funções | Funções pequenas e com um só foco | Cap. 3: Funções |
| Comentários | Código que se explica sem comentários desnecessários | Cap. 4: Comentários |
| Coesão | Classes e métodos com responsabilidade única | Cap. 10: Classes |
| Código morto | Trechos redundantes ou sem uso | Cap. 17: Odores e heurísticas |

Depois das notas, a IA gera até 3 sugestões, com foco nos pilares mais fracos. Cada uma traz descrição, prioridade, dificuldade e material de estudo.

## Como funciona

```mermaid
flowchart LR
    A[Repositório Git] --> B[Worker .NET 8]
    B <--> C[LLM local - Ollama]
    B --> D[(MongoDB)]
    D --> E[API Node.js]
    E --> F[Dashboard Vue 3]
```

1. O **Worker** lê os commits do repositório e separa os arquivos de código.
2. Cada arquivo vai para a **LLM**, que devolve notas, justificativas e sugestões.
3. O resultado fica no **MongoDB**. Commits já analisados não são processados de novo.
4. A **API** entrega os dados ao **dashboard**, com estatísticas, gráficos e detalhes por commit e por projeto.

Por padrão, o modelo roda na sua máquina, então **o código analisado não sai dela**.

## Tecnologias

| Parte | Tecnologias |
| --- | --- |
| Worker | C#, .NET 8, Clean Architecture, DDD, LibGit2Sharp, Serilog, health checks |
| IA | Ollama com `qwen2.5-coder:7b` |
| Dados | MongoDB |
| API | Node.js, TypeScript, Express |
| Dashboard | Vue 3, TypeScript, Pinia, Vue Router, Chart.js |
| Testes | xUnit, NSubstitute, FluentAssertions, Bogus, Testcontainers |

## Como rodar

**Pré-requisitos:** [.NET 8 SDK](https://dotnet.microsoft.com/download/dotnet/8.0), Docker, Node.js 20.19+ e, de preferência, uma placa NVIDIA. Sem ela, remova a seção `deploy` do serviço `ollama` no `docker-compose.yml`; a análise fica bem mais lenta.

**1. Suba o MongoDB e o Ollama e baixe o modelo**

```bash
git clone https://github.com/GustavoCarvalho25/RefactorScore.git
cd RefactorScore/Backend/Worker
docker compose up -d
docker exec refactorscore-ollama ollama pull qwen2.5-coder:7b-instruct
```

**2. Escolha o repositório e inicie o Worker**

Em `src/RefactorScore.WorkerService/appsettings.json`, aponte `Git:RepositoryPath` para o repositório que quer analisar. O nome em `Ollama:Model` precisa ser o do modelo baixado.

```bash
dotnet run --project src/RefactorScore.WorkerService
```

O Worker analisa os commits dos últimos 400 dias e repete o ciclo a cada hora.

**3. Inicie a API** (em outro terminal, na raiz do projeto)

```bash
cd Backend/API
cp .env.example .env
npm install
npm run dev
```

No `.env`, use as credenciais do `docker-compose.yml`:

```env
MONGODB_URI=mongodb://admin:admin123@localhost:27017/?authSource=admin
```

**4. Inicie o dashboard** (em outro terminal, na raiz do projeto)

```bash
cd Front/refactor-score-frontend
npm install
npm run dev
```

Abra <http://localhost:5173>. As credenciais acima servem só para desenvolvimento local.

## Testes

```bash
cd Backend/Worker
dotnet test
```

Os testes de integração usam Testcontainers, então o Docker precisa estar rodando.

## Usar outro modelo de IA

O domínio conhece apenas a interface `ILLMService`. Há dois caminhos:

- **Outro modelo do Ollama:** troque `Ollama:Model` no `appsettings.json`.
- **Outro provedor, como uma API comercial:** implemente `ILLMService` e registre a classe em `InfrastructureServiceExtensions`. O resto do sistema não muda.

É esse ponto de extensão que permite levar a mesma análise para um contexto corporativo, com modelos maiores.

## Estrutura

```
Backend/
  Worker/   análise dos commits (.NET 8): src/ e tests/
  API/      leitura dos resultados (Node.js)
Front/
  refactor-score-frontend/   dashboard (Vue 3)
```

Mais detalhes: [Worker](Backend/Worker/README.md), [API](Backend/API/README.md) e [dashboard](Front/refactor-score-frontend/README.md).

## Limites

As notas vêm de um modelo de linguagem: podem variar e conter erros. Use como apoio ao estudo e à revisão de código, não como substituto deles.

## Autores

- [Gustavo Carvalho](https://github.com/GustavoCarvalho25)
- [Cauet Menezes](https://github.com/Cauet-Menezes)

Licença [MIT](Backend/Worker/LICENSE).
