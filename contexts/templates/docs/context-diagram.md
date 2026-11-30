# Context Diagram

## Utilidade

Delimita o escopo do épico: o sistema como uma caixa única, os atores e sistemas externos com que ele se relaciona e as informações que trafegam entre eles. Mostra o que está dentro e o que está fora da fronteira. **Obrigatório em todo épico.**

## Layout de Documentação

````markdown
# Diagrama de Contexto — <épico>
Status: draft | approved | deprecated · Owner: requirements · Updated: YYYY-MM-DD
Inputs: <artefatos usados>

```mermaid
flowchart LR
    SYS(("Escrevas"))
    AUTOR["Autor"]
    LEITOR["Leitor"]
    EXT["<Sistema externo>"]

    AUTOR -->|"matéria geolocalizada"| SYS
    SYS -->|"matérias próximas"| LEITOR
    SYS -->|"<informação>"| EXT
    EXT -->|"<informação>"| SYS
```

## Entidades externas
- <ator ou sistema>: <papel na relação com o sistema>
````

## Regras de notação

- Um único nó para o sistema, em círculo (`(("..."))`); nada interno a ele aparece (telas, módulos, banco).
- Entidades externas em retângulo: pessoas (por papel, não por nome) e sistemas de terceiros.
- Toda seta tem rótulo com a **informação** que trafega (substantivo), nunca a ação ("matéria publicada", não "publicar").
- Seta no sentido do fluxo da informação; fluxo nos dois sentidos são duas setas.
- Só entra o que cruza a fronteira neste épico.

## Caminho do Arquivo

`doc/requirements/<slug-epic>/context-diagram.md`
