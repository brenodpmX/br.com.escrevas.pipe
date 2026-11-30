# Epic

## Utilidade

Fatia de uma iniciativa aprovada: um bloco que entrega valor sozinho e vai para produção sem esperar os demais. É criado pela coluna de fatiamento do board `iniciativa`, a partir do plano de fatiamento (`epicos.md`) do product, e passa por requisitos, prototipação, arquitetura, stories, homologação e implantação.

## Layout de Issue

```markdown
# <nome do épico, como no plano de fatiamento>

## Objetivo
<valor entregue, copiado do plano>

## Escopo
<o que inclui, copiado do plano>

## Fora de escopo
<limites, copiados do plano>

## Iniciativa
- **Iniciativa**: #<id> — <nome da iniciativa>
- **Documentos de produto**: `doc/product/<slug-iniciativa>/` (vision.md, problem-space.md, pr-faq.md, epicos.md)

## Referências (obrigatório)
- **Branch desta issue**: `(ainda não criada)` — NÃO preencha este campo ao criar o épico. A branch de trabalho é criada pelo próprio épico, na primeira coluna do board `epic`, a partir da branch pai.
- **Issue pai**: #<id> — <nome da iniciativa>
- **Branch da issue pai**: `main`   (sempre `main`: a documentação da iniciativa já foi mergeada nela, e o épico nasce dela e volta para ela)

<adicionar tags aqui>
```

Anotações e comandos obrigatórios: `pai: #<id da iniciativa> - <nome>`, `branch pai: main`, `branch: (ainda não criada)`, `boards: epic`; `/parent #<id da iniciativa>` e `/blocks #<id da iniciativa>`.

## Board

`epic` — coluna `backlog`
