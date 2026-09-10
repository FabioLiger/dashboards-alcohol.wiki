[Início](Home) › Módulos › Boot

# Boot

> A IIFE de inicialização (`function boot()`) que roda ao carregar a página: aplica o tema salvo,
> cabeia todos os eventos (import, drag & drop, filtros, chat, suporte), carrega o `.env` e tenta
> o auto-load do CSV sob HTTP.

| | |
|---|---|
| **Última revisão** | 2026-09-10 |
| **Fontes** | [`Dashboards/index.html`](https://github.com/FabioLiger/dashboards-alcohol/blob/master/Dashboards/index.html) L2498–L2636 |
| **Páginas relacionadas** | [Controles e filtros](Controles-e-Filtros) · [Chaves (.env)](Chaves-ENV) · [Supabase (suporte)](Integração-Supabase-Suporte) |

## O que o boot cabeia

`(function boot(){ ... })()` (L2498) executa imediatamente. Em ordem:

| # | Bloco | Linha | O que faz |
|---|---|---|---|
| 1 | **Tema** | L2500–L2507 | Lê `nitro-theme` do `localStorage`; botão `#btnTheme` alterna e re-renderiza se há dataset. |
| 2 | **Import** | L2510–L2514 | `#btnImport`/`#btnImport2` → `#file.click()`; `#file.onchange` → `readFile`; `#btnExport` → `exportCSV`. |
| 3 | **Drag & drop** | L2517–L2525 | Contador `dragN` para o overlay; `drop` → `readFile`. |
| 4 | **Faixa** | L2528–L2537 | `#rMin`/`#rMax` com normalização `lo>hi` e debounce de 90 ms. |
| 5 | **Busca de país** | L2540–L2545 | `#qCountry` abre o picker; clique fora fecha. |
| 6 | **Limpar filtros** | L2546–L2550 | `#clearAll` zera continentes/países e reseta a faixa. |
| 7 | **Mini-segmentos** | L2553–L2562 | `seg()` cabeia `mapScale`/`rankDir`/`contMode`; `#qTable` filtra a tabela. |
| 8 | **Resize** | L2566 | Re-renderiza o scatter ao redimensionar. |
| 9 | **Suporte** | L2568–L2610 | Modal + POST para o Supabase (ver abaixo). |
| 10 | **Chat** | L2612–L2625 | FAB, fechar, limpar, submit, auto-resize do textarea, Enter/Escape. |
| 11 | **.env → clima** | L2628 | `ENV.load().then(initWeather)`. |
| 12 | **Auto-load** | L2632–L2635 | `fetch('../Dados/drinks.csv')` — só sob HTTP. |

```mermaid
flowchart TD
    BOOT[boot IIFE] --> THEME[tema salvo]
    BOOT --> WIRE[cabeia eventos: import, DnD, filtros, chat, suporte]
    BOOT --> ENVL[ENV.load]
    ENVL --> WX[initWeather]
    BOOT --> AUTO[fetch ../Dados/drinks.csv]
    AUTO -->|HTTP ok| LOAD[loadText auto]
    AUTO -->|file:// ou 404| SILENT[falha em silêncio]
```

## Formulário de suporte (Supabase)

L2568–L2610. Cabeia o FAB `#btnSupport`, o modal `#supportOverlay` e o `submit`:

- `SUPABASE_URL` e `SUPABASE_KEY` (chave **publicável**) estão no código (L2569–L2570). É seguro
  por design: a RLS da tabela `public.suporte` só permite **INSERT**. Ver
  [Supabase (suporte)](Integração-Supabase-Suporte).
- `submit` monta `{nome, email, mensagem}` e faz `POST /rest/v1/suporte` com `Prefer: return=minimal`.
- Sucesso → toast e fecha; erro → `console.error` + toast neutro. O botão é reabilitado no `finally`.

> [!NOTE]
> Este formulário **envia dados a um serviço externo por ação do usuário** (clicar Enviar). É a
> única escrita externa iniciada pela UI além do chat. O núcleo analítico permanece offline.

## Auto-load

O `fetch('../Dados/drinks.csv')` (L2632) é conveniência para quem serve o projeto por HTTP a partir
da raiz. Só carrega se **ainda não há dataset** (`if (!APP.ds)`) e falha em silêncio sob `file://`.
Ver [Como rodar](Como-Rodar) e [Fluxo de dados](Fluxo-de-Dados).

## Ordem de eventos e dependências

- O tema é aplicado **antes** de qualquer render, para não haver flash.
- `ENV.load()` é assíncrono e **precede** `initWeather` (encadeado por `.then`).
- O auto-load dispara em paralelo; se o usuário soltar um arquivo antes, `APP.ds` já existe e o
  auto-load não sobrescreve.

---

### Veja também
- [Controles e filtros](Controles-e-Filtros)
- [Supabase (suporte)](Integração-Supabase-Suporte)
- [Estrutura do index.html](Estrutura-do-index-html)
