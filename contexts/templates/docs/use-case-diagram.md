# Use Case Diagram

## Utilidade

Mostra o que cada ator faz no sistema: as capacidades do épico agrupadas por quem as aciona. É o mapa que liga atores a requisitos funcionais e orienta a quebra em stories. **Obrigatório em todo épico.**

## Layout de Documentação

````markdown
# Casos de Uso — <épico>
Status: draft | approved | deprecated · Owner: requirements · Updated: YYYY-MM-DD
Inputs: <artefatos usados>

```mermaid
flowchart LR
    AUTOR["«ator» Autor"]
    LEITOR["«ator» Leitor"]

    subgraph SYS["Escrevas"]
        UC1(["UC-01 Publicar matéria"])
        UC2(["UC-02 Vincular local à matéria"])
        UC3(["UC-03 Descobrir matérias próximas"])
    end

    AUTOR --- UC1
    UC1 -.->|"«include»"| UC2
    LEITOR --- UC3
```

## Casos de uso
| ID | Caso de uso | Ator principal | Requisitos |
|----|-------------|----------------|------------|
| UC-01 | Publicar matéria | Autor | RF-001, RF-002 |
````

## Regras de notação

- Notação UML de casos de uso adaptada ao Mermaid `flowchart`.
- Ator em retângulo com o estereótipo `«ator»`, nomeado pelo papel; sistemas externos que acionam o caso também são atores.
- Caso de uso em formato estádio (`(["..."])`), dentro de um `subgraph` que representa a fronteira do sistema.
- Nome do caso de uso: verbo no infinitivo + objeto, com ID `UC-XX`.
- Associação ator–caso em linha sólida sem seta (`---`).
- `«include»` (obrigatório, sempre executado) e `«extend»` (opcional, sob condição) em seta pontilhada com rótulo; use só quando o reaproveitamento ou a variação for relevante.
- Todo caso de uso aponta para ao menos um RF na tabela.

## Caminho do Arquivo

`doc/requirements/<slug-epic>/use-case-diagram.md`
