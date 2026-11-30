# Épicos (plano de fatiamento)

## Utilidade

Fatia a iniciativa aprovada em épicos, cada um entregando valor sozinho e podendo ir para produção sem esperar os demais. Elaborado pelo product com o dono, ao fim da análise de negócio. A coluna de fatiamento cria uma issue no board `epic` para cada épico, por onda; o requirements especifica cada épico depois.

## Layout de Documentação

```markdown
# Épicos — <nome da iniciativa>

Status: draft | approved | deprecated
Owner: product
Last updated: YYYY-MM-DD

## Inputs
- <arquivos utilizados>

## Épico: <nome>

**Objetivo:** <valor entregue>
**Escopo:** <o que inclui>
**Fora de escopo:** <limites claros>
**Onda:** <1, 2, ...>
**Depende de:** <épicos de ondas anteriores, ou "nenhum">
```

## Regras

- Fatie o mínimo necessário: uma iniciativa pequena é um épico só.
- Objetivo, escopo e fora de escopo em nível de negócio; requisitos e modelos são do requirements.
- Ondas apenas quando um épico só fizer sentido depois de outro estar em produção. Épicos da mesma onda rodam em paralelo.

## Caminho do Arquivo

`doc/product/<slug-iniciativa>/epicos.md`
