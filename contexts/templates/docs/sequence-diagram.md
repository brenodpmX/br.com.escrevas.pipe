# Business Sequence Diagram

## Utilidade

Mostra, em linguagem de negócio, a ordem das interações entre atores, o sistema e sistemas externos num cenário. **Opcional: só quando estritamente necessário** (critério de uso no contexto do requirements).

## Layout de Documentação

````markdown
# Sequência de Negócio — <épico> — <cenário>
Status: draft | approved | deprecated · Owner: requirements · Updated: YYYY-MM-DD
Inputs: <artefatos usados>

```mermaid
sequenceDiagram
    actor Autor
    participant SYS as Escrevas
    participant EXT as <Sistema externo>

    Autor->>SYS: envia matéria com local
    SYS->>EXT: solicita validação do local
    alt local confirmado
        EXT-->>SYS: local confirmado
        SYS-->>Autor: matéria publicada
    else local não encontrado
        EXT-->>SYS: local não encontrado
        SYS-->>Autor: pede outro local
    end
```

## Notas
- <mensagem ou bloco>: <RF-XXX / RN-XXX>
````

## Regras de notação

- Mermaid `sequenceDiagram`; pessoas com `actor`, sistemas com `participant`.
- O Escrevas é um participante único (caixa-preta); componentes internos, endpoints e protocolos são da arquitetura e não aparecem.
- Mensagem em linguagem de negócio; seta sólida (`->>`) para solicitação, tracejada (`-->>`) para resposta.
- Variações com `alt`/`else`, opcionais com `opt`, repetições com `loop`.
- Um cenário por diagrama.

## Caminho do Arquivo

`doc/requirements/<slug-epic>/sequence-diagram-<cenario>.md`
