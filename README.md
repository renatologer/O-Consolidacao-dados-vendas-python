# O-Consolidacao-dados-vendas-python

Notebook Python (Jupyter) para consolidar múltiplos arquivos Excel de vendas (2021, 2022 e 2023) em uma única base de dados, com exportação nos formatos **Excel**, **CSV** e **TXT**.

## 📋 O que o notebook faz

1. **Leitura individual** dos arquivos `Vendas2021.xlsx`, `Vendas2022.xlsx` e `Vendas2023.xlsx` para inspeção inicial (`head()`).
2. **Consolidação automática**: percorre todos os arquivos `.xlsx` de uma pasta, lê cada um com `pandas.read_excel` e concatena tudo em um único `DataFrame` com `pandas.concat`.
3. **Exportação** do resultado consolidado (`VendasGeral`) em três formatos:
   - `.xlsx` (Excel)
   - `.csv`
   - `.txt` (separado por vírgula)

## 🛠️ Tecnologias

- Python 3.13
- [pandas](https://pandas.pydata.org/)
- [openpyxl](https://openpyxl.readthedocs.io/) (engine usada pelo pandas para ler/escrever `.xlsx`)

## 📁 Estrutura esperada de pastas
