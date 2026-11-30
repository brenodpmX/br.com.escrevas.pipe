# Conceptual Data Model

## Utilidade

Mostra as entidades de negócio do épico e como se relacionam, com cardinalidades. É um modelo conceitual: não define tabelas, tipos nem chaves técnicas (isso é da arquitetura). **Opcional: só quando estritamente necessário** (critério de uso no contexto do requirements).

## Layout de Documentação

````markdown
# Modelo Conceitual de Dados — <épico>
Status: draft | approved | deprecated · Owner: requirements · Updated: YYYY-MM-DD
Inputs: <artefatos usados>

```mermaid
erDiagram
    AUTOR ||--o{ MATERIA : "escreve"
    MATERIA }o--|| LOCAL : "está vinculada a"
    LEITOR ||--o{ DENUNCIA : "registra"
    MATERIA ||--o{ DENUNCIA : "recebe"
```

## Entidades
- <ENTIDADE>: <definição de negócio> · Regras: <RN-XXX>
````

## Regras de notação

- Mermaid `erDiagram` com notação pé-de-galinha (`||` exatamente um, `o|` zero ou um, `}o` zero ou muitos, `}|` um ou muitos).
- Entidade no singular, nome de negócio, em maiúsculas e sem acento.
- Todo relacionamento tem rótulo com verbo no sentido da leitura da esquerda para a direita.
- Sem atributos no diagrama; formatos e validações de campos, quando necessários, vão para o `data-dictionary.md`.

## Caminho do Arquivo

`doc/requirements/<slug-epic>/conceptual-data-model.md`
