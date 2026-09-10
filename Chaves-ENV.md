[Início](Home) › Módulos › Chaves (.env)

# Chaves (.env)

> O objeto `ENV` lê o `.env` da raiz em runtime, ignora placeholders e cai para `localStorage`
> quando o `fetch` é bloqueado (sob `file://`). Nunca há chave no código-fonte do painel.

| | |
|---|---|
| **Última revisão** | 2026-09-10 |
| **Fontes** | [`Dashboards/index.html`](https://github.com/FabioLiger/dashboards-alcohol/blob/master/Dashboards/index.html) L2130–L2160; [`.env.example`](https://github.com/FabioLiger/dashboards-alcohol/blob/master/.env.example) |
| **Páginas relacionadas** | [Chaves de API (segurança)](Segurança-Chaves-de-API) · [Chat Gemini](Chat-com-os-Dados-Gemini) · [ADR-003](ADR-003-Chaves-em-ENV-com-Fallback) |

## O objeto `ENV`

`index.html` L2130. Quatro membros: `vals`, `ready`, e os métodos `get/set/parse/load`.

```js
const ENV = {
  vals: {}, ready: false,
  get(k){ if (this.vals[k]) return this.vals[k];
          try { return localStorage.getItem('nitro-env-' + k) || ''; } catch (e){ return ''; } },
  set(k, v){ this.vals[k] = v; try { localStorage.setItem('nitro-env-' + k, v); } catch (e){} },
  parse(txt){ /* KEY=valor, # comenta, aspas removidas, placeholders ignorados */ },
  async load(){ /* tenta ../.env e depois .env */ }
};
```

## `parse(txt)` — formato do .env

L2138. Para cada linha:
- ignora vazias e as que começam com `#`;
- separa em `KEY=valor` no **primeiro** `=`;
- remove prefixo `export ` da chave;
- tira aspas simples/duplas externas do valor;
- **ignora placeholders** que começam com `cole-sua-chave` (case-insensitive) — assim o
  `.env.example` copiado sem edição não injeta lixo.

Chaves esperadas (de [`.env.example`](https://github.com/FabioLiger/dashboards-alcohol/blob/master/.env.example)):

| Chave | Uso |
|---|---|
| `GEMINI_API_KEY` | Chat com IA. |
| `OPENWEATHER_API_KEY` | Previsão do tempo. |
| `GEMINI_MODELS` | Cadeia de fallback de modelos (CSV). |

> [!IMPORTANT]
> Esta documentação **nunca** lê ou copia valores reais de `.env`, chaves ou `localStorage`. Só os
> **nomes** das variáveis são documentados, a partir do `.env.example`.

## `load()` — ordem e fallback

L2149. Tenta, em ordem, `../.env` (raiz do projeto, quando o painel está em `Dashboards/`) e depois
`.env` (mesma pasta). Para no primeiro que responder com conteúdo que "pareça" um `.env`
(`/=/` presente e não começa com `<`, evitando um HTML 404). Marca `ready = true` ao fim.

```mermaid
flowchart TD
    L[ENV.load] --> F1{fetch ../.env ok?}
    F1 -->|sim, parece .env| P[parse e para]
    F1 -->|não| F2{fetch .env ok?}
    F2 -->|sim| P
    F2 -->|não / file://| FB[sem vals: cai para localStorage no get]
    P --> R[ready = true]
    FB --> R
```

Sob `file://` ambos os `fetch` falham (bloqueados pelo navegador). Nesse caso `vals` fica vazio e o
`get()` recorre a `localStorage` (`nitro-env-<KEY>`), onde a chave colada no chat foi guardada. Ver
[Como rodar](Como-Rodar) e [Chat Gemini](Chat-com-os-Dados-Gemini).

## Ciclo de vida no boot

No [`boot`](Boot) (L2628): `ENV.load().then(initWeather)` — a previsão do tempo só é tentada
**depois** que o `.env` foi lido. O chat, por sua vez, pede a chave sob demanda quando o usuário
envia a primeira pergunta sem `GEMINI_API_KEY` (ver [`chatSubmit`](Referência-de-Funções#chatsubmit)).

## Erros e resiliência

- Todo acesso a `localStorage` é envolto em `try/catch` (modo privado/bloqueado não quebra a página).
- Um `.env` malformado simplesmente não popula `vals`; as integrações degradam silenciosamente.

---

### Veja também
- [Chaves de API (segurança)](Segurança-Chaves-de-API)
- [Chat com os dados (Gemini)](Chat-com-os-Dados-Gemini)
- [ADR-003 — Chaves em .env com fallback em localStorage](ADR-003-Chaves-em-ENV-com-Fallback)
