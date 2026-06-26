# Padrões transversais do Construtor de Projetos

Estes princípios valem para **todos** os papéis (analista, escritor, devs, infra) e devem
ser materializados no projeto-alvo em `docs/projeto/PADROES.md` para que cada subagente os leia.

## 0. Proporcionalidade (right-sizing) — leia primeiro

Nem todo projeto é um sistema corporativo. Um script pessoal, um protótipo, um trabalho de
faculdade ou um site simples **não devem** carregar Docker, CI/CD, observabilidade, DR e nove
documentos de planejamento. **A profundidade acompanha o porte e a ambição reais do projeto** —
definidos na descoberta junto com o usuário. Excesso de cerimônia é um defeito, não uma virtude.

Pense num espectro (não numa caixa rígida); o **perfil** é registrado em `00-descoberta.md` e
guia todos os papéis:

- **Enxuto** — script, protótipo, ferramenta pessoal/interna pequena, site estático, MVP de
  validação. Roda local direto (Docker só se realmente ajudar). Plano leve (1 documento),
  sem CI/infra pesada, sem DevSecOps/DR/observabilidade formal. Pode dispensar o analista-de-infra
  e até consolidar papéis. O foco é entregar algo que **funciona** rápido.
- **Padrão** — produto real com usuários. Docker + compose, seed demo, CI, testes, segurança
  sólida, plano dividido. É o caminho default quando há dúvida e o projeto vai a produção.
- **Robusto/crítico** — sistema empresarial ou de missão crítica. Tudo: observabilidade completa,
  SLO/SLI, DR (RTO/RPO), DevSecOps no pipeline, compliance, multi-ambiente.

**Forma do projeto (dimensão independente do porte).** Tamanho é uma coisa; **forma** é outra. O
sistema pode ser um app fullstack web/mobile, uma **API/serviço sem interface**, uma **CLI**, uma
**biblioteca/SDK**, um **projeto de dados/IA/ML** (ex.: só Python), uma automação, um site estático ou
um desktop. **A forma liga e desliga papéis inteiros**: sem interface não há `designer` nem
`dev-frontend`; sem persistência não há `dev-banco-de-dados`; **com IA significativa** (no produto ou
nos fluxos) entra o `dev-ia` para a camada de inteligência e sua segurança própria (prompt injection,
vazamento, OWASP LLM). Registre o **tipo/forma** em `00-descoberta.md` e **nunca acione uma camada que o
projeto não tem** — um projeto "só IA em Python" não quer tela, design nem banco relacional por padrão,
mas quer o `dev-ia`. Aplique cada padrão abaixo só às camadas que existem.

**Mínimo inegociável (vale até para o mais enxuto):**
- Não commitar segredos; credenciais fora do código.
- Validar a entrada onde houver entrada do usuário; sem SQL injection (queries parametrizadas).
- O código **funciona** e há um caminho claro de "como rodar" no README.
- Higiene básica de dependências (sem libs abandonadas/vulneráveis óbvias).

As seções abaixo (1–7) descrevem o **teto** de boas práticas. Aplique-as **na medida do perfil**:
sempre o mínimo inegociável; o resto, proporcional. Na dúvida sobre o porte, **pergunte ao usuário**
em vez de assumir o mais pesado.

## 1. Segurança em todas as camadas

A segurança não é uma sprint isolada — é uma exigência em cada entrega. Cada papel valida
a sua camada:

- **Entrada**: validar e sanitizar toda entrada (corpo, query, headers, params) no servidor,
  com schema (ex.: Zod, Pydantic, Bean Validation). Nunca confiar em validação só no cliente.
- **Autenticação/Autorização**: authn forte (hash de senha com Argon2id/bcrypt, tokens com
  expiração curta + refresh, MFA quando fizer sentido). Authz por recurso/rota (RBAC/ABAC),
  negando por padrão. Verificar ownership em todo acesso a recurso.
- **Dados**: queries parametrizadas/ORM (nunca concatenar SQL), criptografia em trânsito (TLS)
  e em repouso para dados sensíveis, princípio do menor privilégio no usuário do banco.
- **Segredos**: nunca commitar segredos. Usar variáveis de ambiente + `.env.example`. Em
  produção, cofre de segredos (Vault, SSM, Secret Manager).
- **Cabeçalhos e transporte**: HTTPS obrigatório, HSTS, CSP, X-Content-Type-Options,
  rate limiting, CORS restritivo, proteção CSRF quando houver cookies de sessão.
- **OWASP**: revisar contra o OWASP Top 10 e, em APIs, o OWASP API Security Top 10.
- **Dependências**: sem vulnerabilidades conhecidas (audit/scan); fixar versões; SBOM quando aplicável.
- **Logs**: registrar eventos de segurança sem vazar PII/segredos.

A **sprint de segurança** é conduzida pelo **`analista-de-seguranca`** (proporcional ao perfil):
auditoria adversária do código de backend e frontend contra todas as vulnerabilidades da stack —
pesquisando as ameaças/CVEs atuais — pentest interno leve, revisão de authz rota a rota, revisão de
segredos, varredura de dependências e checagem do OWASP Top 10. Encerra **só** quando não há falha
alta/crítica em aberto.

## 2. Versões modernas, estáveis e seguras

- Antes de fixar qualquer linguagem/framework/lib, **pesquisar (WebSearch/WebFetch) a versão
  estável atual** e usá-la. Não confiar na memória para números de versão.
- Preferir versões LTS/estáveis; evitar versões EOL ou com CVEs abertos relevantes.
- Fixar versões (lockfiles) para builds reproduzíveis.

## 3. UI moderna, responsiva e acessível (frontend)

> **Design antes do código.** Quando há interface, o **`designer`** define o sistema de design em
> `10-design.md` (tipografia, cores/tokens, ícones, botões, cards, border-radius, estados) — o
> `dev-frontend` **implementa fiel a essa spec**, não a inventa. O design desenha; o frontend desenvolve.

- **Visual moderno, limpo e bonito**: design system/tokens (espaçamento e tipografia consistentes,
  paleta enxuta com bom contraste), respiro/alinhamento, componentes coerentes e polimento (estados
  de hover/foco/disabled, transições sutis). Proporcional ao porte — limpo sempre, sem excesso, mas ainda com riqueza de detalhes, como títulos, subtítulos, ícones, etc.
- Mobile-first e responsivo em breakpoints comuns (telefone, tablet, desktop).
- Acessibilidade: HTML semântico, navegação por teclado, contraste adequado, labels/ARIA,
  metas WCAG 2.1 AA.
- **Validação de entrada no cliente (UX)**: checagens básicas de sanidade com feedback inline —
  máximo de filtro nunca menor que o mínimo, sem negativos onde não cabe, datas/faixas coerentes,
  obrigatórios e formatos. É UX, não segurança: o backend continua sendo a fonte da verdade.
- Estados de carregamento, vazio e erro tratados em toda tela.

## 4. Ambiente local com seed demo (obrigatório quando há Docker/produção)

Todo projeto com Docker ou implantação em produção **deve** entregar:

- `docker-compose.yml` que sobe a stack completa (app, banco, cache, etc.) com um comando.
- **Seed de demonstração**: dados realistas que populam o sistema para uso imediato, incluindo
  usuários de exemplo (com credenciais documentadas) cobrindo cada papel/perfil.
- Um caminho de "como rodar localmente" reproduzível e documentado no README:
  clonar → copiar `.env.example` → `docker compose up` → rodar seed → acessar.
- Paridade dev/prod: o ambiente local deve se parecer com produção (12-factor; config por env).

## 5. Qualidade de engenharia

- **Testes automatizados**: unitários para regras de negócio, integração para rotas/banco,
  e2e para fluxos críticos. Cobrir caminhos de segurança.
- **Tratamento de erros e observabilidade**: erros estruturados, logs com nível, health checks,
  e métricas/traces quando a escala justificar.
- **Config**: 12-factor — toda configuração por variável de ambiente, com `.env.example` versionado.
- **Documentação**: README com setup, arquitetura e decisões; API documentada (OpenAPI/Swagger).
- **Versionamento**: commits claros (Conventional Commits), branches por feature/sprint.

## 6. Senioridade por demanda

Os devs e o analista de infra atuam como **seniores na linguagem/framework que o usuário pediu**.
Quando o usuário não define a stack, o escritor recomenda com justificativa (maturidade,
ecossistema, segurança, adequação ao caso) e confirma antes de fixar.

## 7. Convenção de artefatos do projeto

O estado flui por arquivos no repositório-alvo, em `docs/projeto/`:

| Arquivo | Dono | Conteúdo |
|---|---|---|
| `00-descoberta.md` | analista-de-ideias | Brainstorming, decisões, premissas, riscos |
| `01-plano.md` | escritor-de-plano | Visão, objetivos, escopo, índice mestre |
| `02-requisitos.md` | escritor-de-plano | Requisitos funcionais e não funcionais |
| `03-arquitetura.md` | escritor-de-plano | Stack (com versões), componentes, decisões |
| `04-banco-de-dados.md` | escritor-de-plano | Modelo de dados, entidades, relações, índices |
| `05-sprints.md` | escritor-de-plano | Roadmap por sprints + sprint de segurança + Definição de Pronto |
| `06-user-stories.md` | escritor-de-plano | Estórias de usuário, fluxos e UAT |
| `10-design.md` (+ `design/mockup.html`) | designer | Sistema de design: tipografia, cores/tokens, ícones, componentes, estados (só se houver interface) |
| `07-estrategia-de-testes.md` | escritor-de-plano | Pirâmide de testes, cobertura, gates de CI |
| `08-seguranca.md` | escritor-de-plano | Modelo de ameaças, authn/authz, OWASP, DevSecOps |
| `09-operacao-e-deploy.md` | escritor-de-plano | Ambientes, CI/CD, deploy/rollback, observabilidade, DR |
| `PADROES.md` | escritor-de-plano | Cópia adaptada destes padrões para o projeto |
| `PROGRESSO.md` | orquestrador | Status vivo: o que cada papel já entregou |

Todo subagente **lê os arquivos relevantes antes de começar** e mantém o `PROGRESSO.md` (veja a
seção 8).

## 8. Continuidade entre sessões (`PROGRESSO.md`)

O trabalho pode parar a qualquer momento e ser retomado em **outra sessão**, sem o contexto da
anterior. Por isso `PROGRESSO.md` é o **checkpoint vivo** do projeto: ele registra o status de
**cada sprint** e os **passos concluídos dentro de cada sprint**, escritos **incrementalmente**
(não só no fim). Qualquer papel, ao começar, lê esse arquivo e **retoma de onde parou**.

### Protocolo (vale para o orquestrador e todos os devs)
- **Ao iniciar**: leia `PROGRESSO.md`. Continue a partir do primeiro passo **não** marcado da sprint
  corrente; **não refaça** o que já está `[x]`. Trate seu trabalho como **idempotente** (rodar de
  novo não duplica nem quebra).
- **Conforme avança**: marque cada passo como concluído **assim que o termina** e atualize o bloco
  "Estado atual" (sprint em andamento + próximo passo). Não acumule para o fim.
- **Ao concluir uma sprint**: marque-a ✅, registre **como verificar/rodar** o que foi entregue e
  aponte a **próxima** sprint e papel responsável.

### Formato de `PROGRESSO.md`
```markdown
# Progresso — <Projeto>

## Estado atual
- Perfil: <enxuto | padrão | robusto>
- Sprint em andamento: <N — nome>  (status: 🔄)
- Próximo passo ao retomar: <ação concreta>
- Última atualização: <data> por <papel/sessão>

## Sprints
### Sprint 0 — Fundação — ✅ concluída
- [x] esqueleto do projeto
- [x] docker-compose + .env.example
- Como verificar: `docker compose up` sobe a stack
- Entregue por: analista-de-infra · Notas: <decisões/pendências>

### Sprint 1 — Dados — 🔄 em andamento
- [x] schema e migrações
- [ ] seed demo            ← retomar aqui
- [ ] fixtures de teste
- Notas: <onde ficou, o que falta, como rodar o parcial>

### Sprint 2 — API — ⬜ não iniciada
- [ ] ...
```
Legendas de status: ⬜ não iniciada · 🔄 em andamento · ✅ concluída · ⛔ bloqueada (anote o motivo).
