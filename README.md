# 🐍 Linguagem para Dataframes

Projeto da disciplina de **Compiladores** (Sistemas de Informação – UFRPE): uma linguagem simples, em português, para fazer operações em planilhas.

O código escrito na linguagem passa por **análise léxica e sintática com PLY** e é executado com **Pandas**. Os gráficos são gerados com Matplotlib, e a interface foi feita em Tkinter.

## ✍️ Exemplo

```
carregar "dados_text.xlsx" como df1
media de df1 para Quantidade
soma de df1 para Quantidade
descricao de df1
filtrar df1 onde Quantidade > 5
selecione Produto, Quantidade de df1
grafico de pizza de df1 para Produto, Quantidade
```

## 📋 Comandos da linguagem

| Comando | O que faz |
|:--|:--|
| `carregar "arquivo" como nome` | Carrega uma planilha e dá um nome a ela |
| `media de nome para coluna` | Calcula a média de uma coluna |
| `soma de nome para coluna` | Calcula a soma de uma coluna |
| `descricao de nome` | Mostra um resumo estatístico da planilha |
| `filtrar nome onde coluna > número` | Filtra as linhas pela condição |
| `selecione coluna1, coluna2 de nome` | Seleciona colunas |
| `grafico de nome para coluna` | Gera um gráfico de barras |
| `grafico de pizza de nome para coluna1, coluna2` | Gera um gráfico de pizza |

## ▶️ Como executar

```bash
pip install ply pandas matplotlib openpyxl
python interface.py
```

Na interface, escreva o código no campo **Código Fonte** e clique em **Executar**.

## 🛠️ Tecnologias

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![PLY](https://img.shields.io/badge/PLY-4B8BBE?style=for-the-badge)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?style=for-the-badge)
