# Code Review — Plugin Multiagente (`orcaADE-superpowers-skills`)

**Data:** 2026-11-25
**Branch:** `main`
**Commits auditados:** `46b6731`, `7919e0c`, `7fd2fe2`, `d5b4538` (diff `46b6731~1..d5b4538`)
**Spec:** `docs/superpowers/specs/2026-11-25-plugin-multiagente-design.md`
**Plano:** `docs/superpowers/plans/2026-11-25-plugin-multiagente.md`
**Veredito:** **FALHA (Needs fixes — 1 achado Importante, 2 achados Minor)**

---

## 1. Achados

### [Importante] `install_flow` propaga cópia canônica ignorada (`SKIP`) para destinos dedicados e grava digest falso no estado

- **Local:** `scripts/install-skills.sh` (`install_flow`, linhas 683–795)
- **Descrição:**
  Quando o destino canônico `.agents/skills/<skill>` já existe com conteúdo divergente não gerenciado (sem `--force`), `install_flow` emite `ACTION|SKIP|<skill>|.agents/skills/<skill>|unmanaged-conflict` e preserva a cópia divergente intacta (linhas 700–703). Contudo, o laço segue imediatamente para `# Dedicated agent targets` (linhas 708–795) usando `$canon_abs` como fonte:
  1. Se o destino dedicado (ex.: `.gemini/config/skills/<skill>` ou `.claude/skills/<skill>`) não existir, ele cria um symlink apontando para a **cópia divergente/antiga** (ou, em fallback de cópia como no Windows sem Developer Mode, copia a pasta divergente para o agente).
  2. Em seguida, grava `TARGET|...|1.0.0|<src_digest>` em `.agents/.orca-superpowers-installed` usando o `$src_digest` do **repositório** em vez do digest real do diretório materializado.
  3. Na execução seguinte, `cur_digest != src_digest` faz o instalador emitir `ACTION|UPDATE` em loop infinito, copiando novamente a cópia canônica divergente a cada execução e quebrando a idempotência.
  4. Esse cenário já ocorre no `--dry-run` real desta máquina para `orca-superpowers-orchestrator` (`ACTION|SKIP` em `.agents/skills/...` seguido de `ACTION|LINK` em `.gemini/config/skills/orca-superpowers-orchestrator`).
- **Comando de reprodução:**
  ```bash
  tmp="$(mktemp -d)"
  mkdir -p "$tmp/.agents/skills/orca-superpowers-orchestrator"
  printf 'custom old\n' > "$tmp/.agents/skills/orca-superpowers-orchestrator/SKILL.md"
  HOME="$tmp" bash scripts/install-skills.sh --agents-file tests/fixtures/plugin-agents-minimal.json --skill orca-superpowers-orchestrator
  cat "$tmp/.agents/.orca-superpowers-installed"
  HOME="$tmp" bash scripts/install-skills.sh --agents-file tests/fixtures/plugin-agents-minimal.json --skill orca-superpowers-orchestrator
  rm -rf "$tmp"
  ```
- **Saída observada na reprodução:**
  ```text
  === Run 1 ===
  PLUGIN|superpowers-skills|1.0.0|global|apply|agents:claude,codex,antigravity,future-cli
  ACTION|SKIP|orca-superpowers-orchestrator|.agents/skills/orca-superpowers-orchestrator|unmanaged-conflict
  Warning: unmanaged copy exists at .agents/skills/orca-superpowers-orchestrator (use --force to backup and replace)
  ACTION|COPY|orca-superpowers-orchestrator|.claude/skills/orca-superpowers-orchestrator|
  ACTION|COPY|orca-superpowers-orchestrator|.gemini/config/skills/orca-superpowers-orchestrator|
  SUMMARY|installed=0|updated=0|linked=0|copied=2|kept=0|skipped=1|backed_up=0|removed=0
  === State after Run 1 ===
  # orca-superpowers-skills state v1
  TARGET|claude|orca-superpowers-orchestrator|.claude/skills/orca-superpowers-orchestrator|copy|1.0.0|3424129743-56
  TARGET|antigravity|orca-superpowers-orchestrator|.gemini/config/skills/orca-superpowers-orchestrator|copy|1.0.0|3424129743-56
  === Run 2 ===
  ACTION|SKIP|orca-superpowers-orchestrator|.agents/skills/orca-superpowers-orchestrator|unmanaged-conflict
  ACTION|UPDATE|orca-superpowers-orchestrator|.claude/skills/orca-superpowers-orchestrator|
  ACTION|UPDATE|orca-superpowers-orchestrator|.gemini/config/skills/orca-superpowers-orchestrator|
  SUMMARY|installed=0|updated=2|linked=0|copied=0|kept=0|skipped=1|backed_up=0|removed=0
  ```
- **Correção esperada:**
  Registrar uma flag por skill (ex.: `canon_skipped=1`) quando o canônico cair no ramo `SKIP` (`unmanaged-conflict`) e impedir que `# Dedicated agent targets` crie ou atualize links/cópias a partir de um canônico ignorado (emitindo `ACTION|SKIP|<skill>|<dest_rel>|canonical-skipped` e incrementando `c_skipped`, sem gravar entrada falsa no arquivo de estado), cobrindo o cenário com teste na suíte `tests/test-plugin-installer.sh`.

### [Minor] `--uninstall --agent <x>` não rastreia agentes shared no estado

- **Local:** `scripts/install-skills.sh` (`uninstall_flow`, linhas 909–917)
- **Descrição:** O recibo `.orca-superpowers-installed` grava linhas `TARGET|` apenas para agentes com pasta dedicada (`claude`, `antigravity`, etc.), não para agentes que usam diretamente `.agents/skills` (como `codex`). Se o usuário instalar para `claude,codex` e depois rodar `--uninstall --agent claude`, `rem_targets` conta apenas linhas `TARGET|`, encontra `0` e remove também a cópia canônica `.agents/skills/<skill>`.

### [Minor] `cleanup_tmp_dirs` na suíte de testes usa word-splitting

- **Local:** `tests/test-plugin-installer.sh` (linhas 16–24)
- **Descrição:** `for d in $TMP_DIRS` não suportaria `TMPDIR` com espaços. O instalador `scripts/install-skills.sh` em si passou nos testes isolados com espaços em `HOME` e `--target-dir`.

---

## 2. Evidências Executadas

### Suítes automatizadas (Git Bash)

1. `bash tests/test-plugin-installer.sh`
   - **Resultado:** `Summary: PASS=179 FAIL=0` | exit code `0`
2. `bash tests/test-orchestration-auto.sh`
   - **Resultado:** `Summary: PASS=136 FAIL=0` | exit code `0`

### Execução real do instalador (sem escrita)

- `bash scripts/install-skills.sh --list` (exit code `0`):
  ```text
  superpowers-skills (Orca Superpowers Skills) v1.0.0
    - orca-superpowers-orchestrator
    - orca-superpowers-orchestration-auto
    - orca-superpowers-review-loop
    - orca-superpowers-merge
  ```
- `orca agent installed --worktree active --json` retornou: `claude` (`default: true`), `codex`, `opencode`, `opencode2`, `antigravity`, `copilot`.
- `bash scripts/install-skills.sh --dry-run` (exit code `0`):
  ```text
  PLUGIN|superpowers-skills|1.0.0|global|dry-run|agents:claude,codex,opencode,opencode2,antigravity,copilot
  ACTION|SKIP|orca-superpowers-orchestrator|.agents/skills/orca-superpowers-orchestrator|unmanaged-conflict
  Warning: unmanaged copy exists at .agents/skills/orca-superpowers-orchestrator (use --force to backup and replace)
  ACTION|SKIP|orca-superpowers-orchestrator|.claude/skills/orca-superpowers-orchestrator|unmanaged-conflict
  Warning: unmanaged copy exists at .claude/skills/orca-superpowers-orchestrator (use --force to backup and replace)
  ACTION|LINK|orca-superpowers-orchestrator|.gemini/config/skills/orca-superpowers-orchestrator|
  ACTION|INSTALL|orca-superpowers-orchestration-auto|.agents/skills/orca-superpowers-orchestration-auto|
  ACTION|LINK|orca-superpowers-orchestration-auto|.claude/skills/orca-superpowers-orchestration-auto|
  ACTION|LINK|orca-superpowers-orchestration-auto|.gemini/config/skills/orca-superpowers-orchestration-auto|
  ACTION|KEEP|orca-superpowers-review-loop|.agents/skills/orca-superpowers-review-loop|adopted
  ACTION|KEEP|orca-superpowers-review-loop|.claude/skills/orca-superpowers-review-loop|adopted
  ACTION|LINK|orca-superpowers-review-loop|.gemini/config/skills/orca-superpowers-review-loop|
  ACTION|KEEP|orca-superpowers-merge|.agents/skills/orca-superpowers-merge|adopted
  ACTION|KEEP|orca-superpowers-merge|.claude/skills/orca-superpowers-merge|adopted
  ACTION|LINK|orca-superpowers-merge|.gemini/config/skills/orca-superpowers-merge|
  SUMMARY|installed=1|updated=0|linked=5|copied=0|kept=4|skipped=2|backed_up=0|removed=0
  ```

### Auditoria adicional de segurança, portabilidade e fidelidade

- **Espaços em caminhos e `--dry-run`:** Em `HOME` temporário com espaços (`my home dir`) e `--target-dir` com espaços (`my proj dir`):
  - `DRY_DIFF=CLEAN`
  - `SPACE_HOME_RUN2=SUMMARY|installed=0|updated=0|linked=0|copied=0|kept=12|skipped=0|backed_up=0|removed=0`
  - `SPACE_PROJ_LOCAL=SUMMARY|installed=4|updated=0|linked=0|copied=4|kept=0|skipped=0|backed_up=0|removed=0` (`OUTSIDE_EMPTY=CLEAN`)
  - `SPACE_UNINSTALL=SUMMARY|installed=0|updated=0|linked=0|copied=0|kept=0|skipped=0|backed_up=0|removed=12` (`SPACE_HOME_LEFT=0`)
- **`--uninstall --agent claude` parcial:** removeu apenas os 4 alvos de `.claude/skills` mantendo `.gemini/config/skills`, `.agents/skills` e `.orca-superpowers-installed` intactos.
- **Bash puro, LF, cross-platform e zero PII:**
  - `crlf=0` em todos os 5 arquivos novos; `backslash_lines=0` em `plugin/manifest.json`, `plugin/README.md` e `tests/fixtures/plugin-agents-minimal.json` (em `scripts/install-skills.sh` apenas 2 linhas de escape JSON `\\` no scanner `awk`).
  - Zero ocorrências reais de `python`, `python3`, `node`, `jq`, `pwsh`, `powershell`, `bats`, `cmd.exe`, `%APPDATA%`, `%TEMP%`, `USERPROFILE`, `organizationUuid`, `C:\Users` ou `@` (presentes apenas como padrões de asserção negativa em `tests/test-plugin-installer.sh`).
- **Preservação das 4 skills:** `git diff 46b6731~1..d5b4538 -- orca-superpowers-orchestrator orca-superpowers-orchestration-auto orca-superpowers-review-loop orca-superpowers-merge` retornou saída vazia.
- **Fidelidade ao plano, spec e `README.md` raiz:** Todos os checkboxes `- [x]` marcados no plano; `plugin/manifest.json` confere integralmente com a Seção 4 da spec; `README.md` raiz promove `bash scripts/install-skills.sh` e mantém a alternativa manual dos 5 destinos.

---

## Iteração 1

**Commits auditados:** `4eb096d`, `5765897`, `25b40ec` (diff `d5b4538..25b40ec`)
**Veredito:** **Ready to merge** (aprovado — 0 itens não resolvidos, 0 novos achados)

### 1. Itens resolvidos

1. **[Importante — Resolvido em `4eb096d`] `install_flow` não propaga canônico ignorado (`SKIP|unmanaged-conflict`) para destinos dedicados nem grava estado falso**
   - `scripts/install-skills.sh` inicializa `canon_skipped=0` por skill, marca `canon_skipped=1` no ramo `unmanaged-conflict`, bloqueia gravação de linhas `SHARED|` quando `canon_skipped=1` e emite `ACTION|SKIP|<skill>|<dest_rel>|canonical-skipped` para todos os destinos dedicados sem criar links/cópias nem linhas `TARGET|` falsas.
   - Coberto em `tests/test-plugin-installer.sh` por `test_installer_canonical_skip_does_not_propagate_or_loop_update`.

2. **[Minor — Resolvido em `5765897`] `--uninstall --agent <x>` rastreia consumidores `shared` no estado e preserva a cópia canônica**
   - `scripts/install-skills.sh` adiciona `is_shared_agent` e `build_shared_agents`, grava linhas `SHARED|<agent>|<skill>|<canon_rel>` em `.agents/.orca-superpowers-installed` durante `install_flow`, e atualiza `uninstall_flow` para remover apenas os `SHARED|` do(s) agente(s) filtrados, mantendo `.agents/skills/<skill>` enquanto houver qualquer `TARGET|` ou `SHARED|` restante para a skill.
   - Coberto em `tests/test-plugin-installer.sh` por `test_installer_uninstall_agent_tracks_shared_canonical_consumers` (casos `claude,codex`, `codex,opencode` e remoção em ambas as ordens).

3. **[Minor — Resolvido em `25b40ec`] `cleanup_tmp_dirs` em `tests/test-plugin-installer.sh` suporta `TMPDIR` com espaços**
   - `TMP_DIRS` migrado para array Bash (`TMP_DIRS=()`) com iteração `"${TMP_DIRS[@]}"`.
   - Coberto em `tests/test-plugin-installer.sh` por `test_cleanup_tmp_dirs_handles_spaces_in_tmpdir`.

### 2. Itens não resolvidos

Nenhum.

### 3. Novos achados e checagem de regressões

Nenhum achado novo. Verificação explícita das áreas impactadas pelas correções:
- **Idempotência:** segunda execução em instalação limpa resultou em `SUMMARY|installed=0|updated=0|linked=0|copied=0|kept=12|skipped=0|backed_up=0|removed=0` (exit `0`).
- **`--dry-run` sem escrita:** `DRY_EXISTS=0` em `HOME` temporário vazio; `--dry-run` sobre o `HOME` real desta máquina passou a emitir `canonical-skipped` para `.claude/skills/orca-superpowers-orchestrator` e `.gemini/config/skills/orca-superpowers-orchestrator` (`SUMMARY|installed=1|updated=0|linked=4|copied=0|kept=4|skipped=3|backed_up=0|removed=0`, exit `0`) em vez de propagar `ACTION|LINK`.
- **`--force`/backup:** com conflito não gerenciado em `.agents/skills/orca-superpowers-orchestrator`, `--force` gerou `ACTION|BACKUP|...`, instalou canônico e copiou os 2 alvos (`SUMMARY|installed=1|updated=0|linked=0|copied=2|kept=0|skipped=0|backed_up=1|removed=0`), e a execução seguinte estabilizou em `kept=3`.
- **`--local` e `--uninstall`:** em projeto isolado com `.claude` e `.codex`, `--local` gravou `CANONICAL|`, `SHARED|codex|`, `SHARED|antigravity|`, `SHARED|future-cli|` e `TARGET|claude|`; `--uninstall --agent claude` removeu apenas `.claude/skills/orca-superpowers-merge` (`removed=1`) preservando `.agents/skills/orca-superpowers-merge`.

### 4. Evidências executadas (Iteração 1)

#### Suítes automatizadas (Git Bash)

1. `bash tests/test-plugin-installer.sh`
   ```text
   Summary: PASS=208 FAIL=0
   EXIT_PLUGIN=0
   ```
2. `bash tests/test-orchestration-auto.sh`
   ```text
   Summary: PASS=136 FAIL=0
   EXIT_ORCH=0
   ```

#### Reprodução exata do Item 1

```text
=== Run 1 ===
PLUGIN|superpowers-skills|1.0.0|global|apply|agents:claude,codex,antigravity,future-cli
ACTION|SKIP|orca-superpowers-orchestrator|.agents/skills/orca-superpowers-orchestrator|unmanaged-conflict
Warning: unmanaged copy exists at .agents/skills/orca-superpowers-orchestrator (use --force to backup and replace)
ACTION|SKIP|orca-superpowers-orchestrator|.claude/skills/orca-superpowers-orchestrator|canonical-skipped
ACTION|SKIP|orca-superpowers-orchestrator|.gemini/config/skills/orca-superpowers-orchestrator|canonical-skipped
SUMMARY|installed=0|updated=0|linked=0|copied=0|kept=0|skipped=3|backed_up=0|removed=0
EXIT_RUN1=0

=== State after Run 1 (.agents/.orca-superpowers-installed) ===
# orca-superpowers-skills state v1

=== Run 2 ===
PLUGIN|superpowers-skills|1.0.0|global|apply|agents:claude,codex,antigravity,future-cli
ACTION|SKIP|orca-superpowers-orchestrator|.agents/skills/orca-superpowers-orchestrator|unmanaged-conflict
Warning: unmanaged copy exists at .agents/skills/orca-superpowers-orchestrator (use --force to backup and replace)
ACTION|SKIP|orca-superpowers-orchestrator|.claude/skills/orca-superpowers-orchestrator|canonical-skipped
ACTION|SKIP|orca-superpowers-orchestrator|.gemini/config/skills/orca-superpowers-orchestrator|canonical-skipped
SUMMARY|installed=0|updated=0|linked=0|copied=0|kept=0|skipped=3|backed_up=0|removed=0
EXIT_RUN2=0

=== Final State (.agents/.orca-superpowers-installed) ===
# orca-superpowers-skills state v1
```
