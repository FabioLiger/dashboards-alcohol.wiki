[Início](Home) › Guias › Como adicionar um filtro

# Como adicionar um filtro

> Passo a passo para introduzir um novo filtro sem quebrar o sincronismo entre os painéis e o chat.
> O ponto crítico: refletir o filtro em `filtered()`, `filterSummary()` **e** `chatSyncCtx()`.

| | |
|---|---|
| **Última revisão** | 2026-09-10 |
| **Fontes** | [`Dashboards/index.html`](https://github.com/FabioLiger/dashboards-alcohol/blob/master/Dashboards/index.html) L1340–L1351, L1482–L1492, L2248–L2262, L2402–L2411 |
| **Páginas relacionadas** | [Controles e filtros](Controles-e-Filtros) · [Estado e render](Estado-e-Render) · [Objeto APP](Objeto-APP) |

## Visão geral

Um filtro toca **cinco** lugares. Pular qualquer um gera incoerência (painel ou chat mostrando um
recorte diferente da tela).

```mermaid
flowchart LR
    A[1. estado em APP.f] --> B[2. widget no markup + construtor]
    B --> C[3. filtered aplica]
    C --> D[4. filterSummary reflete]
    D --> E[5. chatSyncCtx reflete]
    E --> RA[renderAll]
```

## Passo a passo

### 1. Estado em `APP.f`

Adicione o campo em `APP.f` (L1343). Ex.: um filtro booleano `soComDado`:

```js
f: { conts:new Set(), countries:new Set(), lo:null, hi:null, soComDado:false }
```

Lembre de reinicializá-lo em [`loadText`](Referência-de-Funções#loadtext) (L1421) se necessário.

### 2. Widget + construtor

Adicione o controle na `.filters` (markup L664) e cabeie o evento no
[boot](Boot) ou num `build…()` em [Controles](Controles-e-Filtros).
O handler muta `APP.f.soComDado` e chama `renderAll()`.

### 3. Aplicar em `filtered()`

Em [`filtered()`](Referência-de-Funções#filtered) (L1482), adicione a condição:

```js
if (APP.f.soComDado && (v == null || !isFinite(v))) return false;
```

> [!WARNING]
> Cuidado com a interação com países fixados: hoje `filtered()` deixa nulos passarem quando há
> países fixados (`return countries.size > 0`). Decida se o filtro novo respeita ou sobrepõe essa
> regra e **teste as duas combinações**.

### 4. Refletir em `filterSummary()`

[`filterSummary()`](Referência-de-Funções#filtersummary) (L2248) monta o texto enviado ao Gemini.
Acrescente uma linha descrevendo o filtro novo:

```js
if (APP.f.soComDado) parts.push('Somente países com dado na métrica em foco.');
```

### 5. Refletir em `chatSyncCtx()`

[`chatSyncCtx()`](Referência-de-Funções#chatsyncctx) (L2402) atualiza a linha de contexto visível
do chat. Acrescente o "bit" correspondente para o usuário ver o filtro ativo.

> [!IMPORTANT]
> **Passos 4 e 5 não são opcionais.** Se você filtrar na tela mas não no contexto, o modelo responde
> sobre um recorte que não está na tela — a pior classe de bug do chat. Ver
> [Chat Gemini](Chat-com-os-Dados-Gemini#sincronismo-com-os-filtros).

## Checklist final

- [ ] Campo em `APP.f` + reset em `loadText`.
- [ ] Widget no markup + handler chamando `renderAll()`.
- [ ] Condição em `filtered()`.
- [ ] Linha em `filterSummary()`.
- [ ] Bit em `chatSyncCtx()`.
- [ ] Testado nos dois temas e com/sem países fixados
  ([roteiro](Roteiro-de-Testes-Manuais)).

---

### Veja também
- [Controles e filtros](Controles-e-Filtros)
- [Estado e render](Estado-e-Render)
- [Como adicionar uma métrica](Guia-Como-Adicionar-Métrica)
