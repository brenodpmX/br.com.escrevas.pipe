# Débito

## Utilidade

Sinalização criada por um agente quando encontra bloqueio, inconsistência ou falta de informação que impede sua continuidade. O débito é uma **dependência resolvida por outro agente** (negócio/requisitos/design/arquitetura), que assume a decisão no board `debito`. Ao abrir um débito, bloqueie a issue de origem **apenas** pela relação de dependência de bloqueio (conforme a convenção do seu contexto); **não** adicione `/need_human` — o débito não aguarda um humano, e marcá-lo criaria uma espera humana redundante sobre um trabalho que é de outro agente.

## Quando abrir

Apenas para lacuna de DEFINIÇÃO fora da autoridade de quem detectou: decisão de negócio ausente, requisito ou regra de negócio incompleto ou ambíguo, decisão de design ou arquitetural pendente. Resolução é de outro agente (product/requirements/ux/architecture).

## Quando NÃO abrir

Trabalho técnico do próprio engenheiro não é débito — resolva: commit ausente, conflito de merge, histórico git, subir ambiente (`bash dev/dev.sh`), ler código, localizar arquivo, investigar erro, escrever/ajustar teste. Bloqueio técnico bem definido acima do seu nível: escale (ver persona de engenharia), não abra débito.

## Layout de Issue

```markdown
# <título do débito>

## Descrição
<o que está inconsistente, faltando ou bloqueando>

## Impacto
<o que fica bloqueado por este débito>

## Origem
<agente e etapa que detectou>

## Resolução sugerida
<ação necessária para resolver>

## Referências (obrigatório)
- **Branch desta issue**: `(ainda não criada)` — NÃO preencha este campo ao criar o débito. A branch de correção é criada pela própria issue de débito, na primeira coluna do board `debito`, a partir da branch de origem/pai. Deixe sempre `(ainda não criada)` na criação.
- **Issue pai**: #<id> — <nome da issue que originou o débito>   (a issue bloqueada por este débito)
- **Branch da issue pai**: `<branch-pai>`   (branch de origem, sobre a qual a correção é aplicada)

<adicionar tags aqui>
```

## Board

`debito` — abra o débito na coluna do responsável que se entende deve iniciar a correção, conforme o domínio da lacuna:

- `product`: decisão de negócio (visão, problema, PR/FAQ, escopo da iniciativa ou fatiamento em épicos);
- `requirements`: requisitos funcionais, regras de negócio, requisitos não-funcionais ou modelos de requisitos;
- `ux`: fluxo de navegação ou protótipo;
- `architecture`: decisão arquitetural.
