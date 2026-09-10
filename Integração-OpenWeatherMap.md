[Início](Home) › Integrações › OpenWeatherMap

# Integração — OpenWeatherMap

> Protocolo da previsão do tempo: endpoint, parâmetros, mapeamento de ícones e a política de
> degradação silenciosa. Para o fluxo e a UI, ver [Previsão do tempo](Previsão-do-Tempo).

| | |
|---|---|
| **Última revisão** | 2026-09-10 |
| **Fontes** | [`Dashboards/index.html`](https://github.com/FabioLiger/dashboards-alcohol/blob/master/Dashboards/index.html) L2195–L2213, L2184–L2192 |
| **Páginas relacionadas** | [Previsão do tempo](Previsão-do-Tempo) · [Chaves (.env)](Chaves-ENV) · [Boot](Boot) |

## Endpoint

```
GET https://api.openweathermap.org/data/2.5/weather
      ?lat={lat.toFixed(3)}&lon={lon.toFixed(3)}
      &units=metric&lang=pt_br&appid={OPENWEATHER_API_KEY}
```

- Coordenadas a **3 casas decimais** (~110 m) — decisão de privacidade.
- `units=metric` (°C), `lang=pt_br` (descrição em português).
- Chave via `encodeURIComponent`. Vem do [`ENV`](Chaves-ENV).

## Campos consumidos

| Campo JSON | Uso |
|---|---|
| `main.temp` | temperatura (arredondada). |
| `main.feels_like` | sensação (no `title`). |
| `main.humidity` | umidade (no `title`). |
| `weather[0].description` | descrição textual. |
| `weather[0].id` | código → grupo de ícone (`wxGroup`). |
| `name` | nome do local. |

## Mapeamento de ícones

`wxGroup(id)` (L2184) traduz o código para um grupo de ícone SVG (`wxSvg`):

| Código | Grupo | Ícone |
|---|---|---|
| 2xx | storm | nuvem + raio |
| 3xx–5xx | rain | nuvem + chuva |
| 6xx | snow | nuvem + neve |
| 7xx | mist | linhas |
| 800 | clear | sol |
| 80x | clouds | nuvem |

## Degradação silenciosa

> [!IMPORTANT]
> Nenhuma falha de clima vira erro visível. A pílula fica **oculta** quando:
> - não há `OPENWEATHER_API_KEY`;
> - o navegador não tem geolocalização, ou o usuário a **nega**;
> - a chamada dá timeout (8 s) ou erro de rede/HTTP.
>
> Isso é intencional — o clima é enfeite, não função crítica. Ver
> [Troubleshooting](Troubleshooting).

## Requisitos e limites

- Só dispara sob **qualquer** protocolo se a chave estiver disponível (via `.env` sob HTTP, ou
  `localStorage` se colada). A geolocalização exige contexto seguro (HTTPS ou `localhost`) na
  maioria dos navegadores.
- Sem cache próprio além do `maximumAge: 15min` da geolocalização.

> [!CAUTION] A confirmar
> Sob `file://`, a API de geolocalização é bloqueada por vários navegadores mesmo com chave. O
> comportamento exato varia por navegador; registrado no [backlog](Backlog-de-Melhorias)
> para verificação e nota em [Como rodar](Como-Rodar).

---

### Veja também
- [Previsão do tempo](Previsão-do-Tempo)
- [Chaves (.env)](Chaves-ENV)
- [Segurança — Chaves de API](Segurança-Chaves-de-API)
