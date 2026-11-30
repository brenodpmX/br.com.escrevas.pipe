# Iniciativa

## Utilidade

Demanda de produto que inicia o ciclo da esteira, de origem humana ou de um incidente (post mortem). É o nível mais alto de trabalho, acima dos épicos. Passa pela discussão de negócio entre product e dono, pela aprovação e pelo fatiamento em épicos; cada épico segue seu próprio ciclo até produção. Depois da análise de negócio, o corpo é a fotografia do que a iniciativa vai entregar, mantida pelo product.

## Layout de Issue

```markdown
# <título da iniciativa>

## Descrição
<o que o dono precisa>

## Contexto
<por que esta iniciativa existe; se nasceu de incidente, cite o incidente: #<id> — <nome>>

## Resultado esperado
<o que se espera ao final>

## Documentos de produto
<preenchido pelo product: caminhos de vision.md, problem-space.md, pr-faq.md e epicos.md em `doc/product/<slug-iniciativa>/`>

## Referências (obrigatório)
- **Branch desta issue**: `(ainda não criada)` — NÃO preencha este campo ao criar a iniciativa. A branch de trabalho é criada pela própria iniciativa, na primeira coluna do board `iniciativa`, a partir de `main`.

<adicionar tags aqui>
```

A iniciativa não tem issue pai nem branch pai: mesmo quando nasce de um incidente, ela não é filha dele. Cite o incidente no Contexto.

## Board

`iniciativa` — coluna `backlog`
