# 📊 Análise de Vendas com Pandas

![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=flat&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-data%20analysis-150458?style=flat&logo=pandas&logoColor=white)

> Script de linha de comando para explorar operações fundamentais de manipulação de dados com Pandas: merge, tratamento de nulos, agregação (`groupby`) e filtragem, sobre uma base simulada de clientes e vendas.

---

## 📌 Sobre o projeto

Duas tabelas simulam um cenário simples de e-commerce: uma com **clientes** (id, nome, cidade) e outra com **vendas** (id do cliente, produto, valor). O script oferece um menu interativo no terminal para aplicar diferentes operações de análise sobre esses dados — útil como exercício prático dos blocos básicos que sustentam qualquer pipeline de análise de dados em Pandas.

## ⚙️ Funcionalidades

O menu interativo permite:

| Opção | Ação |
|---|---|
| 1 | Identificar e tratar valores nulos na tabela de vendas (preenche `id` e `valor` ausentes com `0`) |
| 2 | Fazer o merge entre `clientes` e `vendas` pela coluna `id` |
| 3 | Calcular o total gasto por cliente (`groupby` + `sum`) |
| 4 | Calcular o total gasto por cidade (`groupby` + `sum`) |
| 5 | Descobrir o produto com mais vendas registradas (por contagem de transações) |
| 6 | Filtrar apenas vendas com valor acima de R$200 |
| 7 | Sair |

## 🛠 Tecnologias

- **Python 3.10+**
- **Pandas** — manipulação e agregação de dados
- **NumPy** — suporte a operações numéricas

## 📥 Instalação

```bash
pip install pandas numpy
```

## ▶️ Como executar

```bash
python analise_vendas.py
```

O terminal exibirá o menu de opções — digite o número correspondente à operação desejada e pressione Enter.

## 🚀 Possíveis melhorias futuras

- Tratar os nulos **antes** de montar o merge principal, para que a opção 1 já reflita nas demais consultas
- Transformar o menu em loop (`while`), permitindo várias operações na mesma execução sem reiniciar o script
- Adicionar validação de entrada para opções fora do intervalo 1-7

## 👤 Autor

**Gui** — Estudante de Sistemas de Informação (Senac Santo Amaro)
