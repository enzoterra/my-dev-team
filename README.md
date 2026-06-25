<p align="center">
  <img src="logo.png" width="150" alt="Construtor de Projetos — uma lâmpada, da ideia ao código">
</p>

<h1 align="center">Construtor de Projetos</h1>

<p align="center">
  <em>Um plugin do Claude Code que conduz um software <b>da ideia ao código executável</b>,<br>
  através de um time de papéis seniores — sem cerimônia a mais nem segurança a menos.</em>
</p>

<p align="center">
  <code>analista de ideias</code> · <code>escritor de plano</code> · <code>dev backend</code> ·
  <code>dev banco</code> · <code>dev frontend</code> · <code>analista de infra</code> ·
  <code>analista de segurança</code>
</p>

---

Você descreve uma ideia. O plugin conversa para **entendê-la de verdade**, escreve um **plano de
implementação** dimensionado ao porte do projeto e então **constrói o sistema** — com testes,
segurança em todas as camadas e um caminho claro de "como rodar". Tudo em português, registrado em
arquivos no seu repositório, e **retomável em outra sessão**.

> Pensado tanto para uso real quanto como peça de portfólio: demonstra orquestração de múltiplos
> agentes, engenharia de prompt e práticas modernas de engenharia de software.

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
  entendeu para confirmar, investiga o *porquê* por trás do pedido (a necessidade real, não só a
  solução imaginada), lida com respostas vagas ou contraditórias e calibra a linguagem ao seu nível
  técnico. E ainda oferece **ideias novas** para completar mais ainda seu projeto. 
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

## 🧠 Como funciona

O orquestrador `construir-projeto` conduz quatro fases, delegando a cada especialista:

```
  💡 Descoberta  →  📝 Planejamento  →  🏗️ Implementação (por sprints)            →  ✅ Validação
   (entender)        (documentar)         (infra → banco → backend → frontend → segurança)   (rodar e conferir)
```

O estado **não vive na conversa** — vive em arquivos `docs/projeto/` do seu repositório. É isso que
permite aos subagentes (que começam sem contexto) e a sessões futuras retomarem o trabalho:

| Arquivo | O que guarda |
|---------|--------------|
| `00-descoberta.md` | A ideia entendida: necessidade real, perfil, usuários, restrições |
| `01-plano.md` … `09-operacao-e-deploy.md` | Plano completo (conforme o porte): requisitos, arquitetura, banco, sprints, user stories, testes, segurança, operação |
| `PADROES.md` | Os padrões transversais adaptados ao projeto |
| `PROGRESSO.md` | **Checkpoint vivo**: status de cada sprint e passos concluídos |

## 👥 Os papéis

| Papel | Tipo | O que faz |
|-------|------|-----------|
| `analista-de-ideias` | skill | Brainstorming interativo: necessidade real, porte, usuários, dados, segurança, infra, design, inovações. Confirma o entendimento e recomenda quando você não sabe. |
| `escritor-de-plano` | skill | Plano de implementação dimensionado ao porte: objetivos, requisitos (F/NF), arquitetura e stack (versões pesquisadas), banco, sprints, user stories, testes, segurança e operação. |
| `dev-backend` | subagente | API, regras de negócio, authn/authz e segurança rota a rota, testes. |
| `dev-banco-de-dados` | subagente | Schema, migrações, índices e seed de demonstração. |
| `dev-frontend` | subagente | UI moderna, limpa e responsiva, acessível, com validação de entradas, integração com a API e testes. |
| `analista-de-infra` | subagente | Esqueleto, Docker/compose, config por env, CI e o caminho "como rodar". |
| `analista-de-seguranca` | subagente | Auditoria adversária de backend e frontend contra todas as vulnerabilidades da stack (pesquisando ameaças atuais), conduzindo a correção até zerar falhas altas/críticas. |
| `construir-projeto` | skill (orquestrador) | Conduz todas as fases, dimensiona ao porte e delega aos especialistas. |

Todos atuam como **seniores na linguagem e framework que você pedir**.

## 📐 Perfis de projeto

O porte é decidido com você na descoberta e respeitado por todos os papéis:

| Perfil | Para quê | O que entrega |
|--------|----------|---------------|
| **Enxuto** | Script, protótipo, ferramenta pessoal, trabalho de faculdade, MVP de validação | Roda local direto, plano leve (1 doc), sem cerimônia. Foco em funcionar rápido. |
| **Padrão** | Produto real com usuários, vai a produção | Docker + seed demo, CI, testes, segurança sólida, plano dividido. |
| **Robusto** | Sistema empresarial ou de missão crítica | Tudo: observabilidade, SLO, DR, DevSecOps, compliance, multi-ambiente. |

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
  dev-backend.md   dev-banco-de-dados.md   dev-frontend.md   analista-de-infra.md
  analista-de-seguranca.md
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

### Requisitos
- [Claude Code](https://code.claude.com) atualizado (suporte a plugins e skills).
- Um repositório git no projeto-alvo (o plugin oferece `git init` se não houver).

## 👤 Autor

**Enzo Andrade Terra** · enzoterra18@gmail.com

## Licença

[MIT](LICENSE)
