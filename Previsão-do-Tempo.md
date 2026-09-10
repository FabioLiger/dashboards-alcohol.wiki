[Início](Home) › Módulos › Previsão do tempo

# Previsão do tempo

> A pílula de clima no cabeçalho, via geolocalização do navegador + OpenWeatherMap. Só aparece se
> houver chave e a geolocalização for concedida; qualquer falha resulta em pílula oculta, nunca em
> erro visível.

| | |
|---|---|
| **Última revisão** | 2026-09-10 |
| **Fontes** | [`Dashboards/index.html`](https://github.com/FabioLiger/dashboards-alcohol/blob/master/Dashboards/index.html) L2162–L2233 |
| **Páginas relacionadas** | [OpenWeatherMap (integração)](Integração-OpenWeatherMap) · [Chaves (.env)](Chaves-ENV) · [Boot](Boot) |

## Fluxo

```mermaid
sequenceDiagram
    participant Boot
    participant initWeather
    participant Geo as navigator.geolocation
    participant OWM as OpenWeatherMap
    Boot->>initWeather: ENV.load().then(initWeather)
    initWeather->>initWeather: tem OPENWEATHER_API_KEY?
    alt sem chave ou sem geolocation
        initWeather-->>Boot: retorna (pílula fica oculta)
    else
        initWeather->>Geo: getCurrentPosition
        Geo-->>fetchWeather: lat, lon
        fetchWeather->>OWM: GET /data/2.5/weather (units=metric, lang=pt_br)
        OWM-->>fetchWeather: JSON
        fetchWeather->>renderWeather: WEATHER.data
        renderWeather-->>Boot: pílula visível (.on)
    end
```

## `initWeather()` — L2226

Guarda de entrada dupla: sai cedo se **não** houver `OPENWEATHER_API_KEY` **ou** se o navegador não
tiver `navigator.geolocation`. Caso contrário, chama `getCurrentPosition` com:
- **sucesso** → `fetchWeather(lat, lon)` (erros engolidos com `.catch(() => {})`);
- **erro/negado** → callback vazio (o painel simplesmente não mostra o clima);
- opções: `timeout: 8000`, `maximumAge: 15min`.

## `fetchWeather(lat, lon)` — L2195

- Monta a URL com `lat`/`lon` a **3 casas decimais** (privacidade: não envia coordenada exata) e
  `units=metric&lang=pt_br`.
- `fetch` → em erro HTTP, lança `Error('OpenWeatherMap respondeu ' + status)` (capturado acima).
- Extrai `temp`, `feels`, `hum`, `desc`, `place` e o `group` do ícone via `wxGroup(w.id)`.
- Chama `renderWeather()`.

> [!NOTE]
> A coordenada é arredondada a 3 casas (~110 m) antes de sair — decisão de privacidade. Nenhum dado
> do usuário é enviado a serviços não pedidos por ele. Ver [Segurança](Segurança-Chaves-de-API).

## Ícones do tempo

- `WX_ICON` (L2165) — fragmentos de path SVG (sol, nuvem, chuva, neve, raio).
- `wxSvg(group)` (L2172) — compõe o SVG por grupo (`clear/clouds/rain/snow/storm/mist`).
- `wxGroup(id)` (L2184) — mapeia o código numérico do OpenWeatherMap para o grupo:

| Código OWM | Grupo |
|---|---|
| 2xx | storm |
| 3xx–5xx | rain |
| 6xx | snow |
| 7xx | mist |
| 800 | clear |
| demais (80x) | clouds |

## `renderWeather()` — L2214

Preenche `#wxIcon`, `#wxTemp` (`°C` ou `—`), `#wxPlace`, `#wxDesc` (primeira letra maiúscula) e o
`title` da pílula (sensação + umidade). Adiciona a classe `.on` para exibir. Se `WEATHER.data` for
nulo, não faz nada.

## Estado

`WEATHER = { data: null }` (L2193). Sem persistência: cada carregamento refaz a geolocalização e a
chamada. A chave vem de [`ENV`](Chaves-ENV).

> [!TIP]
> Para testar sem chave real, use a superfície: injete `WEATHER.data` no console e chame
> `renderWeather()`. Não é caminho de produção, mas ajuda a validar layout/contraste da pílula em
> ambos os temas.

---

### Veja também
- [OpenWeatherMap (integração)](Integração-OpenWeatherMap)
- [Chaves (.env)](Chaves-ENV)
- [Boot](Boot)
