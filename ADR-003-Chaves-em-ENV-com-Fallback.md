[Início](Home) › Decisões › ADR-003

# ADR-003 — Chaves em `.env` com fallback em `localStorage`

> Status: **aceita e em vigor**.

| | |
|---|---|
| **Última revisão** | 2026-09-10 |
| **Fontes** | [`Dashboards/index.html`](https://github.com/FabioLiger/dashboards-alcohol/blob/master/Dashboards/index.html) L2130–L2160; [`.env.example`](https://github.com/FabioLiger/dashboards-alcohol/blob/master/.env.example) |
| **Páginas relacionadas** | [Chaves (.env)](Chaves-ENV) · [Chaves de API](Segurança-Chaves-de-API) · [Como rodar](Como-Rodar) |

## Contexto

O chat (Gemini) e o clima (OpenWeatherMap) exigem chaves **secretas**. Elas não podem ir para o
código (invariante 3) nem para o histórico git. Ao mesmo tempo, o painel precisa funcionar aberto
como arquivo (`file://`), onde `fetch('.env')` é bloqueado.

## Decisão

- Guardar as chaves num **`.env` na raiz**, git-ignorado, lido em runtime por
  [`ENV.load()`](Chaves-ENV#load--ordem-e-fallback) (tenta `../.env` e `.env`).
- Sob `file://`, quando o `fetch` falha, cair para **`localStorage`** (`nitro-env-<KEY>`): o chat
  pede a chave via `prompt()` uma vez e a guarda nesse navegador.
- Ignorar placeholders `cole-sua-chave…` para o `.env.example` copiado sem edição não injetar lixo.

## Consequências

**Positivas**
- Nenhum segredo no código/histórico.
- Funciona tanto sob HTTP (`.env`) quanto sob `file://` (localStorage).
- `.env.example` documenta as variáveis sem expor valores.

**Negativas / custos**
- Sob `file://`, a chave fica em texto no `localStorage` do navegador (aceitável para uso local).
- Duas fontes de verdade (arquivo × localStorage) exigem o fallback explícito no `get()`.

## Alternativa rejeitada

`config.js` versionado — rejeitado por reintroduzir segredo no repositório.

---

### Veja também
- [Chaves (.env)](Chaves-ENV)
- [Chaves de API](Segurança-Chaves-de-API)
- [ADR-004 — Cadeia de fallback de modelos Gemini](ADR-004-Cadeia-de-Modelos-Gemini)
