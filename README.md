# Projeto Front-End Responsivo 🚀

Este projeto foi criado com o objetivo de praticar e evoluir no desenvolvimento Front-End utilizando HTML, CSS e JavaScript.

A proposta é aprender desde a base da construção de páginas web até conceitos mais avançados de responsividade, organização de código e interação com o usuário.

---

## 📚 Objetivos do Projeto

* Aprender HTML semântico
* Praticar CSS moderno
* Trabalhar com Flexbox e Responsividade
* Criar menus responsivos
* Manipular elementos com JavaScript
* Entender como funciona a estrutura de um Front-End real
* Preparar a base para aprender React futuramente

---

## 🛠️ Tecnologias Utilizadas

* HTML5
* CSS3
* JavaScript
* Flexbox
* Media Queries

---

## 📱 Funcionalidades

✔️ Navbar Responsiva
✔️ Menu Hamburguer para Mobile
✔️ Layout Adaptável
✔️ Estrutura Organizada
✔️ Separação de arquivos HTML, CSS e JS

---

## 📂 Estrutura do Projeto

```bash
project/
│
├── index.html
├── styles.css
├── script.js
```

---

## 💡 O que foi aprendido

Durante o desenvolvimento deste projeto foram praticados conceitos importantes como:

### HTML

* Estruturação de páginas
* Tags semânticas
* Organização de conteúdo

----
# Explicação das Tags HTML — A partir do `<header>` 🚀

Este documento explica a função de cada tag utilizada no projeto, ajudando no entendimento da estrutura HTML e da construção de páginas web modernas.

---

# `<header>`

```html id="b2c2gf"
<header>
```

A tag `<header>` representa o cabeçalho da página ou de uma seção.

Normalmente ela contém:

* Logo
* Menu de navegação
* Título principal
* Informações importantes do topo

---

# `<nav>`

```html id="6uhydn"
<nav class="navbar">
```

A tag `<nav>` representa uma área de navegação.

Ela é usada para:

* menus
* links
* navegação do site

O atributo:

```html id="m1w14k"
class="navbar"
```

define uma classe CSS chamada:

```txt id="62f73w"
navbar
```

que será estilizada no CSS.

---

# `<div>`

```html id="50r1j2"
<div class="logo">AgroTech</div>
```

A tag `<div>` é um contêiner genérico.

Ela serve para:

* organizar elementos
* agrupar conteúdo
* facilitar estilização no CSS

Aqui ela está sendo usada para criar a logo do site.

---

# `<ul>`

```html id="2zcok8"
<ul class="nav-links">
```

A tag `<ul>` significa:

# Unordered List

(lista não ordenada)

Ela cria listas com marcadores.

Muito usada em menus.

---

# `<li>`

```html id="q83n89"
<li>
```

A tag `<li>` significa:

# List Item

(item da lista)

Cada link do menu fica dentro de um `<li>`.

---

# `<a>`

```html id="9g57bx"
<a href="#home">Home</a>
```

A tag `<a>` cria links.

O atributo:

```html id="p3v5zt"
href
```

define para onde o link vai.

---

# `#home`

```html id="ok8hwt"
href="#home"
```

O `#` aponta para uma seção da própria página.

Exemplo:

```html id="v9qsy8"
<section id="home">
```

Quando clicar:

* a página rola até essa seção.

---

# Menu Hamburguer

```html id="s6mr74"
<div class="burger">
```

Cria o botão hamburguer do menu mobile.

---

# As linhas do hamburguer

```html id="31n0h0"
<div class="line1"></div>
<div class="line2"></div>
<div class="line3"></div>
```

Cada `<div>` representa:

* uma linha do ícone ☰

O CSS transforma essas divs nas barrinhas.

---

# `<section>`

```html id="ch4a2r"
<section id="contact">
```

A tag `<section>` representa uma seção da página.

Serve para separar conteúdos.

Exemplos:

* contato
* serviços
* preços
* sobre

---

# `<h2>`

```html id="54c0pb"
<h2>Contato</h2>
```

A tag `<h2>` é um título.

HTML possui:

* h1
* h2
* h3
* h4
* h5
* h6

Quanto menor o número:

* maior a importância do título.

---

# `<form>`

```html id="2e5r3k"
<form class="contact-form">
```

A tag `<form>` cria um formulário.

Usado para:

* login
* cadastro
* contato
* envio de dados

---

# `<label>`

```html id="n3efnq"
<label for="name">Nome:</label>
```

A tag `<label>` define o nome de um campo.

Ela melhora:

* acessibilidade
* organização
* usabilidade

---

# `for="name"`

Conecta o label ao input:

```html id="fpm7w9"
<input id="name">
```

---

# `<input>`

```html id="cwks80"
<input type="text" id="name" required>
```

Cria um campo de entrada.

---

# `type="text"`

Define o tipo do campo.

Exemplos:

* text
* email
* password
* number

---

# `required`

```html id="4z4w9w"
required
```

Significa:

# obrigatório

O formulário não envia vazio.

---

# `<textarea>`

```html id="zvg4v0"
<textarea id="message"></textarea>
```

Cria uma área de texto maior.

Usada para:

* mensagens
* comentários
* descrições

---

# `<button>`

```html id="4dx0a4"
<button type="submit">Enviar</button>
```

Cria um botão.

---

# `type="submit"`

Envia o formulário.

---

# Tabela

## `<table>`

```html id="7upx6f"
<table class="pricing-table">
```

Cria uma tabela.

---

# `<thead>`

```html id="j3n5k3"
<thead>
```

Representa o cabeçalho da tabela.

---

# `<tbody>`

```html id="ycexot"
<tbody>
```

Representa o corpo da tabela.

---

# `<tr>`

```html id="ps18sq"
<tr>
```

Significa:

# Table Row

(linha da tabela)

---

# `<th>`

```html id="y1ok9u"
<th>Produto</th>
```

Representa:

# cabeçalho da coluna

Texto geralmente fica em negrito.

---

# `<td>`

```html id="m3l4gh"
<td>Sensor de Umidade</td>
```

Representa:

# célula da tabela

Onde ficam os dados.

---

# `<script>`

```html id="n1t45h"
<script src="script.js"></script>
```

Conecta o JavaScript externo ao HTML.

---

# `src="script.js"`

Define o arquivo JS que será carregado.

---

# Fluxo completo da página

```txt id="n0bzw3"
HTML → estrutura
CSS → aparência
JavaScript → interação
```

---

### Aprendido Aqui

✅ Estrutura semântica
✅ Navegação
✅ Formulários
✅ Tabelas
✅ Responsividade
✅ Organização HTML
✅ Conexão com CSS
✅ Conexão com JavaScript

---


### CSS

* Flexbox
* Responsividade
* Media Queries
* Estilização de menus
* Organização visual

---

# Guia Básico de Estilização CSS 🎨

Esse guia mostra os principais estilos usados no Front-End moderno para:

* tabelas
* formulários
* botões
* textos
* layouts
* menus
* responsividade

---

# 🎯 Estrutura Básica Universal

Quase todo projeto começa com isso:

```css id="44mnd0"
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}
```

---

# O que faz?

## `*`

Seleciona TODOS os elementos.

---

## `margin: 0`

Remove espaços externos.

---

## `padding: 0`

Remove espaços internos padrões.

---

## `box-sizing: border-box`

Faz largura e altura funcionarem corretamente.

MUITO usado em projetos profissionais.

---

# 🎨 BODY

```css id="62mp6d"
body {
    font-family: Arial, sans-serif;
    background-color: #f4f4f4;
    color: #333;
}
```

---

# Explicação

## `font-family`

Muda a fonte.

---

## `background-color`

Cor de fundo.

---

## `color`

Cor do texto.

---

# 📦 DIVS E CONTAINERS

```css id="rsvu0m"
.container {
    width: 90%;
    max-width: 1200px;
    margin: auto;
}
```

---

# Explicação

## `width`

Largura.

---

## `max-width`

Limite máximo.

---

## `margin: auto`

Centraliza.

---

# 🚀 FLEXBOX

## Colocar itens lado a lado

```css id="zycmgg"
display: flex;
```

---

## Espaço entre elementos

```css id="mgh3vj"
justify-content: space-between;
```

---

## Centralizar verticalmente

```css id="91stcx"
align-items: center;
```

---

## Direção em coluna

```css id="th4h2u"
flex-direction: column;
```

---

# 🧭 MENU/NAVBAR

```css id="d50lry"
.navbar {
    display: flex;
    justify-content: space-between;
    align-items: center;

    padding: 20px;

    background-color: #2e7d32;
}
```

---

# LINKS

```css id="jlwmz0"
.nav-links a {
    color: white;
    text-decoration: none;
}
```

---

# Hover

```css id="6u1m1i"
.nav-links a:hover {
    color: yellow;
}
```

---

# 📝 FORMULÁRIOS

# Inputs

```css id="5l4g1f"
input,
textarea {
    width: 100%;
    padding: 12px;

    border: 1px solid #ccc;

    border-radius: 8px;
}
```

---

# Foco

```css id="4h9e4v"
input:focus,
textarea:focus {
    border-color: green;
}
```

---

# BOTÃO

```css id="drb3r0"
button {
    background-color: green;
    color: white;

    border: none;

    padding: 12px;

    border-radius: 8px;

    cursor: pointer;
}
```

---

# Hover do botão

```css id="aj9ydq"
button:hover {
    background-color: darkgreen;
}
```

---

# 📊 TABELAS

# Estrutura básica

```css id="iq5nbg"
table {
    width: 100%;
    border-collapse: collapse;
}
```

---

# O que faz?

## `width: 100%`

Tabela ocupa toda largura.

---

## `border-collapse`

Junta as bordas.

---

# Cabeçalho

```css id="0c0f7p"
th {
    background-color: #2e7d32;
    color: white;
}
```

---

# Células

```css id="y5vb0e"
th,
td {
    padding: 15px;
    border: 1px solid #ddd;
    text-align: center;
}
```

---

# Zebra Effect

```css id="x03nwy"
tr:nth-child(even) {
    background-color: #f2f2f2;
}
```

---

# Hover na tabela

```css id="78cf7z"
tr:hover {
    background-color: #ddd;
}
```

---

# 📦 CARDS

```css id="s0r5j4"
.card {
    background: white;

    padding: 20px;

    border-radius: 12px;

    box-shadow: 0 4px 10px rgba(0,0,0,0.1);
}
```

---

# 📱 RESPONSIVIDADE

# Media Query

```css id="s25grh"
@media (max-width: 768px) {

}
```

---

# Significa

```txt id="r5clxh"
quando tela for menor que 768px
```

---

# Exemplo real

```css id="r4nqsk"
@media (max-width: 768px) {

    .navbar {
        flex-direction: column;
    }

}
```

---

# 🎞️ ANIMAÇÕES

# Transition

```css id="bjlwmj"
transition: 0.3s;
```

Cria animações suaves.

---

# Transform

```css id="yc7zic"
transform: scale(1.05);
```

Aumenta elemento.

---

# Hover moderno

```css id="42dnpq"
.card:hover {
    transform: scale(1.03);
}
```

---

# 🌈 CORES MAIS USADAS

```css id="qf8mwo"
background-color
color
border-color
```

---

# 📏 ESPAÇAMENTOS

## Margin

Espaço externo.

```css id="m5c5ja"
margin: 20px;
```

---

## Padding

Espaço interno.

```css id="j7jl6q"
padding: 20px;
```

---

# 🔥 Propriedades MAIS IMPORTANTES do CSS

| Propriedade     | Função                 |
| --------------- | ---------------------- |
| display         | tipo do layout         |
| flex            | ativa flexbox          |
| justify-content | alinhamento horizontal |
| align-items     | alinhamento vertical   |
| padding         | espaço interno         |
| margin          | espaço externo         |
| width           | largura                |
| height          | altura                 |
| background      | fundo                  |
| color           | cor do texto           |
| border          | borda                  |
| border-radius   | arredondar             |
| box-shadow      | sombra                 |
| transition      | animação               |
| transform       | efeitos                |
---
| Unidade | Uso             |
| ------- | --------------- |
| px      | detalhes fixos  |
| %       | responsividade  |
| vh      | altura da tela  |
| vw      | largura da tela |
| rem     | fontes modernas |
---
### 📏 Tabela Completa de Unidades CSS
| Unidade       | Nome            | Uso Principal      | Como Funciona                      | Exemplo                           | Quando Usar                            |
| ------------- | --------------- | ------------------ | ---------------------------------- | --------------------------------- | -------------------------------------- |
| `px`          | Pixel           | Tamanhos fixos     | Define um tamanho exato na tela    | `width: 200px;`                   | Bordas, ícones, detalhes pequenos      |
| `%`           | Porcentagem     | Responsividade     | Usa porcentagem do elemento pai    | `width: 50%;`                     | Containers, imagens, layouts flexíveis |
| `vh`          | View Height     | Altura da tela     | Baseado na altura visível da tela  | `height: 100vh;`                  | Hero sections, fullscreen              |
| `vw`          | View Width      | Largura da tela    | Baseado na largura visível da tela | `width: 100vw;`                   | Seções largas, banners                 |
| `rem`         | Root EM         | Fontes modernas    | Relativo ao HTML raiz              | `font-size: 2rem;`                | Fontes, padding, margin modernos       |
| `em`          | EM              | Tamanho relativo   | Relativo ao elemento pai           | `font-size: 2em;`                 | Componentes internos                   |
| `fr`          | Fraction        | CSS Grid           | Divide espaço disponível           | `grid-template-columns: 1fr 1fr;` | Layouts Grid                           |
| `auto`        | Automático      | Ajuste automático  | Navegador calcula tamanho          | `margin: auto;`                   | Centralização                          |
| `min-content` | Conteúdo mínimo | Layout inteligente | Menor tamanho possível             | `width: min-content;`             | Ajustes automáticos                    |
| `max-content` | Conteúdo máximo | Layout inteligente | Maior tamanho necessário           | `width: max-content;`             | Textos e containers                    |
| `cm`          | Centímetros     | Impressão          | Unidade física real                | `width: 5cm;`                     | PDFs e impressão                       |
| `mm`          | Milímetros      | Impressão          | Unidade física pequena             | `width: 10mm;`                    | Impressão                              |
| `in`          | Inches          | Impressão          | Polegadas                          | `width: 2in;`                     | Impressão                              |
| `pt`          | Point           | Fontes/impressão   | Muito usado em documentos          | `font-size: 12pt;`                | PDFs                                   |
| `pc`          | Pica            | Tipografia         | Unidade tipográfica                | `font-size: 1pc;`                 | Tipografia avançada                    |

---
### 📱 Tabela de Responsividade CSS
| Unidade       | Nome            | Uso Principal      | Como Funciona                      | Exemplo                           | Quando Usar                            |
| ------------- | --------------- | ------------------ | ---------------------------------- | --------------------------------- | -------------------------------------- |
| `px`          | Pixel           | Tamanhos fixos     | Define um tamanho exato na tela    | `width: 200px;`                   | Bordas, ícones, detalhes pequenos      |
| `%`           | Porcentagem     | Responsividade     | Usa porcentagem do elemento pai    | `width: 50%;`                     | Containers, imagens, layouts flexíveis |
| `vh`          | View Height     | Altura da tela     | Baseado na altura visível da tela  | `height: 100vh;`                  | Hero sections, fullscreen              |
| `vw`          | View Width      | Largura da tela    | Baseado na largura visível da tela | `width: 100vw;`                   | Seções largas, banners                 |
| `rem`         | Root EM         | Fontes modernas    | Relativo ao HTML raiz              | `font-size: 2rem;`                | Fontes, padding, margin modernos       |
| `em`          | EM              | Tamanho relativo   | Relativo ao elemento pai           | `font-size: 2em;`                 | Componentes internos                   |
| `fr`          | Fraction        | CSS Grid           | Divide espaço disponível           | `grid-template-columns: 1fr 1fr;` | Layouts Grid                           |
| `auto`        | Automático      | Ajuste automático  | Navegador calcula tamanho          | `margin: auto;`                   | Centralização                          |
| `min-content` | Conteúdo mínimo | Layout inteligente | Menor tamanho possível             | `width: min-content;`             | Ajustes automáticos                    |
| `max-content` | Conteúdo máximo | Layout inteligente | Maior tamanho necessário           | `width: max-content;`             | Textos e containers                    |
| `cm`          | Centímetros     | Impressão          | Unidade física real                | `width: 5cm;`                     | PDFs e impressão                       |
| `mm`          | Milímetros      | Impressão          | Unidade física pequena             | `width: 10mm;`                    | Impressão                              |
| `in`          | Inches          | Impressão          | Polegadas                          | `width: 2in;`                     | Impressão                              |
| `pt`          | Point           | Fontes/impressão   | Muito usado em documentos          | `font-size: 12pt;`                | PDFs                                   |
| `pc`          | Pica            | Tipografia         | Unidade tipográfica                | `font-size: 1pc;`                 | Tipografia avançada                    |
--- 
| Recurso                 | Função                               | Exemplo                             | Quando Usar        |
| ----------------------- | ------------------------------------ | ----------------------------------- | ------------------ |
| `@media`                | Cria regras para tamanhos de tela    | `@media (max-width: 768px)`         | Responsividade     |
| `max-width`             | Define largura máxima                | `max-width: 1200px;`                | Containers         |
| `min-width`             | Define largura mínima                | `min-width: 300px;`                 | Evitar quebra      |
| `width: 100%`           | Ocupa toda largura disponível        | `width: 100%;`                      | Inputs, imagens    |
| `height: auto`          | Altura automática                    | `height: auto;`                     | Imagens            |
| `flex-wrap`             | Quebra elementos para linha de baixo | `flex-wrap: wrap;`                  | Flexbox responsivo |
| `flex-direction`        | Muda direção do layout               | `flex-direction: column;`           | Mobile             |
| `grid-template-columns` | Controla colunas do Grid             | `1fr 1fr`                           | Layouts            |
| `gap`                   | Espaçamento automático               | `gap: 20px;`                        | Flex/Grid          |
| `overflow-x`            | Controla rolagem horizontal          | `overflow-x: auto;`                 | Tabelas            |
| `object-fit`            | Ajusta imagens                       | `object-fit: cover;`                | Cards/imagens      |
| `clamp()`               | Tamanho responsivo inteligente       | `font-size: clamp(1rem, 2vw, 3rem)` | Fontes modernas    |



### JavaScript

* DOM
* Eventos
* Manipulação de classes
* Interatividade

---

## 🚀 Próximos Passos

* Criar Landing Pages completas
* Adicionar animações
* Melhorar responsividade
* Aprender JavaScript moderno
* Evoluir para React.js
* Criar componentes reutilizáveis

---

## 🎯 Objetivo Final

Construir uma base sólida em desenvolvimento Front-End antes de entrar em frameworks como React, entendendo primeiro como tudo funciona “por baixo dos panos”.

---

## 👩‍💻 Desenvolvido por

Talita Cristina Alves Lobato

---
