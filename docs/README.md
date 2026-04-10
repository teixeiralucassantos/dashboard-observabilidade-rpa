# Dashboard de Observabilidade RPA (CSV → Power BI)

## 📌 Objetivo
Criar um sistema de observabilidade para processos RPA baseado em arquivos CSV, permitindo análise de execução, falhas, performance e qualidade de dados.

## 📂 Fontes de Dados
- 202603_CNPJ.csv
- 202603_NaturezaJuridica.csv

## 🔄 Pipeline

1. Ingestão dos dados
2. Padronização
3. Validação
4. Enriquecimento
5. Geração de logs
6. Agregação
7. Exportação para Power BI

## 📊 Outputs

- Base enriquecida de CNPJ
- Logs de execução
- Métricas de execução
- Métricas de qualidade
- Tabelas analíticas para Power BI

## 📁 Estrutura

- raw → dados brutos
- staging → dados intermediários
- curated → dados tratados
- powerbi → dados finais para dashboard

## 📈 Power BI

Importar os CSVs da pasta `data/powerbi` e criar relações:

- fact_execucao_rpa → dim_natureza_juridica
- fact_eventos_rpa → fact_execucao_rpa

## 🎯 Indicadores

- Taxa de sucesso
- Tempo médio de execução
- Volume processado
- Erros por etapa
- Qualidade de dados