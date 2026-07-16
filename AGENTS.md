# AGENTS.md

## Visão geral

Este projeto é uma página única (`index.html`) para o jogo **Pra onde foi Gabriel Tito?**. A interface usa React 18, ReactDOM, Babel e Tailwind CSS carregados por CDN; não há processo de build, gerenciador de pacotes ou servidor obrigatório.

## Convenções de implementação

- Mantenha HTML, estilos Tailwind e lógica React no `index.html`.
- Não introduza dependências, arquivos de build ou persistência no navegador sem solicitação explícita.
- Preserve o idioma da interface em português brasileiro.
- Use componentes React pequenos quando a interface ou o fluxo ficar mais complexo; mantenha dados estáticos do jogo próximos ao início do script.
- Para escolhas aleatórias, gere-as apenas ao iniciar ou trocar uma etapa. Não embaralhe dados diretamente durante a renderização.
- Visitas repetidas não devem alterar tempo, pontuação ou duplicar pistas.

## Regras do jogo

- Cada cidade apresenta quatro locais de investigação, dos quais exatamente três possuem informantes.
- O aeroporto oferece três destinos; apenas um deve avançar o roteiro.
- Rotas falsas retornam à cidade atual e aplicam penalidade de tempo e pontuação.
- A cidade final exige pelo menos duas pistas antes de permitir a captura.
- O reinício precisa restaurar o estado inicial e sortear uma nova partida.

## Qualidade e acessibilidade

- Mantenha foco visível em controles interativos e textos alternativos/`aria-label` quando o botão não tiver um rótulo textual claro.
- Modais devem usar `role="dialog"`, `aria-modal="true"` e ter um mecanismo claro de fechamento, quando aplicável.
- Teste manualmente o fluxo: visitar locais, escolher rota correta e incorreta, animação de viagem, captura e reinício.
