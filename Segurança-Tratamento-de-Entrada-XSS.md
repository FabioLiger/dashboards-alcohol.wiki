[Início](Home) › Segurança › Tratamento de entrada / XSS

# Tratamento de entrada / XSS

> O painel monta muito HTML via `innerHTML` a partir de dados do usuário (nomes de país, avisos).
> A função `esc()` escapa esses dados; esta página mapeia a superfície e onde a proteção é aplicada.

| | |
|---|---|
| **Última revisão** | 2026-09-10 |
| **Fontes** | [`Dashboards/index.html`](https://github.com/FabioLiger/dashboards-alcohol/blob/master/Dashboards/index.html) L2379, L1204, L1232, L2085, L2385 |
| **Páginas relacionadas** | [Parsing de CSV](Parsing-de-CSV) · [Chat Gemini](Chat-com-os-Dados-Gemini) · [Chaves de API](Segurança-Chaves-de-API) |

## `esc()` — a função de escape

`index.html` L2379:

```js
function esc(s){ return String(s).replace(/&/g, '&amp;').replace(/</g, '&lt;').replace(/>/g, '&gt;'); }
```

Escapa `&`, `<`, `>` — suficiente para inserção em **conteúdo de elemento** (não em atributos sem
aspas nem em contexto de script/URL).

## Superfície de risco

O dado mais perigoso é o **nome do país vindo do CSV** (arbitrário, controlado por quem monta a
planilha). Ele aparece em tabelas, tags, tooltips, avisos e no picker — muitos via `innerHTML`.

```mermaid
flowchart LR
    CSV[CSV do usuário] --> NAME[name do país]
    NAME -->|esc| T[renderTable]
    NAME -->|esc| TAG[renderCountryTags]
    NAME -->|esc| PICK[openPicker]
    NAME -->|esc| WARN[avisos de buildDataset]
    GEM[resposta do Gemini] -->|esc| CHAT[chatPush]
```

## Onde `esc()` é aplicado

| Local | Linha | Dado protegido |
|---|---|---|
| Avisos de coluna/país sem match | L1204, L1212, L1232 | `head[i]`, nomes `unmapped` |
| Tabela (nome do país) | L2083–L2084 | `r.name`, `r.continent`? (continente não escapado — ver abaixo) |
| Tags de país fixado | L1555 | `r.name` |
| Picker de busca | L1573–L1575 | `r.name`, `r.continent` |
| Toast de import | L1440 | `fileName` |
| Balões do chat | L2385 | pergunta e resposta |

## Correção histórica (XSS armazenado)

> [!NOTE]
> O commit `0a129aa` — *"escapa dados do CSV antes de inserir via innerHTML (XSS armazenado)"* —
> endereçou exatamente essa superfície: um nome de país malicioso (`<img onerror=…>`) num CSV
> compartilhado executaria script ao ser renderizado. O escape via `esc()` neutraliza isso.

## Pontos de atenção ao editar

> [!WARNING]
> Ao inserir **qualquer** dado do usuário via `innerHTML`, passe por `esc()`. Em particular:
> - o **continente** na tabela (L2084) é inserido sem `esc()` porque vem de uma lista canônica
>   fechada (`CONT_ORDER`/`normalizeContinent`), mas se um dia aceitar continente livre do CSV,
>   passará a exigir escape;
> - `title=` e outros **atributos** exigem escape de aspas além de `<`/`>` — `esc()` sozinho não
>   cobre atributos sem aspas.

## Boas práticas mantidas

- Nunca usar `eval`/`Function` sobre dado de entrada.
- Respostas do Gemini são texto puro escapado (sem render de Markdown/HTML) — o system prompt
  ainda pede para não usar Markdown.
- Nenhuma entrada do usuário compõe URL de navegação nem seletor de DOM sem `key()`/escape.

> [!CAUTION] A confirmar
> Uma auditoria linha-a-linha de **todos** os pontos de `innerHTML` (para garantir que nenhum
> caminho novo insira dado do usuário sem `esc`) está no [backlog](Backlog-de-Melhorias).

---

### Veja também
- [Parsing de CSV](Parsing-de-CSV)
- [Chat com os dados (Gemini)](Chat-com-os-Dados-Gemini)
- [Chaves de API](Segurança-Chaves-de-API)
