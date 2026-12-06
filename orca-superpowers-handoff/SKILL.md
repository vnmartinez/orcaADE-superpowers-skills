---
name: orca-superpowers-handoff
description: Use when orchestrating a sequential multi-agent task in Orca ADE across Claude Code, Codex, and AGY with Superpowers planning, implementation via executing-plans, and code review
---

# Orca Superpowers Handoff

## Overview

Coordena o ciclo de desenvolvimento sequencial de uma funcionalidade dentro do **Orca ADE**, operando no mesmo workspace/branch ativo. O fluxo distribui papéis especializados entre três agentes de IA através de abas de terminal criadas via Orca CLI e skills do Superpowers:

1. **Claude Code (Planner):** Elabora spec e plano detalhado com `superpowers:brainstorming` e `superpowers:writing-plans` sob `ponytail` nível `ultra`; valida o plano e segue pelo modo do ciclo escolhido pelo usuário (`sozinho`: segue direto; `aprovacao`: pausa para aprovação).
2. **Codex (Executor):** Assume após a validação do plano (modo `sozinho`: plano validado; modo `aprovacao`: aprovado), executando as tarefas do plano via `superpowers:executing-plans` sob `ponytail` nível `full`, com TDD estrito e menor diff.
3. **AGY (Reviewer):** Audita a suíte de testes e o git diff seguindo `superpowers:requesting-code-review`, **sem ponytail** (quem audita não julga com o mesmo viés de economia); aprova ou documenta falhas em relatório de review.

Antes de propor a cadeia, rode a Descoberta de Modelos do orca-superpowers-orchestrator (Passo 0) e inclua o modelo de cada salto na proposta enviada ao usuário. Confirme também o ponytail nas fases de planejamento e execução — instalação por agente, níveis, fallback e trava anti-atalho estão em "Ponytail no Planejamento e na Execução" naquela skill. Nessa mesma proposta, pergunte o **modo do ciclo**: *"**seguir sozinho** (após o Planner, o Executor segue direto pela recomendação/plano, sem perguntar) ou **aprovação humana** (pausa para você aprovar o plano)?"* — registre `mode: <sozinho|aprovacao>` e siga o modo escolhido na validação da Etapa 1.

```
┌────────────────────────────────────────────────────────────────────────┐
│               Mesmo Workspace / Worktree Ativo no Orca                 │
│                                                                        │
│  [1. Claude Code: Planner]                                             │
│       │  Injeta: Requisito inicial do usuário                          │
│       │  Executa: brainstorming + writing-plans + ponytail (ultra)     │
│       │  Produz: docs/superpowers/specs/ e plans/<data>-<feature>.md   │
│       │          (incluindo a Task Final de chamada do AGY)            │
│       ▼                                                                │
│  [MODO DO CICLO] ◄── pergunta no início: seguir sozinho ou aprovar    │
│       ▼ (sozinho: segue direto | aprovacao: após "Sim")               │
│    Handoff via `orca terminal create`                                  │
│       ▼                                                                │
│  [2. Codex: Executor]                                                  │
│       │  Consome: docs/superpowers/plans/<data>-<feature>.md           │
│       │  Executa: executing-plans + ponytail full (TDD, menor diff)    │
│       │  Executa: Task Final do plano (chama AGY via Orca CLI)         │
│       │  Atualiza: Checkboxes [x] no plano                             │
│       ▼                                                                │
│    Handoff via `orca terminal create`                                  │
│       ▼                                                                │
│  [3. AGY: Reviewer]                                                    │
│       │  Consome: git diff + plano + suíte de testes                   │
│       │  Executa: superpowers:requesting-code-review                   │
│       └─ Resultado:                                                    │
│            ├─ Aprovado: Relatório de sucesso no terminal               │
│            └─ Falhas: Cria docs/superpowers/reviews/ e pausa           │
└────────────────────────────────────────────────────────────────────────┘
```

---

## Matriz Agente ↔ Modelo por Papel

Sugestão de pareamento agente↔modelo por papel — **não é regra nem lista fechada**. O usuário pode definir qualquer combinação, inclusive agentes ou modelos não listados; se não tiver o agente/modelo instalado, ou simplesmente não quiser usar, escolha outro. Pergunte sempre e confirme antes do Passo 1 — nunca troque papel ou modelo sozinho.

| Papel | Agente + modelo | Motivo |
|---|---|---|
| Orquestrador | Claude Code `--model sonnet` (evite `haiku`) | Só despacha: exige obediência de protocolo (handle, `tui-idle`, avisos `ETAPA ... CONCLUÍDA`), não raciocínio caro |
| Planner | Codex (`gpt-6-luna`, reasoning medium) | Spec + plano são o artefato de maior alavanca do ciclo |
| Executor | Claude Code `claude --model sonnet` (alternativa: Codex) | Melhor laço editar → teste → commit atômico |
| Reviewer | Antigravity (`agy`, default Gemini) | Contexto longo sobre diff + spec e vendor independente do Executor: não aprova o próprio trabalho |
| Handoff em cadeia | rotaciona o agente não usado a cada salto | Independência por salto pesa mais que força bruta |

- OpenCode expõe modelos via `opencode models`:
  - **OpenCode Go** (`opencode-go/`): Kimi K3, K3.1 Pro, Gemini 4 Argon, Qwen3.8 Max/Flash, Qwen3.7 Plus, Qwen4 Max, Grok 4.7, GLM-5.3/5.3-Flash/5.4, Step 5, MiniMax M3/M3.1 Flash/M4, DeepSeek V4 Pro/V4.1 Flash, Hy3/Hy4/Hy4 Flash/Hy4 Preview, GPT-5.6 Luna/GPT-6 Luna, MiMo-V2.6-Pro/MiMo-V2.6-Flash, Claude Haiku 5.5, LongCat-2.5, Muse Spark 1.2/1.3 Contributor, Beam Contributor, Iceman Contributor Free
  - **Modelos Free** (`opencode/`): Big Pickle, DeepSeek V4.1 Flash Free, Flint 40B Free, Hy4 Flash Free, Iceman Free, MiMo-V2.6-Flash Free, Nemotron 3.5 Lightning Free, Nemotron 3.5 Super VL Free, Seaglass Alpha Free, Tidepool Alpha Free
  - **OpenCode/OpenCode Go: sempre faixa econômica.** Sugira `opencode-go/deepseek-v4.1-flash` (faixa A: $100/mês, ~43,3k req/5h) ou um modelo Free (`opencode/`) para papéis leves; nunca sugira como primeira escolha Kimi K3, Gemini 4 Argon, Qwen3.8 Max, Grok 4.7, Step 5, Qwen4 Max, Kimi K3.1 Pro, DeepSeek V4 Pro, Hy4 preview ou GPT-5.6 Luna (faixa C: $15–$30/mês, o limite acaba rápido). Faixa B (`minimax-m3.1-flash`, `hy3`, `qwen3.7-plus`, `glm-5.3`, `gpt-6-luna`, `claude-haiku-5-5`) só depois que a econômica falhar. Pedido explícito do usuário por outro modelo vale e é registrado.
  - Como Reviewer, modelos Free costumam ser fracos — avise uma vez e siga a escolha do usuário.
- **Validação de abertura (toda abertura de agente):** antes do `terminal send`, confirme que a subida funcionou. Falha = erro no `terminal create`, `wait --for tui-idle` com `satisfied: false` nas 2 tentativas, ou TUI aberta que morreu/errou antes do prompt (leia com `orca terminal read --limit 50 --json` — ex.: `This OpenCode Go model is hosted outside Europe and the United States`, crash do CLI, falha de autenticação). **1ª falha → fallback automático:** feche o terminal que falhou (`orca terminal close`), abra o próximo agente sugerido da matriz e refaça a abertura **uma única vez**. **2ª falha na mesma etapa → pare e avise o usuário** (pergunte qual agente usar em seguida). Nunca recua para `-p`/`exec`/`run`.

---

## Como Iniciar o Fluxo (Prompt Inicial)

No Orca ADE, abra uma aba de terminal com o **Claude Code** (no workspace do projeto) e envie a instrução com o requisito inicial:

```text
Use a skill orca-superpowers-handoff.

REQUISITO INICIAL:
<Descreva detalhadamente o que precisa ser feito>
```

---

## Protocolo Detalhado por Etapa

### Etapa 1: Claude Code (Planejador)
* **Responsabilidade:** Transformar o requisito inicial em especificação técnica e plano de tarefas executável, no menor escopo que resolve o requisito inteiro.
* **Superpowers requeridos:** `brainstorming` e `writing-plans`.
* **Skill requerida:** `ponytail` no nível `ultra` (`/ponytail ultra`) — questiona o requisito antes de especificar. Antes de escolher a solução, percorra a ordem do ponytail: já existe no repo > biblioteca padrão/plataforma > dependência já instalada > código novo mínimo. Sem a skill instalada no CLI, aplique o princípio na mão e registre isso na spec.
* **Entregáveis:**
  - `docs/superpowers/specs/YYYY-MM-DD-<feature>-design.md`, encerrada com duas seções de uma linha: "Deixado de fora" e "Risco conhecido"
  - `docs/superpowers/plans/YYYY-MM-DD-<feature>.md` (com seções de contexto, checkboxes `- [ ]` e testes explícitos).
* **O corte de escopo nunca atinge:** teste de cada tarefa, validação em fronteira de confiança, tratamento de erro, segurança, acessibilidade ou qualquer coisa que o usuário pediu explicitamente.
* **Regra Obrigatória do Plano (Task Final Embutida no Plano):**
  Como o Codex é estritamente orientado pelas checkboxes do plano, o Claude **DEVE OBRIGATORIAMENTE** incluir como última tarefa do plano a etapa de disparo do AGY:

  ````markdown
  ### Task Final: Acionar Code Review no AGY via Orca CLI

  - [ ] **Step 1: Disparar o AGY no Orca ADE**

  Execute os comandos abaixo para abrir a TUI do AGY e injetar a auditoria (TUI interativa é obrigatória; nunca use `-p`):

  ```bash
  # 1. Abre a TUI interativa do AGY
  orca terminal create --worktree active --title "3-AGY-Review" --focus --command "agy --dangerously-skip-permissions" --json
  # 2. Aguarda a TUI confirmar pronta (repita uma vez se satisfied: false; ainda false → "Validação de abertura": fallback automático 1x para o próximo agente; 2ª falha → PARE e avise o usuário)
  orca terminal wait --terminal <handle> --for tui-idle --timeout-ms 120000 --json
  # 3. Só então injeta o prompt da auditoria
  orca terminal send --terminal <handle> --text "Use o protocolo de code review do Superpowers (superpowers:requesting-code-review). Avalie o git diff da branch contra o plano em docs/superpowers/plans/<nome-do-plano>.md e a spec em docs/superpowers/specs/. Execute a suíte de testes do projeto e produza a auditoria nos moldes do template (Strengths, Issues: Critical/Important/Minor, Recommendations, Assessment: Ready to merge / With fixes). Se houver pendências, salve em docs/superpowers/reviews/ e pause; se aprovado, emita o resumo no terminal." --enter --json
  ```
  ````

* **Validação do Plano (condicional ao modo escolhido no início):**
  Ao finalizar e commitar a documentação, o Claude confere que plano e spec existem e foram comitados.
  - **Modo `sozinho`:** com o plano validado, segue direto para o handoff do Codex, sem perguntar.
  - **Modo `aprovacao`:** apresenta o resumo do plano no terminal e pergunta explicitamente ao usuário:
  > *"O plano foi salvo em `docs/superpowers/plans/<nome>.md`. Posso abrir a aba do Codex no Orca para iniciar a implementação?"*
  **NUNCA** abre o Codex sem a resposta "Sim" no modo `aprovacao`.
* **Comando de Handoff (após validação no modo `sozinho`, ou "Sim" no modo `aprovacao`):**
  O Claude abre uma nova aba com a TUI interativa do Codex no mesmo workspace e injeta o prompt (TUI é obrigatória; nunca use `exec`):

  ```bash
  # 1. Abre a TUI interativa do Codex
  orca terminal create --worktree active --title "2-Codex-Exec" --focus --command "codex --dangerously-bypass-approvals-and-sandbox" --json
  # 2. Aguarda a TUI confirmar pronta (repita uma vez se satisfied: false; ainda false → "Validação de abertura": fallback automático 1x para o próximo agente; 2ª falha → PARE e avise o usuário)
  orca terminal wait --terminal <handle> --for tui-idle --timeout-ms 120000 --json
  # 3. Só então injeta o prompt do plano
  orca terminal send --terminal <handle> --text "Use a skill superpowers:executing-plans e a skill ponytail no nível full (/ponytail full); sem a skill instalada, aplique o princípio na mão e diga isso no fim. Leia o plano em docs/superpowers/plans/<nome-do-plano>.md, revise criticamente, execute cada tarefa em TDD estrito com commits atômicos e atualize as checkboxes. Menor diff que cumpre cada tarefa: reuse helper, componente e padrão que já existem no repo e não crie abstração, wrapper, flag ou código 'para depois' que o plano não pediu — isso nunca reduz TDD, validação, segurança nem item do plano. Ao concluir a implementação, execute a Task Final do plano para acionar o AGY via Orca CLI conforme a skill orca-superpowers-handoff." --enter --json
  ```

---

### Etapa 2: Codex (Executor)
* **Responsabilidade:** Implementar o código e testes previstos no plano, sem atalhos.
* **Superpower obrigatório:** `superpowers:executing-plans`.
* **Skill requerida:** `ponytail` no nível `full` (`/ponytail full`) — menor diff que cumpre o plano validado. Sem a skill instalada no CLI, aplique o princípio na mão e registre isso no fechamento da etapa.
* **Regras de Execução:**
  1. Carregar e ler o plano mais recente em `docs/superpowers/plans/`.
  2. Executar cada tarefa individualmente:
     - Escrever o teste automatizado correspondente antes do código.
     - Executar o teste e certificar-se de que falhou pelo motivo esperado.
     - Escrever o código mínimo de produção para fazê-lo passar: reuse o que já existe no repo, mantenha camadas e convenções atuais e não crie abstração, wrapper, flag, config ou código "para depois" que o plano não pediu.
     - Preguiça é na solução, nunca na mudança: termine chamadores, testes e fixtures que o diff quebrar, e jamais corte validação, tratamento de erro, segurança, acessibilidade ou item do plano. Atalho com limite conhecido leva comentário `shortcut: <o limite>, <quando revisar>`.
     - Executar a suíte de testes e garantir aprovação.
     - Fazer commit da tarefa: `git commit -m "feat/fix: <resumo da tarefa>"`.
     - Marcar a tarefa no documento de plano com `- [x]`.
  3. **Execução da Task Final (Handoff para o AGY):**
     Ao concluir todas as tarefas de código e testes, o Codex **deve executar a Task Final descrita no plano**, disparando o comando do Orca para abrir a aba do AGY e marcando a respectiva checkbox `- [x]`.

---

### Etapa 3: AGY (Revisor)
* **Responsabilidade:** Auditoria rigorosa de qualidade, execução de testes e encerramento do ciclo.
* **Superpowers requeridos:** `superpowers:requesting-code-review` e `superpowers:verification-before-completion`.
* **Checklist de Auditoria:**
  1. Executar o comando real da suíte de testes do projeto (ex.: `npm test`, `pytest`, `cargo test`, etc.).
  2. Executar linter/verificação estática se disponível.
  3. Inspecionar `git diff` contra a branch base para verificar conformidade com a arquitetura definida na spec.
* **Desfecho do Review:**
  * **Cenário A (Aprovado):**
    - Todos os testes passaram e o diff cumpre integralmente o plano.
    - O AGY imprime no terminal o resumo de aprovação (`Ready to merge`) e instruções finais.
  * **Cenário B (Falhas encontradas):**
    - Salvar o relatório estruturado em `docs/superpowers/reviews/YYYY-MM-DD-<feature>-review.md` com as seções:
      - `### Strengths`
      - `### Issues (Critical / Important / Minor)` com referências `arquivo:linha`
      - `### Recommendations`
      - `### Assessment`
    - Imprimir alerta claro no terminal com a lista de pendências e **pausar para intervenção do usuário**.

---

## Comandos Úteis do Orca ADE

| Ação | Comando Orca CLI |
|---|---|
| Obter workspace atual | `orca worktree current --json` |
| Abrir aba (TUI interativa) no workspace atual | `orca terminal create --worktree active --title "<titulo>" --focus --command "<agente-interativo>" --json` |
| Aguardar TUI pronta antes do prompt | `orca terminal wait --terminal <handle> --for tui-idle --timeout-ms 120000 --json` |
| Enviar comando a terminal | `orca terminal send --terminal <handle> --text "<texto>" --enter --json` |
| Aguardar encerramento | `orca terminal wait --terminal <handle> --for exit --timeout-ms <ms>` |

---

## Red Flags - Erros Comuns

- **NUNCA** gerar o plano sem a `Task Final` de acionamento do AGY embutida no próprio documento markdown.
- **NUNCA** abrir o Codex sem plano validado: no modo `aprovacao`, sem aprovação expressa do usuário; no modo `sozinho`, sem conferir que plano e spec existem e foram comitados.
- **NUNCA** criar worktrees secundários separados para esse fluxo; a flag `--worktree active` deve ser sempre usada para manter o trabalho no mesmo diretório local.
- **NUNCA** permitir que o Codex comite código sem os testes automatizados descritos em cada tarefa do plano.
- **NUNCA** aceitar o ponytail como desculpa para pular teste, validação, segurança ou item do plano: ele encurta a solução, não o acabamento da mudança.
- **NUNCA** ligar o ponytail no AGY (Etapa 3): quem audita não julga com o mesmo viés de economia de quem planejou e executou.
- **NUNCA** aprovar o review no AGY baseado apenas em leitura visual de código: a suíte real de testes deve ser executada obrigatoriamente.
- **NUNCA** despachar nenhum dos 4 agentes (Claude Code, Codex, AGY, OpenCode) em modo não-interativo: todo agente nasce como TUI interativa (`--focus` + `wait --for tui-idle`), e o prompt é injetado depois via `terminal send`, sempre após a **Validação de abertura**: 1ª falha de `satisfied: false` (duas tentativas) → fallback automático para o próximo agente, uma tentativa; 2ª falha → interrompa e avise o usuário; jamais recaia em `-p`/`exec`/`run`.
