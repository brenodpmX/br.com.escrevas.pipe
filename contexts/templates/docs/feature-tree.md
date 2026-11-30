# Feature Tree

## Utilidade

Mostra a decomposição do escopo em funcionalidades e subfuncionalidades, numa hierarquia visual. **Opcional: só quando estritamente necessário** (critério de uso no contexto do requirements).

## Layout de Documentação

````markdown
# Árvore de Funcionalidades — <épico>
Status: draft | approved | deprecated · Owner: requirements · Updated: YYYY-MM-DD
Inputs: <artefatos usados>

```mermaid
mindmap
  root((Geojornalismo))
    Publicação
      Redigir matéria
      Vincular local
    Descoberta
      Matérias próximas
      Filtro por raio
```
````

## Regras de notação

- Mermaid `mindmap`; a raiz é o épico.
- No máximo três níveis abaixo da raiz.
- Nós como substantivo ou verbo + objeto, curtos.
- Toda folha corresponde a ao menos um RF.

## Caminho do Arquivo

`doc/requirements/<slug-epic>/feature-tree.md`
