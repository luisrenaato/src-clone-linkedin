# 💼 Clone do LinkedIn

Recriação da interface do LinkedIn em React, feita como projeto de estudo de front-end: feed de publicações, rede de conexões, busca e perfis, com dados de exemplo e estado salvo no navegador.

![React](https://img.shields.io/badge/React--61DAFB?style=flat&logo=react&logoColor=black) ![JavaScript](https://img.shields.io/badge/JavaScript--F7DF1E?style=flat&logo=javascript&logoColor=black) ![CSS3](https://img.shields.io/badge/CSS3--1572B6?style=flat&logo=css3&logoColor=white)

## 📋 Sobre

Este projeto recria as telas principais do LinkedIn como um estudo de componentização em React. A interface é montada com componentes reutilizáveis (cartões, avatares, ícones, barra de navegação), o estado global fica em um contexto próprio e os dados são fictícios, carregados de uma base de exemplo (`data/seed.js`) — não há servidor nem conta real.


---

## ✨ O que tem

| Parte | O que inclui |
|---|---|
| Páginas | Login, página inicial (feed), rede de conexões, busca, página do post e uma página "em breve" |
| Feed | Compositor de publicações (inclusive em modal), cartões de post e comentários |
| Rede | Lista de pessoas com botão de conectar |
| Barras laterais | Cartão de perfil, sugestões de conexão, notícias e hashtags |
| Estado | Contexto de dados próprio, hooks de armazenamento local e de fechamento ao clicar fora |


---

## 🗂️ Estrutura do repositório

| Caminho | O que é |
|---|---|
| `src/` | O projeto atual: `App.jsx`, `main.jsx`, páginas, componentes, contexto, hooks e dados |
| `src/components/` | Componentes separados por área: feed, layout, network, sidebar e ui |
| `src/pages/` | As páginas da aplicação (login, home, rede, busca, post e em breve) |
| `src/context/` | Contexto global de dados e o provedor de estado |
| `src/data/seed.js` | Dados fictícios que alimentam a interface |
| `src/hooks/` | Hooks próprios (armazenamento local, rota, fechar ao clicar fora) |
| `src-backup/` | Cópia de segurança de uma versão anterior do mesmo projeto, guardada junto no repositório |


---

## 🛠️ Tecnologias

| Tecnologia | Uso |
|---|---|
| <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/react/react-original.svg" width="18"> React (JSX) | Componentes e telas da interface |
| <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/javascript/javascript-original.svg" width="18"> JavaScript | Estado, contexto e hooks |
| <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/css3/css3-original.svg" width="18"> CSS | Estilos dos componentes e das páginas |


---

## 🚀 Como executar

O repositório guarda o código-fonte em `src/`, mas não inclui o `package.json` nem a configuração de build. Para rodar, crie um projeto React (por exemplo, com Vite), copie a pasta `src/` para dentro dele e execute o servidor de desenvolvimento (`npm run dev`).


---

## 📌 Status

Projeto de estudo, com a interface principal montada. A pasta `src-backup/` é uma cópia antiga mantida como segurança.
