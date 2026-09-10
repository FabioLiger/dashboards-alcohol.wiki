[Início](Home) › Interface e marca › Layout e cards

# Layout e cards

> A estrutura visual: cabeçalho fixo, empty state/dropzone, barra de filtros, grade de KPIs e os
> sete cards em grade de 12 colunas, mais o comportamento responsivo.

| | |
|---|---|
| **Última revisão** | 2026-09-10 |
| **Fontes** | [`Dashboards/index.html`](https://github.com/FabioLiger/dashboards-alcohol/blob/master/Dashboards/index.html) L80–L405, L569–L822 |
| **Páginas relacionadas** | [Tokens CSS](Tokens-CSS) · [Temas claro/escuro](Temas-Claro-e-Escuro) · [Render dos painéis](Render-dos-Painéis) |

## Anatomia da página

```mermaid
flowchart TB
    H["header.top (sticky): logo · clima · status · tema · export · import"]
    S["#stage: empty state / dropzone (some após importar)"]
    B["#board (hidden até importar)"]
    H --> S --> B
    B --> W["#warn: banner de avisos"]
    B --> F[".filters: continente · métrica · faixa · países"]
    B --> K["#kpis: 7 tiles"]
    B --> G[".grid: 7 cards"]
    B --> FT[".foot: metadados"]
```

## Cabeçalho

`header.top` é **sticky** (`position:sticky; top:0`) com `backdrop-filter:blur`. Contém o wordmark
SVG (Nitro + "Deixa Comigo Bebidas"), a pílula de clima, o selo de status, e os botões de tema,
exportar e importar. O `<input type="file">` fica escondido (classe `sr`).

## Empty state / dropzone

`#stage` (L631) instrui o usuário a soltar o CSV. A página inteira é uma zona de drop (boot
L2517–L2525); durante o arraste, `body.dragging` realça a área. Some quando `#board` aparece.

## Barra de filtros

Grade de 12 colunas (L159). Distribuição: continente `c5`, métrica `c3`, faixa `c4`, países `c12`
(linha inteira). Ver [Controles e filtros](Controles-e-Filtros).

## KPIs

`.kpis` (L247) — grade própria de 7 colunas. O tile de **Média** recebe a classe `hero` (destaque).
Preenchido por [`renderKPIs`](Referência-de-Funções#renderkpis).

## Os sete cards

`.grid` (L265) em 12 colunas:

| Card | Classe | Span | Render |
|---|---|---|---|
| Mapa coroplético | `c8` | 8 | [`renderMap`](Referência-de-Funções#rendermap) |
| Estatística descritiva | `c4` | 4 | [`renderStatTable`](Referência-de-Funções#renderstattable) |
| Correlação de Pearson | `c5` | 5 | [`renderCorr`](Referência-de-Funções#rendercorr) |
| Dispersão & regressão | `c7` | 7 | [`renderScatter`](Referência-de-Funções#renderscatter) |
| Ranking | `c6` | 6 | [`renderRank`](Referência-de-Funções#renderrank) |
| Perfil por continente | `c6` | 6 | [`renderContinents`](Referência-de-Funções#rendercontinents) |
| Base analítica | (full) | 12 | [`renderTable`](Referência-de-Funções#rendertable) |

Cada card tem `.card-head` (título + subtítulo dinâmico + mini-segmento opcional) e um corpo SVG ou
tabela. Os gráficos são **SVG com `viewBox`** e `preserveAspectRatio`, escalando com o container.

## Animação de entrada

Elementos `.reveal` entram com transição escalonada via `IntersectionObserver`
([`armReveal`](Referência-de-Funções#armreveal)); respeita `prefers-reduced-motion`.

## Responsividade

Ver a tabela de breakpoints em [Tokens CSS](Tokens-CSS#breakpoints-responsivos).
Resumo: em ≤1280px todos os cards viram largura total e os KPIs caem para 4 colunas; em ≤760px, 2
colunas de KPI e filtros em largura total; a pílula de clima some em ≤980px.

> [!TIP]
> Conteúdo largo (mapa, tabela) rola dentro do próprio container (`overflow-x:auto` em
> `.tbl-scroll`/wrappers) — o `body` nunca rola horizontalmente. Mantenha esse padrão ao adicionar
> painéis largos.

## Elementos flutuantes

| Elemento | Selo | Página |
|---|---|---|
| FAB "Fale com seus DADOS" | `#btnChat` / `#chatPanel` | [Chat Gemini](Chat-com-os-Dados-Gemini) |
| FAB de suporte | `#btnSupport` / `#supportOverlay` | [Supabase](Integração-Supabase-Suporte) |
| Tooltip / toast | `#tip` / `#toast` | [Referência de funções](Referência-de-Funções#toast) |

---

### Veja também
- [Tokens CSS](Tokens-CSS)
- [Temas claro/escuro](Temas-Claro-e-Escuro)
- [Render dos painéis](Render-dos-Painéis)
