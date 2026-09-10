[Início](Home) › Integrações › Gemini

# Integração — Google Gemini

> Detalhes de protocolo do chat: endpoint REST, corpo da requisição, cadeia de modelos e tabela de
> tratamento de status HTTP. Para a lógica de UI e contexto, ver [Chat Gemini](Chat-com-os-Dados-Gemini).

| | |
|---|---|
| **Última revisão** | 2026-09-10 |
| **Fontes** | [`Dashboards/index.html`](https://github.com/FabioLiger/dashboards-alcohol/blob/master/Dashboards/index.html) L2329–L2376 |
| **Páginas relacionadas** | [Chat com os dados (Gemini)](Chat-com-os-Dados-Gemini) · [Chaves (.env)](Chaves-ENV) · [Segurança](Segurança-Chaves-de-API) |

## Endpoint

```
POST https://generativelanguage.googleapis.com/v1beta/models/{model}:generateContent?key={GEMINI_API_KEY}
Content-Type: application/json
```

Sem SDK — `fetch` puro. `{model}` e `{key}` são `encodeURIComponent`-ados (L2346–L2347).

## Corpo da requisição

```json
{
  "systemInstruction": { "parts": [{ "text": "CHAT_SYSTEM + CONTEXTO" }] },
  "contents": [ /* até 8 últimas mensagens + pergunta atual */ ],
  "generationConfig": { "temperature": 0.2, "maxOutputTokens": 1024 }
}
```

- `systemInstruction` = [`CHAT_SYSTEM`](Chat-com-os-Dados-Gemini#system-prompt) +
  [`chatContext()`](Referência-de-Funções#chatcontext).
- `contents` = histórico (`CHAT.hist.slice(-8)`) mapeado para `{role, parts:[{text}]}` + a pergunta.
- `temperature: 0.2` favorece respostas determinísticas e fiéis aos números.

## Cadeia de modelos

De `GEMINI_MODELS` (`.env`) ou o default `GEMINI_DEFAULT_MODELS`:
`gemini-2.5-flash`, `gemini-2.5-flash-lite`, `gemini-2.0-flash`, `gemini-2.0-flash-lite`.

## Tratamento de status

| Status / condição | Ação |
|---|---|
| **200 + texto** | Retorna `{text, model}` — fim. |
| **200 + resposta vazia** | Guarda erro (com `finishReason`), tenta próximo modelo. |
| **401 / 403** | `BAD_KEY` — **aborta a cadeia** (chave inválida). |
| **429 / 404 / 5xx** | Guarda erro, tenta próximo modelo. |
| **Exceção de rede** | Guarda erro, tenta próximo modelo. |
| **Fim da lista** | Lança o último erro acumulado. |

```mermaid
sequenceDiagram
    participant App
    participant G as Gemini REST
    loop cada modelo
        App->>G: POST generateContent
        alt 200 + texto
            G-->>App: {text, model}
        else 401/403
            G-->>App: BAD_KEY (aborta)
        else 429/404/5xx/vazio
            G-->>App: erro → próximo
        end
    end
```

## Resposta

O texto é extraído de `j.candidates[0].content.parts[].text` concatenado e `trim`-ado (L2360–L2363).
Vazio conta como falha do modelo.

## Segurança e privacidade

> [!IMPORTANT]
> A `GEMINI_API_KEY` **nunca** está no código — vem do [`ENV`](Chaves-ENV). O contexto
> enviado contém **dados agregados e a tabela da seleção** (nomes de país + números do CSV do
> usuário). Enviar uma pergunta ao chat **envia esses dados ao Google**. Isso é iniciado por ação
> explícita do usuário (clicar Enviar). Ver [Chaves de API](Segurança-Chaves-de-API).

## Limitações

- Sem streaming (resposta vem inteira).
- Histórico limitado a 8 mensagens no corpo (economia de tokens).
- `maxOutputTokens: 1024` pode truncar respostas longas (o system prompt já pede concisão).

---

### Veja também
- [Chat com os dados (Gemini)](Chat-com-os-Dados-Gemini)
- [Chaves (.env)](Chaves-ENV)
- [ADR-004 — Cadeia de fallback de modelos Gemini](ADR-004-Cadeia-de-Modelos-Gemini)
