[Início](Home) › Operação › Automações e rotinas

# Automações e rotinas

> As skills do projeto e as rotinas agendadas que orbitam o painel: jornal diário, geração de
> documentação, fluxo de issues/PRs e o estilo de commit. Esta documentação é produzida por uma
> dessas rotinas.

| | |
|---|---|
| **Última revisão** | 2026-09-10 |
| **Fontes** | [`.claude/skills/`](https://github.com/FabioLiger/dashboards-alcohol/tree/master/.claude/skills); [`CLAUDE.md`](https://github.com/FabioLiger/dashboards-alcohol/blob/master/CLAUDE.md) (seções *Commits* e *Jornal diário*) |
| **Páginas relacionadas** | [Contribuindo](Contribuindo) · [Invariantes](Invariantes) · [Troubleshooting](Troubleshooting) |

## Skills do projeto (`.claude/skills/`)

| Skill | Papel |
|---|---|
| `commit-fofinho-apocaliptico` | Escreve **toda** mensagem de commit do repo: diminutivo, tom fofinho-apocalíptico, emojis, mantendo o prefixo Conventional Commits. |
| `jornal-apuracao` | Repórter do jornal: só lê o GitHub e grava o dossiê em `Jornal/apuracao/AAAA-MM-DD.json`. |
| `jornal-diagramacao` | Editor do jornal: monta o HTML a partir de `referencias/modelo.html` e envia via `enviar-email.ps1`. |

## Rotinas agendadas (nível do usuário)

Vivem em `~/.claude/scheduled-tasks/`. As que tocam este projeto:

| Rotina | Quando | O que faz |
|---|---|---|
| `jornal` | 21:00 diário | Fecha a edição do *Diário da Deixa Comigo* (apura → diagrama → e-mail). |
| **`documentacao-site`** | sexta 14:00 | **Esta rotina** — gera/atualiza `Dashboards_alcohol/Documentacao/` (o site). |
| `documentacao-app` | (própria) | Documenta o app Android (`../app`) — agente separado. |
| `correo-de-issues` | (própria) | Abre/gerencia issues no GitHub. |
| `resolucao-de-issues-pr` | (própria) | Resolve issues e abre PRs. |
| `merge-prs-dashboards-alcohol` | (própria) | Mergeia PRs quando o working tree está limpo. |

> [!NOTE]
> Papéis são **separados por design**. A rotina de documentação (esta) e o jornal são **somente
> leitura** do código: não abrem issue, não commitam, não mergeiam. Quem escreve no repositório são
> as rotinas de issues/PR/merge. Ver [Contribuindo](Contribuindo).

## Como a documentação é gerada

```mermaid
flowchart LR
    CRON[sexta 14h] --> DIAG[diagnóstico: estado.json vs HEAD/hashes]
    DIAG --> MODE{mudou?}
    MODE -->|1ª vez| CREATE[cria estrutura completa]
    MODE -->|código mudou| UPDATE[modo ATUALIZAÇÃO]
    MODE -->|nada mudou| ENH[modo APRIMORAMENTO: ≥5 melhorias do backlog]
    CREATE & UPDATE & ENH --> VALID[valida links + refs de linha]
    VALID --> META[atualiza estado.json + backlog + CHANGELOG]
```

Detalhes de cada modo e do controle de estado em [`_meta/estado.json`](Estado-da-Geração) e no
[CHANGELOG](CHANGELOG).

## Limites das rotinas de documentação

> [!IMPORTANT]
> A rotina `documentacao-site` escreve **somente** dentro de `Dashboards_alcohol/Documentacao/`.
> Não altera `index.html`, `CLAUDE.md`, `README.md`, `.gitignore`, skills; não faz `git add`,
> commit, push, PR ou issue; não toca no working tree. Usa git apenas para leitura. Bug encontrado
> vira registro no [backlog](Backlog-de-Melhorias), nunca correção.

## Relação com o app Android

O app Android (`../app`) tem **agente próprio** (`documentacao-app`). Onde houver paridade de
comportamento, esta documentação apenas **linka** para a dele:

> [!CAUTION] A confirmar
> A documentação do app (`../../app/Documentacao/README.md`) ainda **não existe** no momento desta
> execução — a pasta `../app/Documentacao` não foi encontrada. Quando o agente do app rodar, o link
> passará a resolver. Registrado no [backlog](Backlog-de-Melhorias).

---

### Veja também
- [Contribuindo](Contribuindo)
- [Invariantes](Invariantes)
- [CHANGELOG](CHANGELOG)
