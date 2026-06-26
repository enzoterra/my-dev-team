# Plano de Implementação — <Nome do Projeto>

> Modelo. Copie as seções relevantes para os arquivos `01..09` em `docs/projeto/`.
> Apague as instruções entre `<...>` e os comentários iniciados por `>`.
> **Proporcionalidade primeiro:** dimensione ao perfil do projeto. Projeto **enxuto** usa só um
> `01-plano.md` leve (sem os docs 07/08/09 nem infra/CI/DR). **Padrão/robusto** usam o conjunto
> abaixo na medida do caso. Não produza seção que o porte não justifica.
> **Forma do projeto:** adapte também ao tipo do sistema. Sem interface (API, CLI, biblioteca,
> dados/IA/ML), **omita** as seções de frontend/UI/responsividade e o design; sem persistência, omita o
> banco. Para projeto de dados/IA, troque "telas" por pipeline/treino/avaliação/reprodutibilidade e
> métricas do modelo. Adapte os títulos à realidade — a numeração é guia, não obrigação.
> Princípio que atravessa todo o plano (quando o porte pede): **segurança, testabilidade e
> operabilidade são projetadas desde o início — não viram sprint no fim.**

## 01 — Plano (visão)
- **Visão**: <uma frase sobre o que é e por que existe>
- **Objetivos mensuráveis**: <metas verificáveis, com número e prazo>
- **Métricas de sucesso (KPIs)**: <como saberemos que o sistema cumpre o objetivo em produção>
- **Escopo do MVP**: <o essencial>
- **Fora de escopo**: <o que NÃO entra agora, explicitamente>
- **Premissas**: <o que assumimos verdadeiro>
- **Dependências externas**: <times, serviços, fornecedores, contas de nuvem, licenças>
- **Glossário / linguagem ubíqua**: <termos do domínio com significado único, usado em código e doc>
- **Riscos e mitigação**:
  | Risco | Probabilidade | Impacto | Mitigação |
  |-------|---------------|---------|-----------|

## 02 — Requisitos
### Funcionais
| ID | Requisito | Prioridade | User story |
|----|-----------|-----------|------------|
| RF-01 | <...> | Must/Should/Could | US-01 |

### Não funcionais
| ID | Categoria | Requisito (mensurável) |
|----|-----------|------------------------|
| RNF-01 | Segurança | <ex.: senhas com Argon2id; authz negada por padrão; sem segredos no repo> |
| RNF-02 | Desempenho | <ex.: p95 < 300ms; throughput X req/s> |
| RNF-03 | Disponibilidade | <ex.: 99,9%/mês> |
| RNF-04 | Escalabilidade | <ex.: escala horizontal até N réplicas; meta de carga> |
| RNF-05 | Confiabilidade/Resiliência | <degradação graciosa; timeouts/retries; circuit breaker> |
| RNF-06 | Observabilidade | logs estruturados, métricas, tracing, health checks |
| RNF-07 | Acessibilidade | WCAG 2.1 AA |
| RNF-08 | Manutenibilidade | <cobertura mínima; lint; padrões de código> |
| RNF-09 | Conformidade/Privacidade | LGPD/GDPR: base legal, consentimento, retenção, direito ao esquecimento |
| RNF-10 | i18n/l10n | <idiomas, fuso, formato de moeda/data — se aplicável> |
| RNF-11 | Custo | <orçamento de infra/operação como restrição> |

## 03 — Arquitetura
- **Estilo**: <monólito modular / serviços / serverless> e justificativa
- **Componentes**: <lista com responsabilidades e fronteiras>
- **Diagrama** (mermaid):
```mermaid
flowchart LR
  Cliente --> API --> Banco
```
- **Stack (versões estáveis pesquisadas em <data>)**:
  | Camada | Tecnologia | Versão | Por quê |
  |--------|-----------|--------|---------|
  | Linguagem backend | <...> | <x.y.z> | <...> |
  | Framework | <...> | <x.y.z> | <...> |
  | Banco | <...> | <x.y.z> | <...> |
  | Frontend | <...> | <x.y.z> | <...> |
- **Decisões (ADR curtas)**: <decisão → contexto → alternativas → consequência>
- **Convenções de API**: estilo (REST/GraphQL/gRPC), **versionamento**, **formato de erro padrão**,
  paginação/filtro/ordenação, **idempotência** (chaves), rate limiting, autenticação. OpenAPI/contrato
  é entregável obrigatório.
- **Integrações externas**: para cada uma — protocolo, autenticação, **timeouts, retries, backoff,
  circuit breaker, fallback** e o que acontece quando ela cai.
- **Configuração (12-factor)**: catálogo de variáveis de ambiente, **segredos** (origem e cofre) e
  **feature flags**. Marque o que é obrigatório vs. opcional e os defaults.

## 04 — Banco de dados
- **Entidades e relações** (mermaid `erDiagram`).
- **Tabela por entidade**: campos, tipos, restrições, índices.
- **Migrações**: estratégia, ferramenta, reversibilidade (up/down), regra de "nunca editar migração aplicada".
- **Dados sensíveis**: quais, classificação, e como são protegidos (criptografia em repouso/trânsito,
  mascaramento, controle de acesso).
- **Retenção e ciclo de vida**: prazos de retenção, expurgo, **anonimização**, atende à LGPD.
- **Backup e restore**: frequência, retenção dos backups, e **teste de restauração** comprovado.
- **Migração de dados legados** (se houver): origem, transformação, validação, plano de cutover.
- **Seed demo vs. produção**: o seed de demonstração é idempotente e **nunca** se mistura com dados reais.

## 05 — Sprints
> Sequencie respeitando dependências: infra → banco → backend → frontend. Segurança e testes entram
> em **cada** sprint, não só nas dedicadas.

| Sprint | Objetivo | Tarefas | Papel | Critérios de aceite |
|--------|----------|---------|-------|---------------------|
| 0 — Fundação | esqueleto + Docker + CI/CD + ambientes + ambiente local | <...> | analista-de-infra | sobe com `docker compose up`; pipeline verde |
| 1 — Dados | schema + migrações + backup + **seed demo** | <...> | dev-banco-de-dados | seed popula; restore testado |
| 2 — API | rotas + regras + authn/authz + testes | <...> | dev-backend | rotas protegidas e testadas; OpenAPI publicado |
| 3 — UI | telas responsivas/acessíveis + integração | <...> | dev-frontend | fluxos do MVP funcionando; a11y AA |
| N — **Segurança** | execução do plano de `08-seguranca` (authz rota a rota, segredos, OWASP, SAST/DAST/SCA) | <...> | dev-backend + infra | checklist OWASP coberto; zero vuln. alta |
| N+1 — **Validação/UAT** | rotas e fluxos vs. user stories, e2e, carga | <...> | todos | fluxos críticos verdes; metas de RNF atingidas |

### Definição de Pronto (DoD) — vale para TODA tarefa/sprint
Uma entrega só está "pronta" quando:
- [ ] Código revisado e em conformidade com os padrões (lint/format passam).
- [ ] Testes automatizados escritos e **verdes**; cobertura ≥ meta definida em `07`.
- [ ] Caminhos de segurança testados (acesso negado, entrada inválida).
- [ ] Sem vulnerabilidades **altas/críticas** em deps (SCA) nem no código (SAST).
- [ ] Sem segredos no código; config nova documentada no catálogo de `03`.
- [ ] Observabilidade adequada (logs/erros/health) para o que foi entregue.
- [ ] Documentação atualizada (README/OpenAPI/ADR conforme o caso).
- [ ] `docs/projeto/PROGRESSO.md` atualizado.

## 06 — User stories e fluxos
- **US-01** — Como <papel>, quero <ação>, para <valor>.
  - Critérios de aceite: <Dado/Quando/Então>
- **Fluxo principal** (mermaid `sequenceDiagram` ou passo a passo), incluindo **caminhos de erro**.
- **UAT**: roteiro de aceitação pelo usuário para os fluxos críticos antes do go-live.

## 07 — Estratégia de testes
- **Pirâmide**: unitários (regras de negócio) > integração (rotas + banco) > contrato (API/integrações)
  > e2e (fluxos críticos). Diga a proporção e onde cada tipo roda.
- **Metas de cobertura**: <ex.: ≥ 80% no domínio; 100% nos caminhos de segurança>.
- **Dados de teste**: fixtures/factories, banco efêmero por execução, isolamento entre testes.
- **Testes não funcionais**: carga/desempenho (alvo de `02`), e quando aplicável resiliência/caos.
- **Testes de segurança**: automatizados (SAST/DAST/SCA) — detalhados em `08`.
- **Acessibilidade**: verificação automatizada (axe ou equivalente) nos fluxos principais.
- **Gates de CI**: o que **bloqueia o merge** (build, lint, testes, cobertura mínima, scan de segurança).
- **Ambientes de teste**: onde os testes rodam e como os dados são provisionados.

## 08 — Segurança
- **Modelo de ameaças** (STRIDE leve): ativos, atores, superfícies de ataque, ameaças e contramedidas.
- **Classificação de dados / inventário de PII**: o que é público, interno, sensível; onde vive; quem acessa.
- **Autenticação**: mecanismo (hash Argon2id/bcrypt, tokens com expiração + refresh, MFA quando aplicável),
  política de sessão e de senha.
- **Autorização**: modelo (RBAC/ABAC), **negada por padrão**, verificação de **ownership** (anti-IDOR) por recurso.
- **Segredos**: origem, cofre (Vault/SSM/Secret Manager), rotação, e proibição de segredo no repo.
- **Mapeamento OWASP**: Top 10 (e API Security Top 10) — para cada item, o controle correspondente.
- **Segurança no transporte/edge**: TLS/HSTS, CSP e demais headers, CORS restritivo, rate limiting, CSRF.
- **Pipeline (DevSecOps)**: **SAST**, **DAST**, **SCA**/auditoria de dependências e varredura de imagem,
  com política de bloqueio por severidade.
- **Logs de auditoria**: eventos de segurança e acesso a dados sensíveis, sem vazar PII/segredos.
- **Resposta a incidentes**: quem é acionado, como conter, comunicar e registrar.

## 09 — Operação e deploy
- **Ambientes**: dev / staging / produção — diferenças, dados e acessos de cada um.
- **CI/CD**: estágios do pipeline (build → test → scan → deploy), promoção entre ambientes, aprovações.
- **Estratégia de deploy**: rolling / blue-green / canary, e **plano de rollback** acionável.
- **Infraestrutura como código** (IaC): ferramenta e o que é provisionado por ela.
- **Observabilidade**: logs estruturados (correlação por request id), métricas (RED/USE), **tracing**
  distribuído, dashboards e **alertas** acionáveis.
- **SLO/SLI**: indicadores e metas que disparam alerta/ação.
- **Capacidade e escala**: autoscaling, limites, capacity planning para a carga prevista.
- **Disaster Recovery**: **RTO/RPO**, estratégia de backup/restore (cruzado com `04`), e teste de DR.
- **Runbooks**: procedimentos para incidentes comuns (banco fora, fila acumulando, deploy ruim).
- **Checklist de go-live**: migrações aplicadas, segredos provisionados, backup ativo, monitoramento
  e alertas ligados, DNS/TLS, rollback ensaiado, UAT aprovado.
