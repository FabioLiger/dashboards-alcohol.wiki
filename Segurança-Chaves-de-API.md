[Início](Home) › Segurança › Chaves de API

# Chaves de API

> Onde cada chave vive, quais são segredos e quais são publicáveis, e o que nunca fazer. O núcleo é
> offline; só chat e suporte enviam dados, e por ação do usuário.

| | |
|---|---|
| **Última revisão** | 2026-09-10 |
| **Fontes** | [`.env.example`](https://github.com/FabioLiger/dashboards-alcohol/blob/master/.env.example); [`Dashboards/index.html`](https://github.com/FabioLiger/dashboards-alcohol/blob/master/Dashboards/index.html) L2130–L2160, L2569–L2570; [`.gitignore`](https://github.com/FabioLiger/dashboards-alcohol/blob/master/.gitignore) |
| **Páginas relacionadas** | [Chaves (.env)](Chaves-ENV) · [Supabase (suporte)](Integração-Supabase-Suporte) · [Invariantes](Invariantes) |

## Inventário de credenciais

| Credencial | Tipo | Onde vive | Exposição |
|---|---|---|---|
| `GEMINI_API_KEY` | **segredo** | `.env` (git-ignorado) / `localStorage` | nunca no código |
| `OPENWEATHER_API_KEY` | **segredo** | `.env` (git-ignorado) / `localStorage` | nunca no código |
| `SUPABASE_KEY` | **publicável** | no código (L2570) | segura por design (RLS só INSERT) |

> [!IMPORTANT]
> **Invariante:** nenhuma chave **secreta** no código. `GEMINI_API_KEY` e `OPENWEATHER_API_KEY`
> vivem no `.env` da raiz, lido em runtime por [`ENV.load()`](Chaves-ENV). Não crie
> `config.js`. A **publishable key** do Supabase é a exceção explícita — projetada para o cliente e
> protegida por RLS. Ver [Supabase](Integração-Supabase-Suporte) e
> [Invariantes](Invariantes).

## `.gitignore` protege o `.env`

O `.env` (e variantes `.env - Copia*`) está no [`.gitignore`](https://github.com/FabioLiger/dashboards-alcohol/blob/master/.gitignore). O `.env.example`
**é** versionado, mas contém só **placeholders** (`cole-sua-chave-…`) que o parser
[ignora de propósito](Chaves-ENV#parsetxt--formato-do-env).

## Onde as chaves são usadas

```mermaid
flowchart LR
    ENV[.env / localStorage] --> G[GEMINI_API_KEY] --> CHAT[geminiAsk → Google]
    ENV --> W[OPENWEATHER_API_KEY] --> WX[fetchWeather → OpenWeatherMap]
    CODE[código] --> S[SUPABASE_KEY publicável] --> SUP[suporte → Supabase INSERT]
```

## Fluxo de dados para fora

| Ação do usuário | Dados enviados | Destino |
|---|---|---|
| Enviar pergunta no chat | agregados + tabela da seleção (nomes + números do CSV) | Google Gemini |
| Enviar formulário de suporte | nome, e-mail, mensagem | Supabase |
| (Automático, se há chave+geo) | coordenada a 3 casas | OpenWeatherMap |

Fora isso, **o núcleo analítico é offline**: o CSV é lido e processado no navegador; nada sai sem
ação explícita. A frase do empty state é literal: *"Nenhum dado sai da sua máquina"* — vale para a
análise em si.

## O que nunca fazer

- ❌ Colar uma chave secreta direto no `index.html` ou num `config.js`.
- ❌ Commitar o `.env`.
- ❌ Colocar dados pessoais em query string (o clima usa `lat/lon` arredondados, aceitável; nada mais).
- ❌ Trocar a `SUPABASE_KEY` por uma **service_role** (essa sim é segredo e daria acesso total).

## Fallback sob `file://`

Sem HTTP, o `.env` não é lido; o chat pede a chave via `prompt()` e a guarda em
`localStorage['nitro-env-GEMINI_API_KEY']` — conveniência de desenvolvimento, escopo do navegador.
Ver [Chaves (.env)](Chaves-ENV#load--ordem-e-fallback).

> [!NOTE]
> Esta documentação nunca lê nem transcreve valores reais de chaves, tokens ou `localStorage` — só
> os **nomes** das variáveis, a partir do `.env.example`.

---

### Veja também
- [Chaves (.env)](Chaves-ENV)
- [Supabase (suporte)](Integração-Supabase-Suporte)
- [Tratamento de entrada / XSS](Segurança-Tratamento-de-Entrada-XSS)
