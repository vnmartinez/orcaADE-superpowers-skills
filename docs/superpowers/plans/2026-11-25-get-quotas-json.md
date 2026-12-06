# Get Quotas JSON Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [x]`) syntax for tracking.

**Goal** Emitir um documento JSON sob demanda e preservar o formato por linhas.

**Architecture** Manter a coleta atual. Projetar registros no AWK e agrupar os fragmentos em arrays.

**Tech Stack** Bash, AWK e Node.js exclusivamente para validar os testes.

**Spec** [Contrato de saída](../specs/2026-11-25-get-quotas-json-design.md)

> **Substituição aprovada em 2026-12-06:** a validação descrita com `Node.js` foi implementada com comparação byte-a-byte (`cmp -s`) contra o JSON esperado literal (here-doc), pela regra do repositório "nada de node/jq/python". Mesma cobertura, bash puro.

## Restrições

Manter a branch `feat/get-quotas-json`. Sem merge ou push. Os únicos utilitários novos permitidos na serialização são awk/sed/grep/tr/cut. Manter as chamadas preexistentes de coleta. Reutilizar as fixtures e gerar variações somente em diretório temporário.

## Tarefa 1 — Documento completo e regressão da saída legada

**Arquivos** `orca-superpowers-orchestration-auto/scripts/get-quotas.sh` e `tests/test-orchestration-auto.sh`. Entradas `tests/fixtures/agent-installed.json` e `tests/fixtures/account-list.json`.

- [x] Criar `test_fixture_lines_exact`. Antes de mudar o coletor, salvar stdout integral de `run_collector_fixture` como here-doc do teste. Comparar com `cmp -s` em arquivos temporários, incluindo LF final. Usar os contadores da suíte.
- [x] Criar `test_json_fixture` e invocá-lo antes do resumo. Rodar o coletor com as mesmas fixtures e `--json`. Passar stdout por stdin a `node -e` e usar `JSON.parse(require("node:fs").readFileSync(0, "utf8"))` e `node:assert/strict`. Falha do processo ou ausência do parser conta como falha.
- [x] Usar `deepStrictEqual` no objeto inteiro. Esperar `source: "orca"` e IDs `claude,codex,opencode,opencode2,antigravity,copilot`, apenas Claude com default true. Para os cinco campos opcionais das quotas, esperar Claude `(5,66,weekly,66,pro)`, Codex `(0,74,weekly,74,plus)`, Antigravity `(12,6,session,12,null)` e cinco nulls nos indisponíveis `gemini,kimi,opencodeGo`. Usar os quatro nomes e grupos originais dos buckets Antigravity em ordem, com janelas `10080,300,10080,300` e percentuais `6,12,0,0`. Assegurar ausência de campos fora dessa projeção, incluindo dados da conta inativa.
- [x] Rodar `bash tests/test-orchestration-auto.sh`. Confirmar que o formato por linhas passa e `test_json_fixture` falha por flag desconhecida.
- [x] Adicionar a flag e atualizar `usage`. Passar o modo aos parsers e emitir `JSON_INSTALLED|`, `JSON_QUOTA|` e `JSON_BUCKET|` seguidos dos objetos definidos na spec. Manter `SOURCE|` e as linhas fixas do fallback. Criar `render_json` para ler stdin, separar no primeiro pipe, armazenar por categoria e escrever os arrays sem vírgula final. Capturar stdout de `main` somente no modo JSON e chamar o emissor após sucesso da coleta.
- [x] Limitar o primeiro ciclo às entradas da fixture original. Implementar os escapes, a validação numérica e a cobertura do fallback no segundo ciclo.
- [x] Rodar `bash tests/test-orchestration-auto.sh`, exigir `FAIL=0` e commitar os dois arquivos.

## Tarefa 2 — Escapes, dados incompletos e rotas de saída

**Arquivos** Os mesmos da tarefa 1.

**Pontos de revisão** Preservar escapes e pipes nos rótulos, distinguir zero de ausência, rejeitar tipos numéricos incorretos, omitir buckets de provedor indisponível e manter arrays vazios em todas as rotas sem registros.

- [x] Criar `test_json_edge_cases`. Derivar entradas das fixtures via Node no teste. Montar um nome e um grupo contendo aspas, barra invertida, pipe e quebra de linha, e comparar os valores decodificados após parse. Usar percentual false no segundo bucket e exigir sua exclusão. Usar decimais em empate e exigir `worstWindow: "session"`. Trocar o status do provedor para `error` e exigir `unavailable`, cinco nulls e nenhum bucket dele. Injetar marcadores sintéticos de e-mail e token nos campos `accounts`, `usageMetadata` e `error`, e exigir que stdout não os contenha.
- [x] Criar `test_json_empty_fallback_and_error`. Com fixtures derivadas contendo `agents: []` e `rateLimits: {}`, exigir `{source:"orca",installed:[],quotas:[],buckets:[]}`. Para fallback, usar PATH temporário com os utilitários necessários, sem Orca/curl, HOME e CODEX_HOME temporários vazios, `CLAUDE_OAUTH_TOKEN=` e a fixture vazia de agentes. Exigir `direct-curl`, seis quotas indisponíveis em ordem `claude,codex,antigravity,gemini,kimi,opencodeGo`, e arrays vazios de agentes e buckets. Com arquivo explícito inexistente, exigir exit 1, stdout vazio e diagnóstico em stderr.
- [x] Rodar `bash tests/test-orchestration-auto.sh` e confirmar a falha dos casos novos de escape ou validação ainda sem tratamento.
- [x] No modo JSON, preservar cada par de escape do token textual no scanner, inclusive o prefixo de escapes Unicode, e emitir o lexema entre aspas. Validar a gramática de números JSON antes de calcular a janela ou emitir números. Mapear números inválidos da quota para null e descartar buckets incompletos. Completar a conversão do fallback e a propagação de exit 1 conforme os testes.
- [x] Rodar `bash -n orca-superpowers-orchestration-auto/scripts/get-quotas.sh`, `bash tests/test-orchestration-auto.sh` e `git diff --check`. Exigir `FAIL=0` e commitar os dois arquivos.
