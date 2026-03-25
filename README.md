# ✦ Universo Musical: Grafo de Influências

Acesse aqui: <https://anneestherlf.github.io/ponderada-raiane-e-anne/>

Visualização interativa de dados desenvolvida com **D3.js**, representando as influências entre gêneros musicais ao longo da história.

## Alunas

- **Raiane Araujo Brandão**
- **Anne Esther Lins Figueirôa**

---

## Sobre o projeto

A visualização exibe um **grafo de influências musicais**, onde cada círculo representa um gênero musical e cada linha conecta gêneros que se influenciaram mutuamente. O tamanho de cada círculo indica a influência relativa do gênero no cenário musical global.

Os gêneros são agrupados e coloridos por era:

| Cor | Era |
|-----|-----|
| 🔴 Vermelho | Raízes (1900–1940) |
| 🟡 Amarelo | Meio Século (1940–1960) |
| 🟢 Verde | Era Moderna (1960–1980) |
| 🩵 Ciano | Contemporâneo (1980–2000) |
| 🟣 Roxo | Atual (2000+) |

---

## Como usar

Abra o arquivo `index.html` diretamente no navegador. Nenhuma instalação é necessária.

| Interação | O que faz |
|-----------|-----------|
| **Passar o mouse** sobre um nó | Destaca o gênero e suas conexões |
| **Arrastar** um nó | Reposiciona o gênero no grafo |
| **Scroll do mouse** | Zoom in / zoom out |
| **Arrastar o fundo** | Move o grafo pela tela |

---

## Requisitos técnicos atendidos

- **Dados:** 29 gêneros musicais e mais de 55 conexões de influência
- **Animação** com `.transition()`: entrada dos nós em cascata e expansão ao hover
- **Interação** com `d3.drag()`: arraste de nós e `d3.quadtree()`: detecção eficiente de hover
- **Zoom e pan** com `d3.zoom()`

---

## Tecnologias

- HTML5 + CSS3
- JavaScript
- [D3.js v7](https://d3js.org/)
