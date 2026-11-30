# State Diagram

## Utilidade

Mostra o ciclo de vida de uma entidade de negócio: estados possíveis, eventos que provocam cada transição e as condições que a permitem. **Opcional: só quando estritamente necessário** (critério de uso no contexto do requirements).

## Layout de Documentação

````markdown
# Diagrama de Estados — <épico> — <entidade>
Status: draft | approved | deprecated · Owner: requirements · Updated: YYYY-MM-DD
Inputs: <artefatos usados>

```mermaid
stateDiagram-v2
    [*] --> Rascunho
    Rascunho --> Publicada: autor publica [local válido]
    Publicada --> Denunciada: leitor denuncia
    Denunciada --> Publicada: moderação rejeita denúncia
    Denunciada --> Removida: moderação aceita denúncia
    Removida --> [*]
```

## Transições
| De | Para | Evento | Condição | Regra |
|----|------|--------|----------|-------|
| Rascunho | Publicada | autor publica | local válido | RN-XXX |
````

## Regras de notação

- Mermaid `stateDiagram-v2`; `[*]` marca início e fim.
- Estado nomeado como situação da entidade (adjetivo ou particípio: "Publicada").
- Transição rotulada `evento [condição]`; a condição só quando existir.
- Todo estado é alcançável e tem saída, exceto os finais.
- Uma entidade por diagrama.

## Caminho do Arquivo

`doc/requirements/<slug-epic>/state-diagram-<entidade>.md`
