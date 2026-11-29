# Métricas de tokens: pos-melhorias (2026-11-29)

Janela: 2026-11-23 a 2026-11-29 (UTC). Tokens da Parte A = ESTIMATIVA (caracteres/4).

## A. Contexto fixo

Skills: 67 | Agentes: 11 | Commands: 6

Ignorados (sem SKILL.md): synced

### Sempre carregado

| Item | Arquivos | Palavras | Caracteres | Tokens (est.) |
|---|---|---|---|---|
| CLAUDE.md | 1 | 1.359 | 8.933 | 2.233 |
| Skills (name+description) | 67 | 2.321 | 16.876 | 4.219 |
| Agentes (name+description) | 11 | 255 | 2.145 | 536 |
| Commands (name+description) | 6 | 138 | 1.060 | 265 |
| **Total** |  | 4.073 | 29.014 | 7.253 |

### Carregado sob demanda (arquivo inteiro)

| Item | Arquivos | Palavras | Caracteres | Tokens (est.) |
|---|---|---|---|---|
| Skills | 67 | 76.001 | 510.039 | 127.514 |
| Agentes | 11 | 5.638 | 38.442 | 9.612 |
| Commands | 6 | 540 | 4.376 | 1.094 |

### Top 15 descrições de skill

| Skill | Palavras | Caracteres | Tokens (est.) |
|---|---|---|---|
| impeccable | 121 | 925 | 231 |
| mobile-native | 127 | 771 | 193 |
| animate-expo | 84 | 555 | 139 |
| write-swift | 76 | 513 | 128 |
| ponytail-review | 62 | 507 | 127 |
| animate | 75 | 499 | 125 |
| improve-animations | 77 | 485 | 121 |
| animation-vocabulary | 76 | 464 | 116 |
| apple-design | 52 | 457 | 114 |
| ask-sonner | 69 | 453 | 113 |
| ponytail-audit | 61 | 448 | 112 |
| ponytail-debt | 62 | 431 | 108 |
| find-animation-opportunities | 59 | 406 | 102 |
| graphify | 54 | 383 | 96 |
| design-presets | 48 | 381 | 95 |

### Top 15 SKILL.md inteiros

| Skill | Palavras | Caracteres | Tokens (est.) |
|---|---|---|---|
| design-taste-frontend | 12.853 | 87.126 | 21.782 |
| write-swift | 6.053 | 42.214 | 10.554 |
| graphify | 5.211 | 41.216 | 10.304 |
| humanizer | 4.593 | 28.696 | 7.174 |
| emil-design-eng | 3.865 | 27.029 | 6.757 |
| apple-design | 3.479 | 22.880 | 5.720 |
| animate-expo | 2.840 | 17.785 | 4.446 |
| mobile-native | 2.690 | 16.787 | 4.197 |
| animation-vocabulary | 2.208 | 13.181 | 3.295 |
| impeccable | 1.616 | 12.131 | 3.033 |
| animate | 1.856 | 11.779 | 2.945 |
| ask-matt | 1.769 | 11.403 | 2.851 |
| writing-for-agents | 1.777 | 10.882 | 2.720 |
| find-animation-opportunities | 1.480 | 9.710 | 2.428 |
| teach | 1.488 | 9.506 | 2.376 |

## B. Uso real (transcripts)

| Métrica | Valor |
|---|---|
| Arquivos .jsonl | 246 |
| Linhas malformadas | 0 |
| Linhas assistant na janela | 3.032 |
| Mensagens únicas (dedup message.id) | 1.434 |
| Sessões principais | 7 |
| Execuções de subagente | 41 |
| Mensagens em principais | 430 |
| Mensagens em subagentes | 1.004 |

### Totais de usage

| Campo | Tokens |
|---|---|
| input_tokens | 3.062 |
| cache_creation_input_tokens | 15.858.718 |
| cache_read_input_tokens | 254.882.886 |
| output_tokens | 1.993.484 |

### Por modelo

| Modelo | Msgs | input | cache_creation | cache_read | output |
|---|---|---|---|---|---|
| claude-sonnet-5-5 | 792 | 1.608 | 7.967.193 | 109.547.145 | 1.340.227 |
| claude-opus-5-5 | 616 | 1.432 | 7.629.132 | 144.766.317 | 623.252 |
| <synthetic> | 15 | 0 | 0 | 0 | 0 |
| claude-haiku-5-5 | 11 | 22 | 262.393 | 569.424 | 30.005 |

### Por sessão principal

| Métrica | Mediana | Média | p90 |
|---|---|---|---|
| Entrada total (in+cc+cr) | 4.766.101 | 17.599.824,6 | 58.765.392 |
| Output | 23.570 | 57.636,3 | 214.295 |
| Chamadas | 38 | 61,4 | 172 |

### Contexto inicial (1a chamada: in+cc+cr) - métrica-chave

| Tipo | n | Mediana | Mín | Máx |
|---|---|---|---|---|
| Sessão principal | 7 | 91.007 | 50.673 | 270.302 |
| Subagente | 41 | 70.150 | 9.480 | 71.539 |

### Top 10 sessões principais por entrada total

| Projeto | sessionId | Entrada total | Chamadas |
|---|---|---|---|
| -Users-bea-workspace-LiveStream | 03673fed-248b-475c-ab78-93813eb86874 | 58.765.392 | 172 |
| -Users-bea-Workspace-workflow-claude-codex-etc | 6ac364d3-76d7-4db0-b8e0-53df6e6dc384 | 34.639.691 | 110 |
| -Users-bea-Workspace-tcc | d4ad310f-e459-42d1-80e5-447efbba5865 | 24.522.879 | 103 |
| -Users-bea-workspace-ETIPI | e0fcb63d-64d4-435f-8008-91b1b085bf3b | 4.766.101 | 38 |
| -private-tmp-claude-501--Users-bea-Library-Application-Support-Claude-scratch-workspaces-86d364b6-ab27-4ae3-8d07-76141791dc9b-3530d8ce-c245-4b8f-b268-b2bcca81dbea-scratch-2026-11-21-d52f8c-6ac364d3-76-zb3e5r | f554e397-52af-429a-9806-a6a70f3b7c5b | 245.776 | 3 |
| -Users-bea-Workspace-workflow-claude-codex-etc | b780dd22-ad20-4869-a760-f6e41a155a7c | 168.654 | 3 |
| -Users-bea-workspace-Projetos-laesa-app-laesa | 7240b6f6-c4d7-438d-b47b-9400a8cbec5a | 90.279 | 1 |
