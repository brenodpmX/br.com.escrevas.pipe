# Event-Response Table

## Utilidade

Lista os eventos a que o sistema deve reagir sem partir de uma ação do usuário na tela (eventos de sistemas externos, de tempo ou de condição) e a resposta esperada para cada um. **Opcional: só quando estritamente necessário** (critério de uso no contexto do requirements).

## Layout de Documentação

```markdown
# Tabela Evento-Resposta — <épico>
Status: draft | approved | deprecated · Owner: requirements · Updated: YYYY-MM-DD
Inputs: <artefatos usados>

| ID | Evento | Tipo | Condição/estado | Resposta esperada | Rastreio |
|----|--------|------|-----------------|-------------------|----------|
| EV-01 | prazo de destaque da matéria vence | temporal | matéria em destaque | retirar o destaque e avisar o autor | RF-XXX, RN-XXX |
| EV-02 | provedor informa local desativado | externo | matéria vinculada ao local | <resposta> | RF-XXX |
```

## Regras de notação

- Tipo: `externo` (vem de outro sistema), `temporal` (data, prazo ou agenda) ou `condição` (limite atingido, estado alcançado).
- Resposta descreve o efeito de negócio observável, não o mecanismo.
- Mesmo evento com respostas diferentes por estado: uma linha por estado.

## Caminho do Arquivo

`doc/requirements/<slug-epic>/event-response-table.md`
