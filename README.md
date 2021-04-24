# Podcastr

> Site para ouvir podcasts, com player, lista de episódios e página de cada um.

| | |
|---|---|
| **Origem** | Curso: Next Level Week 5, da Rocketseat (trilha de ReactJS) |
| **Situação** | Concluído (2021); fora do ar |
| **Tecnologias** | TypeScript · React 17 · Next.js 10 · Sass · Axios |
| **Dados** | [rocketseat-podcastr-api](https://github.com/iProHugoo/rocketseat-podcastr-api) |

<img src="docs/print.jpg" alt="Página inicial" width="760">

*Página inicial.*

## Sobre o projeto

O Podcastr é um site para ouvir podcasts. A página inicial destaca os dois últimos lançamentos e lista os outros episódios. Cada episódio tem a própria página, com a descrição, e o player fica sempre ao lado: **o áudio continua tocando enquanto a pessoa navega**.

Foi feito na Next Level Week, um evento de cinco dias da Rocketseat, para aprender React com Next.js e TypeScript.

## Funcionalidades

- Últimos lançamentos em destaque e lista com todos os episódios.
- Página própria para cada episódio.
- Player com tocar, pausar, próximo, anterior, repetir e ordem aleatória.
- Barra de tempo: arraste para ir a qualquer parte do áudio.
- Ao terminar um episódio, o seguinte começa sozinho.

## Tecnologias

| Tecnologia | Para que serve aqui |
|---|---|
| React 17 | Componentes da tela |
| Next.js 10 | Páginas, rotas e geração antecipada do HTML |
| TypeScript | Tipos, para achar erros antes de rodar |
| Sass (CSS Modules) | Aparência de cada componente, sem misturar estilos |
| Context API | Guarda o que está tocando, para todas as telas usarem |
| rc-slider | Barra de tempo |
| Axios | Busca os episódios |
| JSON Server | API de exemplo a partir de um arquivo JSON |

## Como funciona

```mermaid
flowchart LR
    A[(db.json)] --> B[JSON Server<br>porta 3333]
    B --> C[Next.js<br>gera as páginas]
    C --> D[Página inicial]
    C --> E[Página do episódio]
    D & E --> F[PlayerContext]
    F --> G[Player]
```

- **Páginas prontas antes do acesso:** o Next.js gera o HTML e o guarda. A página inicial é refeita no máximo a cada 8 horas e a de cada episódio, a cada 24 horas.
- **Páginas sob demanda:** só os dois episódios mais recentes são gerados na publicação. Os outros são gerados no primeiro acesso.
- **Player único:** o `PlayerContext` guarda a lista, o episódio atual e os botões ligados. Por ficar fora das páginas, trocar de tela não interrompe o áudio.

## Estrutura de pastas

```
podcastrnext/            o projeto
  src/pages/             página inicial e página do episódio
  src/components/        Header e Player
  src/contexts/          PlayerContext, o estado do player
  src/services/api.ts    endereço da API
  src/utils/             conversão da duração para hh:mm:ss
  db.json                episódios de exemplo
podcastr/                primeiros testes com React, do começo do curso
```

## Como rodar

**Precisa de:** Node.js.

```bash
cd podcastrnext
npm install
npm run server   # episódios, em http://localhost:3333
npm run dev      # em outro terminal: o site, em http://localhost:3000
```

Para usar outra API, defina a variável `API_URL` com o endereço dela.

O Next.js 10 é de 2021. Se aparecer `ERR_OSSL_EVP_UNSUPPORTED` num Node.js mais novo, rode antes `export NODE_OPTIONS=--openssl-legacy-provider`.

## O que vi no curso

<details>
<summary>Conteúdo por aula</summary>

### Primeiro Dia - React e Next.js

- Apresentação do projeto
- Ambiente de desenvolvimento
- Fluxo de uma API
- Iniciando com React
- Conceitos do React (Componente, Estado e Propriedade)
- SEO com React
- Iniciando com Next.js (Server Side Rendering e Static Site Generation)
- Criando projeto com Next.js

### Segundo Dia - Consumo de API

- Porque TypeScript?
- Criando estilos globais
- Componente: Header
- Componente: Player
- Configurando API em JSON
- Consumindo API na home
- SPA vs SSR vs SSG
- Gerando home de forma estática
- Criando a build do projeto
- Executando a build

### Terceiro Dia - Páginas do App

- Página: Home
- Roteamento no Next.js
- Página: Episódio
- Páginas estáticas e dinâmicas

### Quarto Dia - Contexto e Áudio

- Entendendo a Context API
- Criando contexto do Player
- Dando play nos episódios
- Exibindo informações no player
- Adicionando
- Usando Refs no React
- Ouvindo evento de play e pause

### Quinto Dia - Controlando Player

- Controles de próximo e anterior
- Controle de loop
- Controle de shuffle
- Controle do tempo atual
- Controle pelo slider

</details>

## Autor

Hugo Coelho · [GitHub](https://github.com/iProHugoo)
