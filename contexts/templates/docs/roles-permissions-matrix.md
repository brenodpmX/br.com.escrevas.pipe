# Roles and Permissions Matrix

## Utilidade

Define quem pode executar cada ação do épico, por papel. Referência única para UX (o que mostrar), arquitetura e engenharia (autorização) e QA (casos de acesso negado). **Opcional: só quando estritamente necessário** (critério de uso no contexto do requirements).

## Layout de Documentação

```markdown
# Matriz de Papéis e Permissões — <épico>
Status: draft | approved | deprecated · Owner: requirements · Updated: YYYY-MM-DD
Inputs: <artefatos usados>

| Ação | Visitante | Leitor | Autor | Moderador |
|------|-----------|--------|-------|-----------|
| Ver matéria publicada | sim | sim | sim | sim |
| Editar matéria | não | não | condicional (RN-XXX) | não |
| Remover matéria | não | não | condicional (RN-XXX) | sim |

## Papéis
- <papel>: <quem é e como obtém o papel>
```

## Regras de notação

- Linhas são ações (verbo no infinitivo + objeto); colunas são papéis de negócio.
- Valores apenas `sim`, `não` ou `condicional (RN-XXX)`; a condição é sempre uma regra de negócio referenciada.
- Nenhuma célula vazia.

## Caminho do Arquivo

`doc/requirements/<slug-epic>/roles-permissions-matrix.md`
