# Modelo Power BI

## Fatos

### fact_execucao_rpa
- run_id
- data_execucao
- duracao
- status
- qtd_processada
- qtd_erro

### fact_eventos_rpa
- event_id
- run_id
- etapa
- status
- mensagem

## Dimensões

### dim_natureza_juridica
- COD_NATJURIDICA
- DESC_NATJURIDICA

### dim_uf
- UF

### dim_municipio
- MUNICIPIO