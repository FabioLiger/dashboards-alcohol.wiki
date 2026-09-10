[Início](Home) › Guias › Contribuindo

# Contribuindo

> Regras práticas para editar o `index.html` sem quebrar encoding, invariantes ou o fluxo de
> commits do projeto.

| | |
|---|---|
| **Última revisão** | 2026-09-10 |
| **Fontes** | [`CLAUDE.md`](https://github.com/FabioLiger/dashboards-alcohol/blob/master/CLAUDE.md) (seções *Editando* e *Commits*) |
| **Páginas relacionadas** | [Invariantes](Invariantes) · [Automações e rotinas](Automações-e-Rotinas) · [Roteiro de testes manuais](Roteiro-de-Testes-Manuais) |

## Onde editar

`Dashboards/index.html` é a **fonte da verdade** — edite-o diretamente. Ele nasceu da concatenação
de `part1.html` + `app1.js` + `app2.js` por um `build.ps1` no scratchpad, mas esses arquivos são
**efêmeros** (git-ignorados) e **não devem ser recriados**.

## Encoding

> [!WARNING]
> O arquivo é **UTF-8 sem BOM** e cheio de acentos. `sed` e `perl` neste ambiente **comem barras
> invertidas** em literais de regex — o `̀` já virou `0300` no `normalize('NFD')` mais de uma vez.
> Por isso o código usa `new RegExp('[\\u0300-\\u036f]','g')` em vez de literal. Para trechos com
> escapes, use a ferramenta **Edit** e confira com `grep -n … | cat -A`.

- Nunca salvar com `Set-Content`/`Out-File` do PowerShell 5.1 (corrompem acentos).
- Preservar o UTF-8 sem BOM.

## Preserve as invariantes

Antes de salvar, releia [Invariantes](Invariantes). As mais fáceis de quebrar sem
querer:

- embutir número de consumo "de teste" (invariante 1);
- adicionar um `fetch()`/CDN de código (invariante 2);
- cravar cor citron em texto no tema claro ([contraste](Acessibilidade-e-Contraste));
- mexer em `buildPaths` e derrubar o [corte no antimeridiano](Projeção-e-Mapa#corte-no-antimeridiano);
- adicionar filtro sem refletir em `filterSummary`/`chatSyncCtx` ([guia](Guia-Como-Adicionar-Filtro)).

## Teste antes de dar por pronto

Percorra o [roteiro de testes manuais](Roteiro-de-Testes-Manuais) nos **dois
temas**. Não há CI nem lint — o teste manual é a rede de segurança.

## Commits

> [!IMPORTANT]
> **Todo commit** deste repositório — em qualquer sessão, skill ou rotina — usa a skill
> [`commit-fofinho-apocaliptico`](Automações-e-Rotinas) para escrever a mensagem.
> Estilo: diminutivo, tom fofinho porém apocalíptico, muitos emojis, **mantendo** o prefixo
> Conventional Commits (`fix:`, `feat:`, …). Invoque a skill antes de `git commit`. Vale também para
> `/code-review --fix` e qualquer automação.

## Fluxo de bugs

Bug encontrado é registrado (issue via rotina `correo-de-issues`, ou no
[backlog](Backlog-de-Melhorias) desta documentação) e corrigido pelo fluxo normal
(`resolucao-de-issues-pr` → `merge-prs-dashboards-alcohol`). A **documentação nunca corrige código**
— só descreve. Ver [Automações e rotinas](Automações-e-Rotinas).

## Não toque (fora do escopo da documentação)

A rotina de documentação escreve **somente** em `Documentacao/`. `index.html`, `CLAUDE.md`,
`README.md`, `.gitignore`, skills e o working tree do usuário ficam intocados por ela.

---

### Veja também
- [Invariantes](Invariantes)
- [Roteiro de testes manuais](Roteiro-de-Testes-Manuais)
- [Automações e rotinas](Automações-e-Rotinas)
