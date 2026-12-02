# Estado do projeto — Stepyssey

Criado em 2026-12-02 ao mover o jogo para este repositório próprio. Atualizar no fim de cada sessão.

## Origem e histórico
- Até 2026-12-02 o jogo vivia na pasta `passos-pelo-mundo/` do repositório público `D3m0iG/Ashenstride-privacy` (política de privacidade do Ashenstride). Esta é uma **cópia da pasta no commit `8e589e1`** (2026-12-02 15:04) dessa `main`, sem o histórico Git (a cópia foi feita a partir de um clone superficial).
- O repositório antigo **não foi alterado nem limpo**: continua a servir o jogo em GitHub Pages até o dono confirmar a mudança. Enquanto os dois coexistirem, qualquer alteração feita num não aparece no outro: **trabalhar só num deles** (a partir da confirmação do dono, neste).

## O que muda ao mover (a confirmar com o dono)
- Endereço do jogo: passa de `https://d3m0ig.github.io/Ashenstride-privacy/passos-pelo-mundo/` para `https://d3m0ig.github.io/Stepyssey/` **depois de ativar o GitHub Pages neste repositório** (Settings → Pages → Deploy from branch → `main`, pasta `/ (root)`). Pages ainda **não foi ativado**.
- Workflows `build-*.yml`: copiados com os caminhos ajustados (sem o prefixo `passos-pelo-mundo/`). **Não foram executados** neste repositório.
- Ligações antigas (por exemplo marcadores ou páginas da política de privacidade do Ashenstride que apontem para o jogo): não verificadas nem alteradas.
- `ESPEC-STEPYSSEY.md`: apenas os 3 caminhos das linhas 6–8 foram atualizados; o resto é o texto original.

## Estado do jogo (segundo `ESPEC-STEPYSSEY.md` e `PENDENTES.md`)
Protótipo funcional com mapa, passaporte, transportes, postais, souvenirs, expedições, loja em curso. Pendências e ideias guardadas: `PENDENTES.md`. A bateria `run.mjs` (Playwright) citada na ESPEC **não está neste repositório nem na pasta original**: não foi encontrada; contagens de verificações da ESPEC não foram reconfirmadas.

## Não verificado
Se o jogo abre corretamente a partir do novo endereço (caminhos relativos nos dados e ativos), se os 17 workflows correm sem alterações, e a atribuição de licenças completa.
