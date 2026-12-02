# Agência Criativa Web

Landing page responsiva desenvolvida como projeto de estudo
do curso Full Stack JavaScript da EBAC.

O projeto foi refatorado utilizando Sass (SCSS), com o objetivo
de melhorar a organização, reutilização, manutenção e
escalabilidade dos estilos.

## Tecnologias

- HTML5
- CSS3
- Sass (SCSS)
- Flexbox
- CSS Grid
- Media Queries
- Metodologia BEM
- Node.js
- npm
- Git e GitHub

## Funcionalidades

- Layout responsivo
- Menu de navegação
- Banner principal
- Seção Sobre
- Serviços
- Depoimentos
- Formulário de contato (interface visual)

## Conceitos de Sass aplicados

- Modularização com partials
- Variáveis para cores, fontes e espaçamentos
- Mixins reutilizáveis
- Nesting (aninhamento de seletores)
- Operadores matemáticos
- Breakpoints para responsividade
- Importação de módulos com @use
- Reutilização de estilos

## Estrutura do projeto

```text
Agencia-criativa/
├── assets/
├── css/
│   ├── estilos.css
│   └── estilos.css.map
├── scss/
│   ├── _base.scss
│   ├── _variaveis.scss
│   ├── _mixins.scss
│   ├── _layout.scss
│   ├── _componentes.scss
│   └── estilos.scss
├── .gitignore
├── eslint.config.mjs
├── index.html
├── package.json
├── package-lock.json
└── README.MD
```

## Responsividade

O projeto foi desenvolvido para se adaptar a diferentes
tamanhos de tela:

- Desktop: acima de 1024px
- Tablet: de 601px até 1024px
- Smartphone: até 600px

## Como executar o projeto

É necessário possuir o Node.js e o Git instalados.

Clone o repositório:

```bash
git clone https://github.com/hildeki/Agencia-criativa.git
```

Acesse a pasta do projeto:

```bash
cd Agencia-criativa
```

Instale as dependências:

```bash
npm install
```

Compile os arquivos Sass:

```bash
npm run sass
```

Para compilar automaticamente durante o desenvolvimento:

```bash
npm run sass:watch
```

Abra o arquivo index.html no navegador ou utilize
uma extensão como Live Server no VS Code.

## Autor

Hideki