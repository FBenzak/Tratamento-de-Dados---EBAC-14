# Telecom Churn Data Cleaning

> Script em Python utilizando a biblioteca **Pandas** para limpeza, tratamento e padronização de um conjunto de dados de Churn (rotatividade de clientes) do setor de telecomunicações.
> 
## Sobre o Projeto
Este script foi desenvolvido como parte de uma tarefa de análise de dados (Módulo 08). O objetivo principal é preparar a base bruta de dados `CHURN_TELECON_MOD08_TAREFA.csv`, removendo inconsistências, tratando valores ausentes (nulos), corrigindo erros de digitação e padronizando o formato das colunas para análises futuras ou modelos de Machine Learning.

## Pipeline de Tratamento
O script executa as seguintes etapas sequenciais de engenharia de dados:

1. **Análise Inicial:** Identificação dos tipos de dados (`dtypes`) e cálculo do percentual de valores faltantes por coluna.
2. **Remoção de Nulos Críticos:** Eliminação de linhas com valores ausentes nas colunas determinantes `Genero` e `Churn`.
3. **Imputação de Dados:**
   - Preenchimento de valores nulos em `PhoneService` utilizando a **moda** (valor mais comum).
   - Preenchimento de valores nulos em `Pagamento_Mensal` utilizando a **mediana**.
4. **Padronização de Strings:** Aplicação de um loop que remove espaços em branco (`strip`) e converte textos para letras minúsculas (`lower`).
5. **Correção de Categorias:** Mapeamento e correção manual dos dados de gênero de `f`/`m` para `female`/`male`.
6. **Traducão e Renomeação:** Alteração dos nomes das colunas de inglês/mistos para português utilizando o padrão **snake_case**.

## Tecnologias Utilizadas
* **Python 3.x**
* **Pandas** (Biblioteca principal para manipulação de dados)

## Como Executar o Script

### Pré-requisitos
Certifique-se de ter o Python e o gerenciador de pacotes pip instalados. Em seguida, instale o Pandas:
```bash
pip install pandas
```

### Execução
1. Garanta que o arquivo da base de dados bruta (`CHURN_TELECON_MOD08_TAREFA.csv`) esteja no mesmo diretório do script ou corrija o caminho da função `pd.read_csv()`.
2. Execute o arquivo do script:
```bash
python seu_script.py
```
