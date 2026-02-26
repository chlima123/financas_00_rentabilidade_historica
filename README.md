# 00_Rentatibilidade_Historica

Notebook para calcular rentabilidade historica mensal de uma lista de ativos e gerar um PDF consolidado com:

- Tabela de variacao mensal (%) por ano (ultimos 10 anos)
- Retorno anual acumulado por ativo

## Arquivos da pasta

- `rentabilidade_historica.ipynb`: notebook principal.
- `ativos.txt`: lista de tickers (1 por linha) usados no processamento.
- `cache_prices/`: cache local por ticker/intervalo (`.pkl`) para acelerar novas execucoes.
- `old files/`: versoes antigas e arquivos de referencia.

## Dependencias

Instale no ambiente Python:

```bash
pip install yfinance pandas matplotlib
```

## Como executar

No diretorio do projeto:

```bash
cd 00_Rentatibilidade_Historica
jupyter notebook rentabilidade_historica.ipynb
```

Ou via automacao com papermill (a partir da raiz do repo):

```bash
python3 00_Automacoes/executar_boletins.py
```

## Saida gerada

O notebook salva um PDF unico em:

`00_Relatorios/rentabilidade_historica_YYYY-MM-DD.pdf`

Cada ativo gera 2 paginas:

1. tabela de variacao mensal;
2. grafico de retorno anual acumulado.

## Fluxo resumido

1. Le `ativos.txt`.
2. Baixa dados mensais (`interval="1mo"`, `period="10y"`) via `yfinance`.
3. Reaproveita/atualiza cache em `cache_prices/`.
4. Calcula variacoes mensais e acumulados.
5. Monta figuras e exporta PDF consolidado.

## Observacoes

- Pode ocorrer `YFRateLimitError` (limite temporario do Yahoo Finance). Nesses casos, rode novamente apos alguns minutos.
- O notebook usa um `BASE_DIR` fixo para salvar em `00_Relatorios`. Se mover o projeto de lugar, ajuste esse caminho no notebook.
