# Data Dictionary

## Utilidade

Define, em termos de negócio, os campos que o épico manipula: significado, formato, domínio de valores, obrigatoriedade e validações. **Opcional: só quando estritamente necessário** (critério de uso no contexto do requirements).

## Layout de Documentação

```markdown
# Dicionário de Dados — <épico>
Status: draft | approved | deprecated · Owner: requirements · Updated: YYYY-MM-DD
Inputs: <artefatos usados>

| Entidade | Campo | Significado | Formato/domínio | Obrigatório | Validação | Regra |
|----------|-------|-------------|-----------------|-------------|-----------|-------|
| MATERIA | título | título exibido da matéria | texto, 10 a 120 caracteres | sim | sem apenas espaços | RN-XXX |
| MATERIA | categoria | classificação editorial | lista: política, cultura, cidade | sim | valor da lista | RN-XXX |
```

## Regras de notação

- Formato em termos de negócio (texto, número, data, lista de valores), nunca tipos de banco.
- Domínios fechados listados por extenso.
- Entidades com o mesmo nome do `conceptual-data-model.md`, quando existir.

## Caminho do Arquivo

`doc/requirements/<slug-epic>/data-dictionary.md`
