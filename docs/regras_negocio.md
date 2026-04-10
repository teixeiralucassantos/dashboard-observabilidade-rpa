# Regras de Negócio

## Normalização
- CNPJ como string
- UF em maiúsculo
- CEP como string

## Qualidade
- CNPJ duplicado → erro
- UF nulo → erro
- Município nulo → erro

## Enriquecimento
- Join por COD_NATJURIDICA
- Se não encontrado → "Não mapeado"

## Logs
Cada etapa gera eventos:
- START
- SUCCESS
- ERROR
- RETRY