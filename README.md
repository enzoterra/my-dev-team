<p align="center">
  <img src="logo.png" width="150" alt="Construtor de Projetos — uma lâmpada, da ideia ao código">
</p>

<h1 align="center">Construtor de Projetos</h1>

<p align="center">
  <em>Um plugin do Claude Code que conduz um software <b>da ideia ao código executável</b>,<br>
  através de um time de papéis seniores — sem cerimônia a mais nem segurança a menos.</em>
</p>

<p align="center">
  <code>analista de ideias</code> · <code>desenvolvedor de ideias</code> · <code>escritor de plano</code> ·
  <code>designer</code> · <code>dev backend</code> · <code>dev banco</code> · <code>dev frontend</code> ·
  <code>dev IA</code> · <code>analista de infra</code> · <code>analista de segurança</code>
</p>

---

Você descreve uma ideia. O plugin conversa para **entendê-la de verdade**, escreve um **plano de
implementação** dimensionado ao porte do projeto e então **constrói o sistema** — com testes,
segurança em todas as camadas e um caminho claro de "como rodar". Tudo em português, registrado em
arquivos no seu repositório, e **retomável em outra sessão**.

> Pensado tanto para uso real quanto como peça de portfólio: demonstra orquestração de múltiplos
> agentes, engenharia de prompt e práticas modernas de engenharia de software.

## 🌐 Edições

Cada idioma vive em sua **própria branch** — escolha a que quiser e instale:

| Edição | Branch | O que você recebe |
|--------|--------|-------------------|
| 🇧🇷 **Português (original — você está aqui)** | [`main`](https://github.com/enzoterra/claude-project-builder/tree/main) | Tudo em português |
| 🇺🇸 Somente inglês | [`en-us`](https://github.com/enzoterra/claude-project-builder/tree/en-us) | Tudo em inglês |
| 🌍 Multilíngue | [`multi`](https://github.com/enzoterra/claude-project-builder/tree/multi) | Escreva em **qualquer** idioma; o Claude trabalha e responde nele |

## ⚡ Início rápido

**1. Instale** (no Claude Code, dentro de qualquer projeto):

```
/plugin marketplace add enzoterra/claude-project-builder
/plugin install project-builder@claude-project-builder
```

**2. Construa** — no projeto onde quer o sistema, descreva a ideia:

```
/construir-projeto um app para a fila de espera do meu consultório
```

Pronto. O orquestrador assume a partir daí e conduz as fases, **parando para sua aprovação ao fim de
cada uma**. Você não precisa saber de stack, infra ou arquitetura — ele pergunta o que precisar e
recomenda quando você não souber.

> **Só quer planejar?** Use um papel isolado: `/analista-de-ideias` (brainstorming) ou
> `/escritor-de-plano` (documentação técnica). **Retomar mais tarde?** É só rodar `/construir-projeto`
> de novo no mesmo projeto — ele lê o progresso e continua de onde parou.

## ✨ O que o torna diferente

- **🧭 Entende a ideia antes de codar.** A descoberta não é um formulário: o analista reformula o que
  entendeu para confirmar, investiga o _porquê_ por trás do pedido (a necessidade real, não só a
  solução imaginada), lida com respostas vagas ou contraditórias e calibra a linguagem ao seu nível
  técnico. E um **desenvolvedor de ideias** dedicado pesquisa o que projetos parecidos fazem e propõe
  inovações — para o produto e para cada fluxo — **com impacto e esforço medidos**, pra você decidir.
- **🧩 Serve a qualquer tipo de projeto.** Além do porte, ele detecta a **forma** do sistema — app
  fullstack, API sem interface, CLI, biblioteca, **projeto de dados/IA/ML** (ex.: só Python) — e
  **liga/desliga papéis**: sem interface não há design nem frontend; sem persistência não há banco.
- **🤖 Engenheiro de IA quando faz sentido.** Se IA é parte significativa do produto ou dos fluxos, um
  **dev de IA** assume a camada de inteligência — escolha de modelo, prompts, RAG/agentes, **evals**,
  guardrails, custo e a **segurança específica de IA** (prompt injection, vazamento de dados). Uma
  chamada trivial a um modelo continua com o backend — sem peso extra.
- **🎨 Design antes do código.** Quando há interface, um **designer** desenha o sistema de design
  (tipografia, cores/tokens, ícones, botões, cards, border-radius, estados) e um mockup de referência —
  e o frontend implementa fiel a isso. O design desenha; o frontend desenvolve.
- **📐 Proporcionalidade (right-sizing).** Nem todo projeto é corporativo. Ele detecta o **porte**
  (enxuto / padrão / robusto) e dimensiona tudo: um protótipo pessoal não carrega Docker, CI nem nove
  documentos — só o que faz sentido. Sempre com um **mínimo inegociável** (sem segredos no código,
  entrada validada, funciona, tem "como rodar").
- **🛡️ Segurança e testes por design.** Em projetos de produção, segurança e testabilidade são
  **projetadas desde o início** (modelo de ameaças, OWASP, authn/authz anti-IDOR, pirâmide de testes,
  gates de CI) — não viram uma sprint jogada no fim. E um **analista de segurança dedicado** audita o
  código de backend e frontend contra as ameaças atuais, conduzindo a correção até zerar falhas
  altas/críticas.
- **🔄 Retomável entre sessões.** O progresso é um checkpoint vivo: status por sprint e passos
  concluídos, escritos a cada etapa. Feche o terminal hoje, continue amanhã noutra máquina — nada se
  perde.
- **🆕 Stacks modernas e seguras.** Antes de fixar qualquer versão de linguagem/framework/lib, ele
  **pesquisa a versão estável atual** — nunca confia na memória.
- **▶️ Pronto para rodar.** Quando há Docker/produção, entrega `docker compose up` + **seed de
  demonstração** (com usuários de exemplo) + README de como rodar localmente.

## 🤝 Você é o cliente

O plugin funciona como uma **empresa de software atendendo você**: cada papel é um profissional sênior,
e você é o cliente que aprova as decisões que importam.

1. **Você conta a ideia.** O _analista de ideias_ conversa, entende a necessidade real e, com o
   _desenvolvedor de ideias_, traz alternativas e inovações (medidas por impacto × esforço).
   → **Você decide o que entra.**
2. **O time monta o plano.** O _escritor de plano_ conversa com os devs que vão executar para achar a
   melhor solução, e tira suas dúvidas quando precisa. → **Você aprova o plano.**
3. **O time executa.** Os especialistas constroem por sprints. Eles **não te interrompem a cada passo** —
   só pedem aprovação nos **marcos que importam** (a direção visual antes de codar a tela, o primeiro
   fluxo funcionando) e quando surge uma decisão de verdade.
4. **Você valida a entrega.** No fim (UAT), você percorre cada fluxo e confirma que atende ao que pediu.
   Ajustes voltam para o time. → **Só é "pronto" quando você aprova.**

> Os pontos de aprovação são **proporcionais**: num protótipo enxuto o time confirma só o essencial; num
> produto de produção há mais checkpoints. Você é incomodado onde sua opinião muda o resultado — não mais.

## 🧠 Como funciona

O orquestrador `construir-projeto` conduz quatro fases, delegando a cada especialista:

```
  💡 Descoberta  →  📝 Planejamento  →  🏗️ Implementação (por sprints)                              →  ✅ Validação
   (entender)        (documentar)         (infra → banco → backend → IA → design → frontend → segurança)   (UAT: validar com o cliente)
```

> A trilha de implementação se adapta à **forma** do projeto: papéis sem camada correspondente (design e
> frontend num projeto sem UI, banco num projeto sem persistência, IA quando não há inteligência no
> produto) simplesmente não entram.

O estado **não vive na conversa** — vive em arquivos `docs/projeto/` do seu repositório. É isso que
permite aos subagentes (que começam sem contexto) e a sessões futuras retomarem o trabalho:

| Arquivo                                   | O que guarda                                                                                                                    |
| ----------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------- |
| `00-descoberta.md`                        | A ideia entendida: necessidade real, perfil, usuários, restrições                                                               |
| `01-plano.md` … `09-operacao-e-deploy.md` | Plano completo (conforme o porte e a forma): requisitos, arquitetura, banco, sprints, user stories, testes, segurança, operação |
| `10-design.md` (+ `design/mockup.html`)   | Sistema de design, quando há interface: tipografia, cores/tokens, ícones, componentes, estados                                  |
| `PADROES.md`                              | Os padrões transversais adaptados ao projeto                                                                                    |
| `PROGRESSO.md`                            | **Checkpoint vivo**: status de cada sprint e passos concluídos                                                                  |

## 👥 Os papéis

| Papel                     | Tipo                 | O que faz                                                                                                                                                                                                                                                                |
| ------------------------- | -------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `analista-de-ideias`      | skill                | Brainstorming interativo: necessidade real, porte, **tipo/forma do projeto**, usuários, dados, segurança, infra, design, inovações. Confirma o entendimento e recomenda quando você não sabe.                                                                            |
| `desenvolvedor-de-ideias` | subagente            | Pesquisa o que projetos parecidos fazem e propõe ideias inovadoras — para o produto e para cada fluxo — com **impacto e complexidade medidos**. Trabalha junto da analista; você decide o que entra.                                                                     |
| `escritor-de-plano`       | skill                | Plano dimensionado ao porte e à forma: objetivos, requisitos (F/NF), arquitetura e stack (versões pesquisadas), banco, sprints, user stories, testes, segurança e operação. **Consulta os especialistas** para avaliar viabilidade e alternativas antes de fixar.        |
| `designer`                | subagente            | Sistema de design (só se houver interface): tipografia, cores/tokens, ícones, botões, cards, border-radius, estados — e um mockup de referência. O design desenha; o frontend desenvolve.                                                                                |
| `dev-backend`             | subagente            | API, regras de negócio, authn/authz e segurança rota a rota, testes.                                                                                                                                                                                                     |
| `dev-banco-de-dados`      | subagente            | Schema, migrações, índices e seed de demonstração.                                                                                                                                                                                                                       |
| `dev-frontend`            | subagente            | UI moderna, limpa e responsiva, acessível, fiel ao sistema de design, com validação de entradas, integração com a API e testes.                                                                                                                                          |
| `dev-ia`                  | subagente            | Camada de inteligência quando há IA central: seleção de modelo, prompts versionados, RAG/agentes, **evals**, guardrails, custo/latência e **segurança de IA** (prompt injection, vazamento, OWASP LLM). Também lidera pipeline de ML quando o projeto desenvolve modelo. |
| `analista-de-infra`       | subagente            | Esqueleto, Docker/compose, config por env, CI e o caminho "como rodar".                                                                                                                                                                                                  |
| `analista-de-seguranca`   | subagente            | Auditoria adversária de backend e frontend contra todas as vulnerabilidades da stack (pesquisando ameaças atuais), conduzindo a correção até zerar falhas altas/críticas.                                                                                                |
| `construir-projeto`       | skill (orquestrador) | Conduz todas as fases, dimensiona ao porte e delega aos especialistas.                                                                                                                                                                                                   |

Todos atuam como **seniores na linguagem e framework que você pedir**.

## 📐 Perfis de projeto

O porte é decidido com você na descoberta e respeitado por todos os papéis:

| Perfil      | Para quê                                                                       | O que entrega                                                                   |
| ----------- | ------------------------------------------------------------------------------ | ------------------------------------------------------------------------------- |
| **Enxuto**  | Script, protótipo, ferramenta pessoal, trabalho de faculdade, MVP de validação | Roda local direto, plano leve (1 doc), sem cerimônia. Foco em funcionar rápido. |
| **Padrão**  | Produto real com usuários, vai a produção                                      | Docker + seed demo, CI, testes, segurança sólida, plano dividido.               |
| **Robusto** | Sistema empresarial ou de missão crítica                                       | Tudo: observabilidade, SLO, DR, DevSecOps, compliance, multi-ambiente.          |

## 🗂️ Estrutura do plugin

```
.claude-plugin/
  plugin.json          # manifesto do plugin
  marketplace.json     # catálogo (permite adicionar este repo como marketplace)
skills/
  construir-projeto/   # orquestrador + referencia/padroes.md (padrões transversais)
  analista-de-ideias/  # descoberta interativa
  escritor-de-plano/   # planejamento + templates/
agents/
  desenvolvedor-de-ideias.md   designer.md
  dev-backend.md   dev-banco-de-dados.md   dev-frontend.md   dev-ia.md
  analista-de-infra.md   analista-de-seguranca.md
```

## 📦 Instalação (detalhes)

**Via marketplace** (recomendado) — funciona em qualquer projeto após adicionado:

```
/plugin marketplace add enzoterra/claude-project-builder
/plugin install project-builder@claude-project-builder
```

(ou aponte para a URL: `/plugin marketplace add https://github.com/enzoterra/claude-project-builder`)

**Importante:** Se os comandos desse plugin não aparecerem no Claude Code Desktop App após a instalação, pode ser necessário encerrar o Claude (inclusive pelo ícone da bandeja do sistema, no Windows) e iniciar novamente.

**Clonando localmente** — útil para inspecionar ou ajustar antes:

```
git clone https://github.com/enzoterra/claude-project-builder
```

```
/plugin marketplace add ./caminho/para/claude-project-builder
/plugin install project-builder@claude-project-builder
```

**Sem marketplace** — clone direto para a sua pasta de skills do Claude e ele carrega sozinho, sem
marketplace e sem comando de instalação:

```
git clone https://github.com/enzoterra/claude-project-builder ~/.claude/skills/project-builder
```

O Claude Code o carrega como `project-builder@skills-dir` na próxima sessão, em todos os projetos (escopo
pessoal). Atualize com `git pull` nessa pasta; remova apagando a pasta (ou
`claude plugin disable project-builder@skills-dir`).

### Requisitos

- [Claude Code](https://code.claude.com) atualizado (suporte a plugins e skills).
- Um repositório git no projeto-alvo (o plugin oferece `git init` se não houver).

## 👤 Autor

**Enzo Andrade Terra** · enzoterra18@gmail.com

## Licença

[GNU AGPL-3.0-only](LICENSE) © 2026 Enzo Andrade Terra.

Você é livre para usar, estudar, compartilhar e modificar este plugin. Se distribuí-lo — ou rodar uma
versão modificada como serviço de rede — o derivado deve permanecer open source sob a mesma licença e
manter a atribuição original.
