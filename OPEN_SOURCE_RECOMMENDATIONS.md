# Recomendações open source — Stepyssey

Data: 2026-12-04 · Estado: propostas para avaliação, não aprovadas para implementação.

Este documento é um backlog de opções, não uma alteração ao roadmap aprovado nem uma autorização para instalar, substituir sistemas, lançar builds, executar testes completos ou incorrer em custos. Antes de trabalhar, confirmar o estado atual do código e as regras do projeto. As licenças abaixo são indicativas da pesquisa preliminar: confirmar a licença da versão/commit escolhido e de todas as dependências, dados e assets antes de integrar.

Manter o protótipo, a economia, os percursos, os passos, os saves e a identidade gráfica. Priorizar a partilha de postais já prevista; mudanças no motor de mapa só após medição.

| Projeto público | Licença indicativa | Prioridade |
|---|---|---|
| [html-to-image](https://github.com/bubkoo/html-to-image) | MIT | Muito alta |
| [MapLibre GL JS](https://github.com/maplibre/maplibre-gl-js) | BSD-3-Clause | Alta |
| [PMTiles](https://github.com/protomaps/PMTiles) | BSD-3-Clause | Alta |
| [Planetiler](https://github.com/onthegomap/planetiler) | Apache-2.0 | Média |
| [Android Health Samples](https://github.com/android/health-samples) | Apache-2.0 (exemplos; confirmar) | Alta na fase Android |

### ST-OS-01 — Partilha
Avaliar html-to-image ou a exportação Canvas já existente para partilhar postais, passaporte, conquistas e cartão de viajante como PNG, sem backend nem dados pessoais por omissão. Aceitação: fontes/imagens corretas, proporções, atribuições visíveis quando exigidas, funcionamento Android/WebView, comportamento seguro com CORS, alternativa de exportação local. Não introduzir amigos/envio entre contas antes da fase aprovada.

### ST-OS-02 — Mapas
Prototipar MapLibre + PMTiles em ambiente isolado; Planetiler é opção de geração de tiles. Comparar com o mapa atual: FPS, tempo inicial, memória, tamanho, downloads, zoom, baixo desempenho e offline. Preservar grafo de transportes, IDs e progresso; tiles visuais não substituem o motor de rotas. Avaliar WebGL, dispositivos modestos, HTTP Range/CORS, cache e eventuais custos de alojamento; PMTiles remoto não garante offline. Confirmar ODbL e atribuição OpenStreetMap, além das licenças de fotos e outros dados. Aceitação: vantagem medida, sem regressões de navegação ou custos não aprovados; não migrar sem decisão.

### ST-OS-03 — Android/Health Connect
Usar exemplos oficiais como referência na futura app Android; avaliar permissões mínimas, indisponibilidade, histórico, duplicação sensor/Health Connect e recuperação. Aceitação: passos sem perda ou dupla contagem, testes em vários dispositivos e fallback claro. Não exigir GPS.

## Protocolo de avaliação e aceitação
1. Ler regras, roadmap e handoff; verificar branch, código real, tarefas concorrentes e se a funcionalidade já existe.
2. Comparar com a implementação atual; confirmar manutenção, licença, compatibilidade, vulnerabilidades, scripts, permissões e custos. Não executar código externo não revisto.
3. Propor a opção mínima com benefício verificável, plano de testes e reversão; obter aprovação do proprietário para a implementação quando exigida.
4. Se aprovada, testar isoladamente, fixar versão/commit, preservar dados e funcionalidades, registar origem, licença, atribuição e dependências. Atualizar decisões, estado e handoff.
5. Se o ganho não justificar o risco ou a dependência, manter a solução existente.

Entrega deste documento: apenas documentação. Nenhuma dependência instalada, nenhum teste de integração executado, nenhuma alteração de código ou de dados.
