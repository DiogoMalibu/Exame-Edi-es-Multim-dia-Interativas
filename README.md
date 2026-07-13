# 🎬 Catálogo de Filmes

Este projeto foi desenvolvido no âmbito do exercício **"Desenvolvimento web com filtros e carga assíncrona em JSON"**.

## O que é

Uma página web que apresenta um catálogo com 250 filmes, carregados a partir de um ficheiro JSON local (`movies-250.json`). O utilizador pode:

- **Pesquisar por ano** — introduzir um ano e ver apenas os filmes lançados nesse ano.
- **Filtrar por género** — escolher um género (Ação, Drama, Comédia, Sci-Fi, etc.) num menu dropdown e ver só os filmes desse género.
- Combinar os dois filtros ao mesmo tempo.

Cada filme aparece num cartão com título, ano, género, realizador, atores, sinopse, póster e a pontuação no IMDb.

## Como foi feito

- Os dados são carregados de forma **assíncrona**, com `fetch` e `async/await`.
- Tudo é feito em **HTML, CSS e JavaScript puro** (sem frameworks).
- Os cartões dos filmes são gerados dinamicamente com JavaScript a partir dos dados do JSON.

## Como testar

Como a página usa `fetch` para ler o ficheiro JSON, não funciona ao abrir o `index.html` diretamente com duplo-clique — é preciso que seja servida por um servidor (por isso está publicada online com o GitHub Pages).

🔗 **Ver a página online: https://diogomalibu.github.io/Exame-Edi-es-Multim-dia-Interativas
