[Início](Home) › Arquitetura › Estado e render

# Estado e render

> Um objeto único `APP` guarda todo o estado. Toda interação muta `APP` e chama `renderAll()`,
> que refiltra via `filtered()` e repinta os painéis. Não há render incremental — e é assim de
> propósito.

| | |
|---|---|
| **Última revisão** | 2026-09-10 |
| **Fontes** | [`Dashboards/index.html`](https://github.com/FabioLiger/dashboards-alcohol/blob/master/Dashboards/index.html) L1340–L1351, L1482–L1601 |
| **Páginas relacionadas** | [Objeto APP](Objeto-APP) · [Fluxo de dados](Fluxo-de-Dados) · [Render dos painéis](Render-dos-Painéis) |

## O objeto `APP`

Definido em `index.html` L1340. Um único ponto de verdade para o estado da UI:

```js
const APP = {
  ds: null,                 // dataset importado (null = tela vazia)
  metric: 'total',          // métrica em foco
  f: { conts:new Set(), countries:new Set(), lo:null, hi:null },  // filtros
  mapScale: 'quantile',     // 'quantile' | 'linear'
  rankDir: 'desc',          // 'desc' | 'asc'
  contMode: 'abs',          // 'abs' | 'pct'
  sx: 'beer', sy: 'total',  // eixos do scatter
  sort: { col:null, dir:'desc' },  // ordenação da tabela
  tq: '',                   // busca da tabela
  view: { k:1, x:0, y:0 }   // zoom/pan do mapa
};
```

Campo a campo em [Objeto APP](Objeto-APP). Estado auxiliar fora de `APP`:
`MAP_PATHS`/`MAP_NODES` (cache do mapa, L1354–L1355), `TIP` (tooltip, L1370), `CHAT`/`WEATHER`
(integrações), `ENV.vals`.

## O ciclo `renderAll()`

```mermaid
stateDiagram-v2
    [*] --> Vazio: boot
    Vazio --> Pronto: loadText(dataset)
    Pronto --> Pronto: interação → muta APP → renderAll()
    note right of Pronto
        renderAll():
        1. rows = filtered()
        2. renderCountryTags · paintRange
        3. renderKPIs · renderMap · renderStatTable
           renderCorr · renderScatter · renderRank
           renderContinents · renderTable
        4. chatSyncCtx()
    end note
```

[`renderAll()`](Referência-de-Funções#renderall) chama [`filtered()`](Referência-de-Funções#filtered)
**uma vez** e passa o mesmo array `rows` a todos os renderizadores — garante que os oito painéis
sempre mostram o mesmo recorte. Alguns controles chamam um renderizador isolado (ex.: mudar a
escala do mapa só chama `renderMap(filtered())`), como otimização pontual — ver
[Controles e filtros](Controles-e-Filtros).

## Por que sem render incremental

> [!IMPORTANT]
> **Mantenha o modelo "muta `APP` → `renderAll()`".** É a garantia de que os oito painéis, a linha
> de contexto do chat e as tags de país nunca divergem entre si. Render incremental traria bugs de
> sincronismo por um ganho de performance que, na escala de ~200 países, não se paga.

Consequência prática: ao **adicionar um filtro novo**, basta muta-lo em `APP.f` e chamar
`renderAll()`. Mas há dois pontos que **também** precisam refletir o filtro, senão o chat mente
sobre o que está na tela:

- [`filterSummary()`](Referência-de-Funções#filtersummary) (L2248) — resumo textual enviado ao Gemini;
- [`chatSyncCtx()`](Referência-de-Funções#chatsyncctx) (L2402) — a linha de contexto no topo do chat.

Passo a passo em [Como adicionar um filtro](Guia-Como-Adicionar-Filtro).

## Idempotência e reaproveitamento de DOM

Os renderizadores são **idempotentes**: podem rodar quantas vezes for preciso sobre o mesmo estado.
A maioria refaz o `innerHTML` do seu container. Duas exceções cuidam de custo/animação:

- [`renderKPIs()`](Referência-de-Funções#renderkpis) só recria os nós quando a **quantidade** de tiles
  muda; caso contrário atualiza texto e dispara o [`countUp()`](Referência-de-Funções#countup) (L1624–L1636).
- [`buildMapOnce()`](Referência-de-Funções#buildmaponce) constrói os paths do mapa **uma vez** e depois
  só repinta o `fill` de cada nó (L1640–L1654) — reconstruir a geometria a cada render seria caro.

## Persistência

Só três coisas sobrevivem ao recarregar a página, todas em `localStorage` (nunca no servidor):

| Chave | Origem | Página |
|---|---|---|
| `nitro-theme` | botão de tema (L2500–L2506) | [Temas](Temas-Claro-e-Escuro) |
| `nitro-env-GEMINI_API_KEY` | chave colada no chat sob `file://` | [Chaves (.env)](Chaves-ENV) |
| `nitro-env-OPENWEATHER_API_KEY` | idem | [Chaves (.env)](Chaves-ENV) |

O **dataset não persiste**: recarregar volta à tela vazia (ou ao auto-load, sob HTTP).

---

### Veja também
- [Objeto APP](Objeto-APP)
- [Render dos painéis](Render-dos-Painéis)
- [Como adicionar um filtro](Guia-Como-Adicionar-Filtro)
