[Início](Home) › Operação › Como rodar

# Como rodar

> O painel abre direto no navegador (`file://`), mas há um caminho HTTP que habilita o auto-load do
> CSV e a leitura do `.env`. Esta página explica os dois modos e quando usar cada um.

| | |
|---|---|
| **Última revisão** | 2026-09-10 |
| **Fontes** | [`Dashboards/index.html`](https://github.com/FabioLiger/dashboards-alcohol/blob/master/Dashboards/index.html) L2149–L2159, L2632–L2635; [`README.md`](https://github.com/FabioLiger/dashboards-alcohol/blob/master/README.md) |
| **Páginas relacionadas** | [Chaves (.env)](Chaves-ENV) · [Fluxo de dados](Fluxo-de-Dados) · [Troubleshooting](Troubleshooting) |

## Modo 1 — abrir o arquivo (rápido)

```bash
start "" "Dashboards/index.html"
```

O painel abre **vazio** de propósito. Arraste [`Dados/drinks.csv`](https://github.com/FabioLiger/dashboards-alcohol/blob/master/Dados/drinks.csv) para a
janela ou clique em **Importar planilha**. Tudo renderiza na hora.

Sob `file://`:
- o **auto-load** de `../Dados/drinks.csv` **falha em silêncio** (o `fetch` é bloqueado);
- o **`.env` não é lido** — o chat pede a chave uma vez e guarda em `localStorage`;
- a **previsão do tempo** pode não aparecer.

## Modo 2 — servir por HTTP (completo)

A partir da **raiz do projeto** (`Dashboards_alcohol/`):

```bash
python -m http.server 8080
```

Depois abra `http://localhost:8080/Dashboards/index.html`. Assim:
- o painel **auto-carrega** `Dados/drinks.csv` (se você ainda não importou nada);
- o **`.env`** da raiz é lido por [`ENV.load()`](Chaves-ENV#load--ordem-e-fallback)
  (`../.env` a partir de `Dashboards/`);
- chat e clima funcionam sem colar chave manualmente.

> [!NOTE]
> Nem Python nem Node estão garantidos nesta máquina — o ambiente certo é **Windows com PowerShell
> 5.1**. Qualquer servidor estático da raiz serve; o importante é a hierarquia `raiz/Dashboards/` e
> `raiz/.env`.

## Configurar as chaves

```bash
cp .env.example .env   # depois edite com suas chaves
```

Preencha `GEMINI_API_KEY`, `OPENWEATHER_API_KEY` e (opcional) `GEMINI_MODELS`. Ver
[Chaves de API](Segurança-Chaves-de-API). O `.env` é **git-ignorado**.

## Diagrama de decisão

```mermaid
flowchart TD
    Q{Precisa de auto-load + .env + clima sem colar chave?}
    Q -->|não, só analisar CSV| F["file:// — start index.html"]
    Q -->|sim| H["HTTP — python -m http.server 8080 na raiz"]
    F --> IMP[arraste o CSV]
    H --> AUTO[auto-load + .env]
```

## Testes obrigatórios

> [!WARNING]
> Teste sempre nos **dois temas** (botão no cabeçalho) antes de considerar uma alteração pronta —
> regressões de contraste no tema claro já ocorreram. Ver
> [Roteiro de testes manuais](Roteiro-de-Testes-Manuais).

---

### Veja também
- [Chaves (.env)](Chaves-ENV)
- [Troubleshooting](Troubleshooting)
- [Fluxo de dados](Fluxo-de-Dados)
