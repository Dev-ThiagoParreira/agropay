# Plano didático: AgroPay & Hedge Management System

**Resumo:** portfólio com Clean Architecture em .NET 9, EF Core, integração segura (Azure Key Vault ou equivalente), jobs em background e dashboard Vue consumindo a API — alinhado a expectativas comuns em vagas na Europa.

---

## Checklist de entregas (macro)

- [ ] **Fundação:** solution .NET 9 (Domain, Application, Infrastructure, Api), nullable, health, README com diagrama de camadas
- [ ] **Domínio e aplicação:** entidades (Investor, Contract, Installment) + casos de uso + testes de unidade no núcleo
- [ ] **Persistência:** EF Core, Fluent API, migrations, repositórios implementando interfaces da Application
- [ ] **Simulação:** endpoint de simulação de título (cronograma + métricas) com validação e ProblemDetails
- [ ] **Segredos:** abstração `ISecretProvider` + Key Vault (ou provider local) e documentação de ambientes
- [ ] **Background:** Hangfire ou `IHostedService` para job noturno (parcelas/overdue ou taxas) com logs estruturados
- [ ] **Frontend:** Vue 3 + Vite + TypeScript — listagem, detalhe, gráfico consumindo API + `.env.example` (`VITE_API_BASE_URL`)
- [ ] **Polimento:** Docker/compose opcional, GitHub Actions (`dotnet test` + `npm run build`), README em inglês

---

## Objetivos de aprendizado (o que você prova)

- **Arquitetura:** dependências apontando para dentro (Domain no centro), casos de uso na Application, detalhes (EF, HTTP, filas) na Infrastructure, composição na API.
- **Engenharia:** versionamento de API, validação, erros consistentes, migrations, testes de unidade no domínio/casos de uso.
- **Segurança:** segredos fora do `appsettings.json` (Key Vault ou simulação local com o mesmo padrão de abstração).
- **Operação:** trabalho agendado (pagamentos “noturnos” ou atualização de taxa) visível e idempotente onde fizer sentido.
- **Fullstack:** Vue consumindo a API com autenticação simples (JWT ou API Key só para demo — você escolhe e documenta).

---

## Stack recomendada (alinhada ao que pediu)

| Camada   | Tecnologia |
| -------- | ---------- |
| API      | ASP.NET Core **.NET 9** — **Controllers** (recomendado para portfólio: fica mais fácil de ler em entrevista; Minimal APIs ficam como rota de health/readiness se quiser) |
| ORM      | **EF Core 9** + PostgreSQL (grátis no Azure/Railway/Render) ou SQL Server LocalDB para dev |
| Frontend | **Vue 3** + **Vite** + **TypeScript** + **Pinia** + cliente HTTP (`axios` ou `ofetch`) |
| Jobs     | **Opção A:** `IHostedService` + `PeriodicTimer` (simples, sem painel). **Opção B:** **Hangfire** + storage em PostgreSQL (painel `/hangfire` impressiona em demo). Escolha uma e documente o porquê no README. |
| Segredos | **Azure Key Vault** via `Azure.Extensions.AspNetCore.Configuration.Secrets` **ou** perfil “LocalVault” que lê de variáveis de ambiente / User Secrets com a **mesma interface** `ISecretProvider` na Infrastructure — assim o código de produção não muda. |

---

## Estrutura de solution (Clean Architecture “europeia”)

Organização típica de pastas (nomes em inglês costumam ser o padrão em repositórios e vagas):

```text
AgroPay.sln
src/
  AgroPay.Domain/           # entidades, value objects, enums, exceções de domínio, interfaces puras
  AgroPay.Application/     # casos de uso, DTOs de entrada/saída, validadores, interfaces de repositório/serviços
  AgroPay.Infrastructure/  # EF Core, DbContext, repositórios, KeyVault, integrações HTTP
  AgroPay.Api/              # controllers, middleware, DI extensions, Program.cs
tests/
  AgroPay.Domain.Tests/
  AgroPay.Application.Tests/
  AgroPay.Api.IntegrationTests/   # opcional mas forte: WebApplicationFactory
frontend/
  agropay-web/              # Vue + Vite
```

**Regra de ouro de dependência:** `Api` → `Application` + `Infrastructure`; `Infrastructure` → `Application` + `Domain`; `Application` → `Domain` apenas; `Domain` **sem** referência a EF, ASP.NET ou Vue.

```mermaid
flowchart TB
  subgraph presentation [Presentation]
    Api[AgroPay.Api]
  end
  subgraph application [Application]
    App[AgroPay.Application]
  end
  subgraph domain [Domain]
    Dom[AgroPay.Domain]
  end
  subgraph infra [Infrastructure]
    Infra[AgroPay.Infrastructure]
  end
  Api --> App
  Api --> Infra
  Infra --> App
  Infra --> Dom
  App --> Dom
```

---

## Modelagem de domínio (MVP que conta história)

Entidades mínimas para CRA/FIDC **simulado** (nomes ilustrativos):

- **Investor:** identificação, perfil de risco (enum), limites.
- **ReceivableContract** (ou `CreditTitle`): produtor, valor principal, taxa, indexador (pré/fixed ou % CDI simulado), prazo, datas de amortização.
- **PaymentSchedule** / **Installment:** parcelas com status (`Pending`, `Paid`, `Defaulted`).
- **HedgeQuote** (opcional no MVP): snapshot de taxa/câmbio usado no cálculo.

**Bounded context enxuto:** não tente replicar um ERP; mostre **um fluxo ponta a ponta** bem desenhado.

---

## Fases didáticas (ordem sugerida)

### Fase 0 — Fundação (1–2 dias)

- Criar solution e projetos com `dotnet new classlib` / `webapi`.
- Configurar **analyzers** e **nullable reference types**; convenções de nomenclatura (`Async` em métodos assíncronos, `CancellationToken` em APIs públicas).
- **GlobalExceptionHandler** na API retornando problema estruturado (RFC 7807 `ProblemDetails`) sem vazar stack trace em produção.

**Entrega:** API sobe, `/health`, README com diagrama de camadas.

### Fase 1 — Domain + Application (2–4 dias)

- Definir entidades e invariantes (ex.: parcela não pode ter valor negativo; contrato `Draft` → `Active`).
- Casos de uso explícitos: `CreateContract`, `SimulateCreditTitle`, `ListInvestors`.
- Interfaces `IContractRepository`, `IUnitOfWork` na Application (ou só repositórios, conforme preferir — seja consistente).

**Entrega:** testes de unidade no domínio (regras de transição de estado e cálculo).

### Fase 2 — Infrastructure + EF Core (3–5 dias)

- `DbContext`, configurações Fluent API em arquivos separados (`IEntityTypeConfiguration<T>`).
- Migrations versionadas; seeds **opcionais** só para demo.
- Mapeamento Domain ↔ persistência: pode usar entidades de domínio “ricas” **ou** modelo anêmico + serviço de domínio — escolha uma abordagem e mantenha.

**Entrega:** CRUD mínimo de investidor e criação de contrato persistido.

### Fase 3 — Diferencial 1: simulação CRA/FIDC (2–3 dias)

- Endpoint `POST /api/v1/simulations/credit-title` recebendo: valor, prazo, taxa (ou spread sobre “CDI sintético”), frequência de pagamento.
- **Application service** puro calculando: parcelas (Sistema Price ou SAC — documente a fórmula no README), juros, saldo devedor, “viabilidade” (score simples baseado em LTV simulado, histórico fictício, etc.).

**Entrega:** resposta JSON com cronograma + métricas (`IRR` aproximado ou `NPV` simples se você dominar; senão, mostrar `totalInterest`, `installments`).

### Fase 4 — Diferencial 2: segredos (Key Vault ou equivalente) (1–2 dias)

- Abstração `ISecretProvider` na Application ou em contrato mínimo na Infrastructure (o importante é **não** ler connection string direto do `appsettings` em código de produção).
- Implementação `KeyVaultSecretProvider` + **Configuration** em dev com **User Secrets** / variáveis `ConnectionStrings__Default`.

**Entrega:** README explicando como rodar local vs Azure; nenhum segredo no Git.

### Fase 5 — Diferencial 3: background processing (1–3 dias)

- Job “noturno”: marcar parcelas vencidas como `Overdue`, ou simular “processamento de pagamento” em lote **com logs estruturados** (`ILogger` com scopes).
- Se Hangfire: dashboard protegido (auth básica ou desabilitado só em dev — documentar risco).

**Entrega:** evidência em logs + endpoint ou tabela mostrando última execução.

### Fase 6 — API polida (1–2 dias)

- Versionamento (`/api/v1/...`), validação com **FluentValidation** ou filtros nativos.
- Autenticação JWT simples (Identity opcional) **ou** API Key para demo — o recrutador europeu valoriza **documentação:** Swagger com exemplos.

### Fase 7 — Vue dashboard (3–5 dias)

- Telas: lista de contratos, detalhe com gráfico de amortização (**Chart.js** ou **ECharts**).
- Camada `services/api.ts` com tipos TypeScript espelhando DTOs.
- Tratamento de erro (`ProblemDetails` → toast).

**Entrega:** `frontend` com `.env.example` (`VITE_API_BASE_URL`).

### Fase 8 — “Pronto para Europa” (1 dia)

- `Dockerfile` multi-stage (API + opcional compose com Postgres).
- GitHub Actions: `dotnet test` + `npm run build`.
- README em **inglês** (1 página) com arquitetura, como rodar, decisões (ADR curto opcional).

---

## Clean Code na prática (checklist que você aplica enquanto codifica)

- Métodos pequenos, nomes que revelam intenção, sem “flag parameters” excessivos.
- **CQRS leve** só se ajudar: separar queries de commands em pastas diferentes na Application.
- Evitar “God service”; preferir classes focadas por caso de uso.
- DTOs de API separados de entidades de domínio (mappers explícitos ou biblioteca mínima).

---

## O que recrutadores costumam olhar em repositórios de portfólio

- README claro, decisões arquiteturais e limitações honestas (“simulação educacional, não conselho financeiro”).
- Testes no núcleo (domínio/simulação).
- CI verde, projeto roda com um comando (`docker compose up`).
- Segurança e configuração por ambiente bem explicadas.

---

## Riscos e como evitar

- **Over-engineering:** não microserviços; um monólito modular já impressiona se estiver limpo.
- **Domínio financeiro sensível:** deixe explícito que é **simulação** e use dados fictícios.

---

## Ordem sugerida de implementação (após o plano)

Começar pela **Fase 0 + Fase 1** (solution + Domain/Application + health), depois EF e o primeiro endpoint de simulação — nessa ordem você fixa a arquitetura sem ficar preso a detalhes de banco no primeiro dia.
