# AGENTS.md — Stepyssey

Fonte partilhada de instruções para qualquer agente (Claude, Codex, Gemini, ChatGPT). Regras globais do dono: repositório privado `D3m0iG/global-rules` (`GLOBAL_RULES.md`); estas regras do projeto complementam-nas e prevalecem em caso de conflito.

## Antes de trabalhar
1. Ler `docs/PROJECT_STATE.md`, `ESPEC-STEPYSSEY.md` (especificação e decisões do dono, referência para quem implementa) e `PENDENTES.md`.
2. Confirmar no código real (`git log`, `index.html`, `data/`). Uma funcionalidade só é pedida ao agente quando o dono diz; ideias guardadas em `PENDENTES.md` não se implementam sem ordem.

## O que é
Jogo móvel de exploração do mundo movido pelos passos reais (protótipo HTML/JS em GitHub Pages; futura app Android). Projeto separado do Ashenstride. Sem combate, equipamento, energia, crafting ou atributos de RPG. Não depende do GPS real do jogador.

## Decisões do dono a respeitar (fonte: `ESPEC-STEPYSSEY.md`)
- Nome **Stepyssey**; moeda **Atlas Coins** (AC), duas palavras; lançamento só em inglês (o protótipo mantém PT-PT e EN).
- Passaporte: 193 membros da ONU + Vaticano + Palestina (195). Medalhas por país: bronze, prata, ouro, diamante.
- Escala de passos variável por fases (ver ESPEC, secção 2).
- Dados geográficos: cumprir sempre licenças e atribuições (`data/ATRIBUICAO.txt`); minimizar custos recorrentes de API/servidor.
- **Toda a arte do jogo é gerada no ChatGPT, através do Chrome do dono** (não desenhada em código nem no PixelLab). Fallbacks em código só quando o dono o autorizar.
- Amigos na app e envio de postais ficam para depois da Play Store.

## Dados e pipelines
- `data/` e `tools/` geram-se por workflows manuais (`.github/workflows/build-*.yml`, só `workflow_dispatch`, sem segredos). Esses workflows fazem commit e push dos dados para `main`: não correr dois em simultâneo sobre os mesmos ficheiros (`concurrency` por pipeline).
- Ficheiros de dados grandes: limite do GitHub 100 MB por ficheiro; os workflows verificam o tamanho.
- Antes de uma publicação na Play Store: verificar à mão as licenças das fotos dos postais (a licença vem de um campo automático da Commons e pode estar errada em casos pontuais).

## Git
Branches `feature/…`, `fix/…`, `docs/…`; PR para integrar; commits pequenos. Sem force push nem apagar branches sem autorização do dono. O dono costuma autorizar trabalho direto no protótipo; na dúvida, perguntar.

## Fim de uma sessão
Atualizar `docs/PROJECT_STATE.md` e `PENDENTES.md`; seguir o relatório de entrega das regras globais.
