# Decision Table

## Utilidade

Especifica uma regra que combina várias condições, mostrando a ação esperada para cada combinação, de modo que nenhuma fique esquecida. **Opcional: só quando estritamente necessário** (critério de uso no contexto do requirements).

## Layout de Documentação

```markdown
# Tabela de Decisão — <épico> — <regra>
Status: draft | approved | deprecated · Owner: requirements · Updated: YYYY-MM-DD
Inputs: <artefatos usados> · Regra: <RN-XXX>

| | R1 | R2 | R3 | R4 |
|---|---|---|---|---|
| **Condição:** autor verificado? | S | S | N | N |
| **Condição:** local dentro da área? | S | N | S | N |
| **Ação:** publicar imediatamente | X | | | |
| **Ação:** enviar para moderação | | X | X | |
| **Ação:** recusar publicação | | | | X |
```

## Regras de notação

- Condições nas primeiras linhas, ações nas últimas; cada coluna `R<n>` é uma regra.
- Valores das condições: `S`, `N` ou `-` (indiferente). Use `-` para colapsar combinações equivalentes.
- Cada regra marca ao menos uma ação com `X`.
- Todas as combinações possíveis cobertas (sem `-`, são 2^n colunas para n condições binárias); nenhuma coluna contraditória.

## Caminho do Arquivo

`doc/requirements/<slug-epic>/decision-table-<regra>.md`
