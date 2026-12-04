# Radar Fiscal do Varejo

Painel em Power BI que mostra quanto de imposto existe em cada produto vendido por um supermercado em Cuiabá-MT. O cálculo usa o NCM de cada produto e as alíquotas aproximadas do IBPT, como pede a Lei 12.741/2012 (a lei da transparência fiscal no cupom).

> Os dados de venda são simulados, para estudo. As alíquotas de imposto vêm do IBPT.

![Visão geral](imagens/visao-geral.png)

## O que o painel responde

- Quanto a loja faturou, qual o ticket médio e quantos itens vendeu no período.
- Quanto desse faturamento é imposto, separado em federal e estadual.
- Quais categorias têm a maior carga tributária. Acima de 30%, o card fica vermelho.
- Como faturamento e imposto evoluem mês a mês.

![Detalhe por categoria](imagens/detalhe-categoria.png)

## Como funciona

```
FVendas ──(product_id)──> dProduto ──(ChaveNCM)──> dIBPT_API
   │
   └──(data_venda)──> dCalendario
```

1. **Vendas (FVendas):** uma linha por item vendido, com valor, quantidade e cupom.
2. **Produtos (dProduto):** o cadastro de produtos, com o NCM de cada um.
3. **IBPT (dIBPT_API):** as alíquotas nacional e estadual por NCM, carregadas pela API do IBPT.
4. **Calendário:** a tabela de datas, usada nos filtros e no gráfico mensal.

## Destaques técnicos

- **Imposto item a item em DAX:** o cálculo usa `SUMX` com `RELATED`, sem colunas calculadas na tabela de fatos. As medidas estão em [`medidas.dax`](medidas.dax).
- **Cards em HTML sem JavaScript:** os cards e o cabeçalho são medidas DAX que montam HTML e CSS, exibidas pelo visual *HTML Content*.
- **Navegação de app:** uma barra lateral com o navegador de páginas e filtros de Ano e Data sincronizados entre as páginas.
- **Alertas visuais:** a cor do card de carga tributária muda conforme uma regra de negócio.

## Tecnologias

Power BI Desktop, DAX, Power Query, Python (tabela calendário), API IBPT e o visual HTML Content.

## Como abrir no seu computador

1. Baixe o repositório (**Code > Download ZIP**) ou rode `git clone`.
2. Abra o arquivo `impostos por produto.pbip` no Power BI Desktop.
3. Em **Transformar dados > Gerenciar parâmetros**, preencha:
   - `TokenIBPT`: o seu token da API do IBPT. Ele é gratuito e você gera no site *De Olho no Imposto* do IBPT. O repositório traz só o texto `SEU_TOKEN_AQUI`.
   - `CnpjLoja`: o CNPJ cadastrado junto com o token.
4. Ajuste os caminhos dos arquivos nas consultas `FVendas`, `dProduto`, `dIBPT` e `dDeParaNCM` para a pasta onde você salvou os dados.
5. Clique em **Atualizar**.

### Dados que não estão no repositório

Os arquivos grandes ficam fora do Git (veja o `.gitignore`):

| Arquivo | De onde vem |
|---|---|
| `fVendas_simulado.csv` | Vendas geradas para estudo (simuladas) |
| `olist_products_dataset.csv` | Cadastro de produtos do dataset público da Olist (Kaggle) |
| `TabelaIBPTax*.csv` | Tabela de alíquotas do IBPT por estado |

O `DePara_Categoria_NCM.csv`, que liga cada categoria de produto a um NCM, está no repositório.

## Estrutura do repositório

```
├── impostos por produto.pbip            # abre o projeto no Power BI Desktop
├── impostos por produto.Report/         # páginas e visuais (formato PBIR)
├── impostos por produto.SemanticModel/  # tabelas, relações e medidas (formato TMDL)
├── medidas.dax                          # principais medidas DAX, para leitura rápida
├── DePara_Categoria_NCM.csv             # de-para de categoria para NCM
└── imagens/                             # prints do painel
```

## Aviso

Os valores de imposto são aproximados, como prevê a Lei 12.741/2012, e não substituem a apuração fiscal.
