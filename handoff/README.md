# Handoff do ms-context-manager

## Escopo

Cuida da documentação e do contexto dos repositórios do cliente. Gera e mantém, no repositório do cliente, o `service.yaml` e os documentos de contexto (Markdown com frontmatter YAML), e mantém o grafo de relações entre os serviços do cliente. Fornece o grafo e a criticidade aos outros serviços e os documentos e o grafo ao `desktop-app`.

## Decisões

- **Stack:** Go, Chi, PostgreSQL com `pgx` e `sqlc` (sem ORM) e migrações com goose em `db/migrations/`. Decidida nas ADR-0001 e ADR-0002. O resumo está na Station, em `context/stack-managers.md`.
- **Escritor único:** é o único escritor automatizado dos arquivos de contexto do cliente e sempre usa o `sdk-writer`, importado como módulo Go. Os scanners nunca escrevem no repo do cliente.
- **Entrega por Pull Request:** as mudanças vão pelo `ms-integrations`.
- **Campos do usuário:** não altera um campo declarado pelo usuário, como a `criticality`, sem pedido explícito.
- **Mudanças idempotentes e determinísticas:** sem mudança no estado, não há Pull Request. Comentários e texto humano são preservados.
- **Grafo no PostgreSQL:** vem das dependências do `service.yaml` e dos links dos documentos, com consulta recursiva a poucos saltos. Não há banco de grafos.
- **Arquitetura:** princípios da Clean Architecture, com pacotes por domínio em `internal/` e sem pastas por camada (ADR-0005, no Confluence, ainda como Proposta).
  - Pacotes previstos: `repocontext` e `graph` (domínio), `httpapi` (entrada), `postgres`, `reposource` e `integrations` (adaptadores).
  - O domínio não importa Chi, `pgx`, código do `sqlc`, cliente S3 nem adaptadores.
  - A interface é declarada por quem a usa, e interfaces ficam nas fronteiras externas.
  - O `sdk-writer` é importado direto pelo domínio, por ser uma biblioteca sem efeito colateral.
  - Handlers não têm regra de negócio.
  - O caso de uso define o limite da transação por uma interface, sem expor o `pgx`.
  - Tipos do `sqlc` ficam em `postgres`, e DTOs HTTP em `httpapi`.
  - A montagem das implementações fica no `main.go`.
- **Banco próprio:** nenhum outro serviço o acessa.
- **Sem credenciais de GitHub ou Jira:** elas ficam no `ms-integrations`.
- **Formato dos arquivos de contexto:** os schemas `service-manifest` e `context-document` do repo `contracts`. O `sdk-writer` os implementa.
- **Especificação com OpenSpec:** o comportamento vive em `openspec/specs/` e muda por proposta em `openspec/changes/`, inclusive correção de bug. O fluxo é `/openspec-explore`, `/openspec-propose`, `/openspec-apply-change` e `/openspec-archive-change`. O contexto que o agente recebe está em `openspec/config.yaml`. Requisito mora só em `specs/`.
- **Repo público:** antes de copiar conteúdo de fontes privadas (Confluence, `contracts`), confirme que ele pode ser publicado.

## Pendências

- Converter os requisitos do Confluence em specs do OpenSpec, uma mudança por comportamento.
- Em aberto na Station: como o serviço lê o repositório do cliente e o que dispara a atualização, a autenticação entre serviços e a infraestrutura de deploy.
- Como a criticidade é inferida quando o usuário não a declara.
- O `pull_request.open` do `ms-integrations` precisa aceitar `delete`, para o `ChangeSet` do `sdk-writer`.
- Marcar a ADR-0005 como Aceita e atualizar o status citado aqui.
- Verificar as importações do domínio na CI com `depguard`, do `golangci-lint`.
- Configurar a CI e conferir o ruleset do GitHub, conforme `handoff/repository-setup.md` da Station.
- Criar `docs/` quando houver contexto durável do serviço.

## Estado

Scaffold: servidor Chi sem rotas. Ainda não há banco, migrações, testes nem interfaces, e o serviço ainda não importa o `sdk-writer`.

## Onde começar

`openspec/config.yaml` (contexto do agente) e as notas da Station `context/knowledge.md`, `context/integrations.md` e `context/stack-managers.md`. O código começa em `main.go`.
