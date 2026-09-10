[Início](Home) › Referência › Tokens CSS

# Tokens CSS

> As custom properties de marca e tema, a grade de 12 colunas, os breakpoints responsivos e as
> paletas em JS. Referência para mexer em estilo sem quebrar contraste ou layout.

| | |
|---|---|
| **Última revisão** | 2026-09-10 |
| **Fontes** | [`Dashboards/index.html`](https://github.com/FabioLiger/dashboards-alcohol/blob/master/Dashboards/index.html) L17–L61, L155–L286, L552–L566, L948–L960 |
| **Páginas relacionadas** | [Temas claro/escuro](Temas-Claro-e-Escuro) · [Layout e cards](Layout-e-Cards) · [Acessibilidade](Acessibilidade-e-Contraste) |

## Cores de marca (fixas)

Definidas em `:root` (L18–L22):

| Token | Valor | Nome |
|---|---|---|
| `--admiral` | `#003663` | Admiral Blue |
| `--citron` | `#B9DA00` | Citron Yellow |
| `--chartreuse` | `#94C356` | Chartreuse Green |
| `--olive` | `#424B08` | Olive |
| `--white` | `#FFFFFF` | Pure White |

## Tokens de tema

O tema escuro é o **default** (`:root`); o claro sobrescreve em `html[data-theme="light"]` (L45).

| Token | Escuro (`:root`) | Claro (`[data-theme="light"]`) | Papel |
|---|---|---|---|
| `--bg` | `#001A31` | `#EEF3F7` | Fundo da página. |
| `--surface` | `#00305A` | `#FFFFFF` | Fundo dos cards. |
| `--txt` | `#EAF3FA` | `#00223F` | Texto principal. |
| `--txt-mute` | `#6E90AC` | `#7A97AE` | Texto auxiliar. |
| `--accent` | `var(--citron)` | `#5F7A00` | **Texto/borda** de destaque. |
| `--logo` | `var(--citron)` | `var(--admiral)` | Cor do wordmark. |
| `--nodata` | `#0B2740` | `#DCE6EE` | País sem dado no mapa. |
| `--line` | `rgba(185,218,0,.16)` | `rgba(0,54,99,.16)` | Bordas. |

> [!WARNING]
> **Citron puro não passa contraste sobre branco.** No tema claro, `--accent` vira `#5F7A00` (olive)
> só para **texto/borda**; preenchimentos (botões `.primary`, chips, barras) continuam usando
> `--citron`. O wordmark usa `fill="var(--logo)"` — não crave a cor. Ver
> [Acessibilidade](Acessibilidade-e-Contraste).

## Tokens de forma

| Token | Valor | Uso |
|---|---|---|
| `--r` | `4px` | raio pequeno. |
| `--r-lg` | `8px` | raio grande (dropzone, modais). |
| `--pad` | `22px` | padding padrão de card. |
| `--ease` | `cubic-bezier(.22,.8,.28,1)` | curva de animação. |
| `--shadow` | (varia por tema) | sombra de card/modal. |

## Grade de 12 colunas

Duas grades de 12 colunas (`repeat(12,1fr)`): a barra de filtros (L159) e o grid de cards (L265).

| Classe | Span | Onde |
|---|---|---|
| `.fgroup.c3/.c4/.c5/.c12` | 3/4/5/12 | filtros (métrica/faixa/continente/países). |
| `.card.c4/.c5/.c6/.c7/.c8` | 4/5/6/7/8 | cards (stats/corr/rank+cont/scatter/mapa). |
| `.kpis` | 7 colunas próprias | KPIs (L247). |

## Breakpoints responsivos

| Largura | Efeito | Linha |
|---|---|---|
| ≤ 1280px | KPIs → 4 colunas; todos os cards → span 12; filtros → span 6. | L552–L556 |
| ≤ 980px | pílula de clima oculta (`.weather`). | L439 |
| ≤ 760px | KPIs → 2 colunas; filtros → span 12; footer compacto. | L557–L561 |
| ≤ 560px | FAB de chat sem texto (só ícone). | L454 |
| `prefers-reduced-motion` | desativa animações. | L563 |

## Paletas em JavaScript

Fora do CSS, o JS tem suas próprias constantes de cor (L948–L960):

| Constante | Papel |
|---|---|
| `BRAND` | `{admiral, citron, chartreuse, olive}`. |
| `RAMP` | 6 passos azul→citron, base do mapa/ranking ([`rampColor`](Referência-de-Funções#rampcolor)). |
| `CONT_COLOR` | cor por continente (categórica). |
| `CONT_ORDER` | ordem de exibição dos continentes. |
| `METRIC_DEF[m].color` | cor por métrica (cerveja/destilados/vinho/total). |

> [!NOTE]
> Há **duas fontes de cor**: tokens CSS (layout/tema) e constantes JS (dados). Ao rebrandizar,
> ambas precisam ser ajustadas. As cores de métrica/continente vivem só no JS porque são usadas em
> SVG gerado dinamicamente.

---

### Veja também
- [Temas claro/escuro](Temas-Claro-e-Escuro)
- [Layout e cards](Layout-e-Cards)
- [Acessibilidade e contraste](Acessibilidade-e-Contraste)
