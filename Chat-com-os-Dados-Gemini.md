[Início](Home) › Módulos › Chat com os dados (Gemini)

# Chat com os dados (Gemini)

> "Fale com seus DADOS": um chat que monta o contexto a partir do **recorte atual da tela**
> (`filtered()`), consulta o Google Gemini por REST percorrendo uma cadeia de modelos, e responde
> sempre sobre a seleção — nunca sobre a base inteira nem sobre conhecimento externo.

| | |
|---|---|
| **Última revisão** | 2026-09-10 |
| **Fontes** | [`Dashboards/index.html`](https://github.com/FabioLiger/dashboards-alcohol/blob/master/Dashboards/index.html) L2235–L2493 |
| **Páginas relacionadas** | [Gemini (integração)](Integração-Gemini) · [Chaves (.env)](Chaves-ENV) · [Estatística](Estatística) |

## Sumário

- [Contexto a partir do recorte](#contexto-a-partir-do-recorte)
- [System prompt](#system-prompt)
- [geminiAsk e a cadeia de modelos](#geminiask-e-a-cadeia-de-modelos)
- [UI do chat](#ui-do-chat)
- [Sincronismo com os filtros](#sincronismo-com-os-filtros)

## Contexto a partir do recorte

[`chatContext()`](Referência-de-Funções#chatcontext) (L2265) monta o prompt de contexto a partir de
[`filtered()`](Referência-de-Funções#filtered) — **nunca** de `APP.ds.rows`. Inclui, em texto:

1. arquivo e contagem base/seleção;
2. **filtros ativos** ([`filterSummary`](Referência-de-Funções#filtersummary));
3. estatísticas por métrica (n, média, mediana, σ, mín, máx, Q1, Q3, soma) via
   [`describe`](Referência-de-Funções#describe);
4. médias por continente;
5. correlações de Pearson entre pares de métricas;
6. a **tabela da seleção**.

> [!IMPORTANT]
> **Corte da tabela grande:** acima de `LIM = 180` países, envia só os **90 maiores e 90 menores**
> pela métrica em foco (L2302–L2314), mas as **estatísticas cobrem todos**. Assim o prompt não
> estoura e os agregados continuam corretos. Toda pergunta deve continuar valendo para o recorte.

## System prompt

`CHAT_SYSTEM` (L2318) fixa as regras do analista:
- responder **sempre em pt-BR**, números no padrão brasileiro;
- usar **exclusivamente** os dados do contexto — proibido inventar ou usar conhecimento externo;
- deixar explícito quando um filtro está ativo;
- se a pergunta exige dado fora do contexto, dizer e sugerir qual filtro ajustar;
- máx. ~180 palavras, sem Markdown com `**`/`#`.

Enviado como `systemInstruction` concatenado ao contexto (L2338).

## geminiAsk e a cadeia de modelos

[`geminiAsk(question)`](Referência-de-Funções#geminiask) (L2329):

- `geminiModels()` (L2241) lê `GEMINI_MODELS` do [`ENV`](Chaves-ENV) ou usa
  `GEMINI_DEFAULT_MODELS` (`gemini-2.5-flash`, `-flash-lite`, `gemini-2.0-flash`, `-flash-lite`).
- Envia as últimas 8 mensagens do histórico + a pergunta, `temperature: 0.2`, `maxOutputTokens: 1024`.
- Percorre os modelos em ordem (REST `v1beta/…:generateContent`, sem SDK):

```mermaid
flowchart TD
    START[para cada modelo da cadeia] --> REQ[POST generateContent]
    REQ --> ST{status}
    ST -->|401/403| ABORT[BAD_KEY: aborta tudo]
    ST -->|429/404/5xx| NEXT[guarda erro, próximo modelo]
    ST -->|ok| TX{resposta vazia?}
    TX -->|sim| NEXT
    TX -->|não| RET[retorna text + model]
    NEXT --> START
    START -->|acabou a lista| THROW[lança último erro]
```

> [!NOTE]
> **401/403 abortam a cadeia** — chave inválida não melhora trocando de modelo. Já **429/404/5xx e
> resposta vazia** avançam para o próximo. O modelo que respondeu é exibido na UI (`#chatModel`).
> Detalhes da API em [Gemini (integração)](Integração-Gemini).

## UI do chat

| Função | Papel |
|---|---|
| [`chatToggle(open)`](Referência-de-Funções#chattoggle) | abre/fecha o painel; primeira abertura chama `chatReset`. |
| [`chatSubmit()`](Referência-de-Funções#chatsubmit) | valida dataset/chave, empilha a pergunta, chama `geminiAsk`, trata erros. |
| [`chatPush(kind, text, tag)`](Referência-de-Funções#chatpush) | insere balão (`me`/`ai`/`sys`/`err`), escapando com `esc`. |
| `chatTyping`/`chatTypingOff` | indicador "digitando". |
| [`chatSuggestions()`](Referência-de-Funções#chatsuggestions) | 4 perguntas prontas, sensíveis à métrica. |
| `chatReset` | limpa histórico e re-semeia sugestões. |

Erros tratados em `chatSubmit` (L2460): `BAD_KEY:` limpa a chave e avisa; `NO_KEY` orienta
configurar; qualquer outro reporta "todos os modelos falharam" com o último erro.

> [!WARNING]
> Sob `file://`, sem `.env`, `chatSubmit` **pede a chave via `prompt()`** e a guarda em
> `localStorage` (`nitro-env-GEMINI_API_KEY`). Isso é conveniência de desenvolvimento — em produção,
> sirva por HTTP com `.env`. Ver [Chaves de API](Segurança-Chaves-de-API).

## Sincronismo com os filtros

[`chatSyncCtx()`](Referência-de-Funções#chatsyncctx) (L2402) atualiza a linha `#chatCtx` no topo do
painel a cada `renderAll()`, espelhando os filtros. **Ao adicionar um filtro novo**, reflita-o em
`filterSummary()` **e** em `chatSyncCtx()`, senão o modelo responde sobre um recorte que não está
na tela. Ver [Como adicionar um filtro](Guia-Como-Adicionar-Filtro).

---

### Veja também
- [Gemini (integração)](Integração-Gemini)
- [Chaves (.env)](Chaves-ENV)
- [Tratamento de entrada / XSS](Segurança-Tratamento-de-Entrada-XSS)
