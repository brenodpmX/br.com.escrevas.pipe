# Activity Diagram

## Utilidade

Descreve o processo principal do épico ponta a ponta: atividades, decisões, caminhos alternativos e as passagens entre atores, organizadas em raias. Mostra quem faz o quê e em que ordem. **Obrigatório em todo épico** (ao menos o processo principal).

## Layout de Documentação

````markdown
# Diagrama de Atividade — <épico> — <processo>
Status: draft | approved | deprecated · Owner: requirements · Updated: YYYY-MM-DD
Inputs: <artefatos usados>

```mermaid
flowchart TD
    subgraph AUTOR["Autor"]
        I(["Início"]) --> A1["Redigir matéria"]
        A1 --> A2["Informar local"]
    end
    subgraph SYS["Escrevas"]
        A2 --> D1{"Local válido?"}
        D1 -->|"sim"| A3["Publicar matéria"]
        D1 -->|"não"| A4["Indicar local inválido"]
        A3 --> F(["Fim"])
    end
    A4 --> A2
```

## Notas
- <decisão ou atividade>: <RN-XXX / RF-XXX aplicáveis>
````

## Regras de notação

- Notação de diagrama de atividade UML adaptada ao Mermaid `flowchart TD`.
- Uma raia (`subgraph`) por ator ou sistema; cada atividade fica na raia de quem a executa.
- Início e fim em formato estádio (`(["Início"])`, `(["Fim"])`); um único início; um ou mais fins.
- Atividade em retângulo: verbo no infinitivo + objeto.
- Decisão em losango com pergunta fechada (`{"...?"}`); toda saída rotulada e todas as saídas possíveis representadas.
- Exceções relevantes ao negócio aparecem como caminho; detalhes técnicos não.
- Um diagrama por processo; processos alternativos só em diagrama próprio quando forem relevantes.

## Caminho do Arquivo

`doc/requirements/<slug-epic>/activity-diagram.md`
