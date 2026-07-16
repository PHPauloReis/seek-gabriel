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
- A partida começa no Brasil com carteira de R$ 20.000,00. Uma primeira visita a um local da cidade custa R$ 100,00 e consome duas horas; visitas repetidas não cobram novamente.
- O aeroporto oferece três destinos; apenas um deve avançar o roteiro.
- Cada rota aérea deve exibir duração e tarifa. Use as faixas: até 4h = R$ 1.000,00; até 5h = R$ 1.500,00; até 6h = R$ 2.500,00; acima de 6h = R$ 4.000,00.
- Mantenha as durações aéreas próximas a itinerários comerciais típicos; para rotas sem voo direto, use um tempo plausível que inclua uma conexão comercial.
- Para a experiência de jogo, registre cada duração aérea como metade do tempo comercial de referência e arredonde para a hora inteira mais próxima. Exiba somente horas completas, como `3h` ou `6h`.
- As transições de visitas e voos devem animar a carteira diminuindo até o custo da ação; o horário local ainda é atualizado ao fim, mas não é o elemento animado.
- Rotas falsas exibem primeiro o aviso de insucesso. Ao continuar, o jogo deve animar a carteira durante o voo de retorno e mostrar `Retornando para [cidade de origem]` antes de liberar a investigação novamente.
- O custo de uma rota falsa inclui tempo e tarifa dos dois trajetos aéreos.
- Se a carteira chegar a R$ 0,00 ou ficar negativa, interrompa a partida e exiba um modal de busca fracassada com a opção de reiniciar.
- A cidade final exige pelo menos duas pistas antes de permitir a captura.
- O roteiro atual é: Brasil → México → Sudão → Romênia → Dinamarca → Irlanda (destino final).
- O reinício precisa restaurar o estado inicial e sortear uma nova partida.

## Qualidade e acessibilidade

- Mantenha foco visível em controles interativos e textos alternativos/`aria-label` quando o botão não tiver um rótulo textual claro.
- Modais devem usar `role="dialog"`, `aria-modal="true"` e ter um mecanismo claro de fechamento, quando aplicável.
- Teste manualmente o fluxo: visitar locais, escolher rota correta e incorreta, animação de viagem, captura e reinício.
- Ao testar uma rota incorreta, confirme a sequência completa: ida com redução animada da carteira, aviso de pista falsa, retorno animado e retomada da cidade original.
