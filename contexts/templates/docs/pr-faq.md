# PR/FAQ

## Utilidade

Documento do método Working Backwards: descreve a iniciativa a partir do lançamento, como um press release na voz do usuário, seguido de um FAQ. O press release obriga a clareza sobre o valor para o usuário; o FAQ interno registra a discussão entre product e dono do produto (nuances, alternativas, renúncias, riscos e decisões). Complementa `vision.md` e `problem-space.md` sem repeti-los.

## Layout de Documentação

```markdown
# PR/FAQ — <nome da iniciativa>

Status: draft | approved | deprecated
Owner: product
Last updated: YYYY-MM-DD

## Inputs
- <arquivos utilizados>

## Press release

**<Título: o lançamento em uma linha, na voz do usuário>**
*<Subtítulo: para quem é e qual benefício entrega>*

<Resumo: o que é lançado e por que importa, em 2 a 3 frases.>

<Problema: a dor como o usuário a vive hoje.>

<Solução: como o produto resolve essa dor, sem tecnologia.>

> "<Citação do Escrevas: por que fizemos isto agora.>"

<Como funciona para o usuário: a experiência em poucas frases.>

> "<Depoimento hipotético de um usuário do público-alvo.>"

<Como começar a usar.>

## FAQ externo
### <pergunta que o usuário faria>
<resposta>

## FAQ interno
### <pergunta difícil discutida entre product e dono>
<resposta ou decisão>
- Alternativas consideradas: <alternativa> (descartada porque <motivo>)
- Divergência registrada: <posição contrária e risco apontado> (ou "nenhuma")
- Status: decidido | em aberto | sem lastro

## Fora de escopo
- <o que conscientemente não entra e por quê>
```

## Regras

- Press release com no máximo uma página, em linguagem do usuário, sem jargão nem tecnologia.
- O FAQ interno cobre, no mínimo: por que agora, custo de não fazer, como o sucesso será medido, maiores riscos, o que deixamos de fazer ao priorizar isto e as alternativas descartadas.
- Toda resposta sem evidência leva o status `sem lastro`.
- Não repita o que já está em `vision.md` ou `problem-space.md`; referencie.

## Caminho do Arquivo

`doc/product/<slug-iniciativa>/pr-faq.md`
