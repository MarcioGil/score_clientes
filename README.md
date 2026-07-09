# Projeto Python IA - Score de Crédito

Este projeto é uma implementação didática de um fluxo de Machine Learning para classificar o score de crédito de clientes em categorias como Ruim, Ok e Bom.

## Objetivo

A ideia é usar informações cadastrais e comportamentais dos clientes para treinar um modelo capaz de prever o score de crédito automaticamente.

## Como funciona

1. Carregamento dos dados a partir de arquivos CSV.
2. Transformação das colunas categóricas com LabelEncoder.
3. Divisão dos dados em treino e teste.
4. Treinamento de modelos de classificação, como Random Forest e KNN.
5. Comparação da acurácia para escolher o melhor modelo.
6. Aplicação do modelo treinado para prever novos clientes.

## Arquivos do projeto

- gabarito (3).ipynb: notebook com o fluxo completo do projeto.
- clientes (2).csv: base de clientes usada para treinamento.
- novos_clientes (1).csv: base de novos clientes para previsão.

## Requisitos

Instale as dependências com:

```bash
pip install -r requirements.txt
```

## Como executar

1. Abra o notebook em Jupyter Notebook ou VS Code.
2. Execute as células em ordem.
3. O notebook irá:
   - carregar os dados;
   - preparar as colunas;
   - treinar o modelo;
   - mostrar a acurácia;
   - prever o score para os novos clientes.

## Observações

Este é um projeto de estudo, então a lógica prioriza didática e clareza do fluxo de ML sobre produção e otimização avançada.
