[Início](Home) › Interface e marca › Temas claro/escuro

# Temas claro/escuro

> Como o painel alterna entre o shell escuro (default) e o claro, onde os tokens mudam, como o tema
> persiste e por que trocar de tema re-renderiza os painéis.

| | |
|---|---|
| **Última revisão** | 2026-09-10 |
| **Fontes** | [`Dashboards/index.html`](https://github.com/FabioLiger/dashboards-alcohol/blob/master/Dashboards/index.html) L17–L61, L2500–L2507 |
| **Páginas relacionadas** | [Tokens CSS](Tokens-CSS) · [Acessibilidade e contraste](Acessibilidade-e-Contraste) · [Boot](Boot) |

## Mecânica

O tema é controlado pelo atributo `data-theme` no `<html>`:

- **Escuro** = ausência do atributo (default, definido em `:root`).
- **Claro** = `html[data-theme="light"]`, que sobrescreve os tokens de cor.

O botão `#btnTheme` (boot L2502) alterna o atributo, grava em `localStorage['nitro-theme']` e, se há
dataset, chama `renderAll()`.

```mermaid
flowchart LR
    CLICK[#btnTheme] --> TOGGLE[data-theme = light/dark]
    TOGGLE --> SAVE[localStorage nitro-theme]
    TOGGLE --> RR{APP.ds?}
    RR -->|sim| RENDER[renderAll]
    BOOT[boot] --> READ[lê nitro-theme] --> APPLY[aplica antes do 1º render]
```

## Por que re-renderizar ao trocar de tema

> [!IMPORTANT]
> Muitos SVGs usam **cores calculadas em JS** que não são tokens CSS: `rampColor`, `corrColor`,
> `CONT_COLOR`, `textOn`. Essas cores são gravadas como atributos `fill`/`background` no momento do
> render e **não** reagem à troca de `data-theme` sozinhas. Por isso o botão chama `renderAll()` — é
> o que reconcilia, por exemplo, o texto das células de correlação ([`textOn`](Referência-de-Funções#texton))
> com o novo fundo.

## Persistência

`nitro-theme` guarda `'light'` ou `'dark'` em `localStorage` (envolto em `try/catch`). No boot, é
lido e aplicado **antes** de qualquer render, evitando flash de tema errado.

## Tokens que mudam

Ver a tabela completa em [Tokens CSS](Tokens-CSS#tokens-de-tema). Os mais
sensíveis:

| Token | Papel | Cuidado |
|---|---|---|
| `--accent` | texto/borda de destaque | Citron no escuro, **olive `#5F7A00`** no claro (contraste). |
| `--logo` | wordmark | Citron no escuro, admiral no claro. |
| `--nodata` | país sem dado | Azul escuro × cinza claro. |
| `--surface` | fundo do card | Fundo azul × branco. |

## Teste obrigatório nos dois temas

> [!WARNING]
> **Regressões de contraste no tema claro já aconteceram mais de uma vez** ([`CLAUDE.md`](https://github.com/FabioLiger/dashboards-alcohol/blob/master/CLAUDE.md)).
> Toda alteração visual deve ser testada nos **dois temas**. Ver
> [Acessibilidade e contraste](Acessibilidade-e-Contraste) e o
> [roteiro de testes manuais](Roteiro-de-Testes-Manuais).

---

### Veja também
- [Tokens CSS](Tokens-CSS)
- [Acessibilidade e contraste](Acessibilidade-e-Contraste)
- [Roteiro de testes manuais](Roteiro-de-Testes-Manuais)
