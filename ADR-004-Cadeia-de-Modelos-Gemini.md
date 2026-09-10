[Início](Home) › Decisões › ADR-004

# ADR-004 — Cadeia de fallback de modelos Gemini

> Status: **aceita e em vigor**.

| | |
|---|---|
| **Última revisão** | 2026-09-10 |
| **Fontes** | [`Dashboards/index.html`](https://github.com/FabioLiger/dashboards-alcohol/blob/master/Dashboards/index.html) L2238–L2245, L2329–L2376 |
| **Páginas relacionadas** | [Gemini (integração)](Integração-Gemini) · [Chat Gemini](Chat-com-os-Dados-Gemini) · [ADR-003](ADR-003-Chaves-em-ENV-com-Fallback) |

## Contexto

Os modelos do Gemini têm limites de cota (429), podem ficar indisponíveis (404) ou falhar (5xx). Um
único modelo fixo deixaria o chat frágil. Trocar de modelo, porém, não resolve chave inválida
(401/403).

## Decisão

Configurar uma **cadeia de modelos** (`GEMINI_MODELS` no `.env`, ou `GEMINI_DEFAULT_MODELS`) e
percorrê-la em ordem em [`geminiAsk`](Referência-de-Funções#geminiask):

- **429 / 404 / 5xx / resposta vazia** → próximo modelo;
- **401 / 403** → aborta (chave ruim — `BAD_KEY`);
- devolve `{text, model}` e a UI mostra **qual modelo respondeu**.

## Consequências

**Positivas**
- Resiliência a cota/indisponibilidade sem intervenção.
- Preferência configurável (primeiro = preferido, ex.: `gemini-2.5-flash`).
- Transparência: o usuário vê o modelo efetivo.

**Negativas / custos**
- Latência adicional quando os primeiros modelos falham (tentativas em série).
- Requer manter a lista de modelos atualizada conforme o Google evolui a API.

## Detalhe importante

> [!NOTE]
> Distinguir **401/403 (aborta)** de **429/404/5xx (tenta próximo)** é o que evita esgotar a cadeia
> à toa quando o problema é a chave. Ver a tabela de status em
> [Gemini (integração)](Integração-Gemini#tratamento-de-status).

---

### Veja também
- [Gemini (integração)](Integração-Gemini)
- [Chat com os dados (Gemini)](Chat-com-os-Dados-Gemini)
- [ADR-003 — Chaves em .env com fallback](ADR-003-Chaves-em-ENV-com-Fallback)
