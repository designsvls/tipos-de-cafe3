# Tipos de Café

Projeto da disciplina **Linguagem de Script para Web** (Análise e Desenvolvimento de Sistemas, IFTM Campus Uberaba Parque Tecnológico).

## Nome :
**Gabriel Veloso Santos Silva**

## Tema escolhido

**26 · Tipos de café**

## Links

- Repositório: https://github.com/gabrielveloso-sys/tipos-de-cafe2
- Site publicado: https://designsvls.github.io/tipos-de-cafe3/

## Atividade 3: Catálogo dinâmico em JSON

Página nova: [catalogo.html](catalogo.html), com link no menu de todas as páginas. Ela carrega o arquivo [dados.json](dados.json) com `fetch` e mostra os 14 cafés do catálogo. É preciso abrir por um servidor (extensão Live Server do VS Code ou GitHub Pages), porque o `fetch` não funciona com duplo clique no arquivo.

### Campos do dados.json

O arquivo é um array com 14 objetos. Os preços são valores médios ilustrativos, escolhidos para este trabalho.

| Campo | Tipo | Descrição |
|-------|------|-----------|
| `id` | number | Identificador único do café (usado nos favoritos) |
| `nome` | string | Nome do café |
| `categoria` | string | Espresso, Com leite, Coado e infusão ou Gelado |
| `intensidade` | number | Intensidade de 1 (suave) a 5 (muito forte) |
| `porcao_ml` | number | Tamanho típico da porção, em mililitros |
| `preco` | number | Preço médio ilustrativo, em reais |
| `leite` | boolean | `true` se leva leite |
| `gelado` | boolean | `true` se é servido gelado |
| `tags` | array de strings | Características do café, usadas também na busca |
| `preparo` | objeto aninhado | `metodo` (string) e `tempo_min` (number, em minutos) |

### O que a página faz

- Carrega o JSON com `fetch` e `async/await`, verifica `r.ok` e mostra uma mensagem de erro na tela se algo falhar
- Cria os cartões com `<template>` e `textContent`, sem `innerHTML`
- Busca por texto (ignora acentos e maiúsculas), filtro por categoria (o `select` é montado a partir dos dados) e ordenação por nome, preço ou intensidade
- Resumo calculado com `reduce` (preço médio, mais caro, mais barato, intensidade média e favoritos), que muda junto com o filtro
- Favoritos salvos com `JSON.stringify` no `localStorage` e restaurados com `JSON.parse` ao abrir a página
- Mensagem quando nada é encontrado e contador com `aria-live="polite"`

## Estrutura

```
index.html
sobre.html
catalogo.html
catalogo.js
dados.json
estilo.css
favicon.svg
robots.txt
sitemap.xml
SEO.md
README.md
imagens/
prints/
```
