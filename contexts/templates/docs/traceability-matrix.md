# Traceability Matrix

## Utilidade

Liga cada dor ou meta da tese de produto às regras, requisitos e critérios de aceitação que a atendem, para provar que nada ficou sem cobertura e que nada foi especificado sem motivo. **Opcional: só quando estritamente necessário** (critério de uso no contexto do requirements).

## Layout de Documentação

```markdown
# Matriz de Rastreabilidade — <épico>
Status: draft | approved | deprecated · Owner: requirements · Updated: YYYY-MM-DD
Inputs: <artefatos usados>

| Origem (dor/meta) | Fonte | Regras | Requisitos | Critérios de aceitação |
|-------------------|-------|--------|------------|------------------------|
| <dor ou meta> | vision.md / pr-faq.md | RN-001 | RF-001, RF-002 | RF-001 CA1, RF-002 CA2 |
```

## Regras de notação

- Toda dor ou meta da tese aparece ao menos uma vez; uma origem sem requisito é lacuna a sinalizar.
- Todo RF aparece ao menos uma vez; um RF sem origem é escopo a questionar.
- Apenas IDs; o conteúdo fica no artefato de origem.

## Caminho do Arquivo

`doc/requirements/<slug-epic>/traceability-matrix.md`
