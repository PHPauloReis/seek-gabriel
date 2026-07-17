# AGENTS.md

## Visão geral

Este projeto é uma página única (`index.html`) para o jogo **Pra onde foi Gabriel Tito?**. A interface usa React 18, ReactDOM, Babel e Tailwind CSS carregados por CDN; não há processo de build, gerenciador de pacotes ou servidor obrigatório.

Mantenha o `README.md` atualizado com as regras de jogo, instruções de execução e publicação.

## Convenções de implementação

- Mantenha HTML, estilos Tailwind e lógica React no `index.html`.
- Não introduza dependências, arquivos de build ou persistência no navegador sem solicitação explícita.
- Preserve o idioma da interface em português brasileiro.
- O círculo central do painel de investigação usa `gabriel.png` como imagem do suspeito; não exiba nele a bandeira nem textos de status.
- Use componentes React pequenos quando a interface ou o fluxo ficar mais complexo; mantenha dados estáticos do jogo próximos ao início do script.
- Para escolhas aleatórias, gere-as apenas ao iniciar ou trocar uma etapa. Não embaralhe dados diretamente durante a renderização.
- Os informantes devem ser criados a partir de listas de nomes, sobrenomes e funções, com nome completo e iniciais aleatórios para o avatar.
- Visitas repetidas não devem alterar tempo, carteira ou duplicar pistas.

## Regras do jogo

- Cada cidade apresenta quatro locais de investigação, dos quais exatamente três possuem informantes.
- Em etapas normais, as pistas dos informantes devem descrever a próxima cidade/país da sequência sorteada, nunca a cidade atual. Na cidade final, use mensagens de proximidade que indiquem que Gabriel Tito está perto.
- Duas visitas com informantes na mesma etapa nunca podem registrar a mesma pista.
- A partida começa no Brasil com carteira de R$ 25.000,00. Uma primeira visita a um local da cidade custa R$ 100,00 e consome duas horas; visitas repetidas não cobram novamente.
- O aeroporto oferece três destinos; apenas um deve avançar o roteiro.
- Cada rota aérea deve exibir duração e tarifa. Use as faixas: até 4h = R$ 1.000,00; até 5h = R$ 1.500,00; até 6h = R$ 2.500,00; acima de 6h = R$ 4.000,00.
- Como os pares de cidades agora são sorteados, calcule uma estimativa determinística de duração em horas inteiras para cada par de rota. Exiba somente horas completas, como `3h` ou `6h`.
- As transições de visitas e voos devem animar a carteira diminuindo até o custo da ação; o horário local ainda é atualizado ao fim, mas não é o elemento animado.
- Rotas falsas levam o jogador para uma cidade de desvio. Nela, todos os locais devem mostrar apenas “Nenhuma informação útil” e não registrar pistas.
- Não revele por aviso, título ou mensagem que uma rota foi incorreta; a cidade de desvio deve ser apresentada como uma chegada normal.
- Não exiba uma confirmação de chegada após uma rota correta; a mudança de cidade deve acontecer sem indicar que o jogador acertou.
- Em qualquer aeroporto, inclusive em cidades de desvio, mantenha a mensagem: “Três rotas estão disponíveis. Apenas uma segue o verdadeiro caminho de Gabriel Tito.”
- No aeroporto de uma cidade de desvio, ofereça três voos: um para a cidade anterior e dois para destinos errados. O retorno é uma decisão do jogador, nunca automático.
- O custo de uma rota falsa inclui o voo de ida; o voo de volta só consome tempo e tarifa caso o jogador o escolha.
- Se a carteira chegar a R$ 0,00 ou ficar negativa, interrompa a partida e exiba um modal de busca fracassada com a opção de reiniciar.
- A cidade final exige pelo menos duas pistas antes de permitir a captura.
- No modal de caso encerrado, mostre apenas a carteira; não exiba erros ou horário final.
- A partida começa sempre em Salvador, Brasil, que conta como o primeiro país correto. Sorteie mais 5 cidades do catálogo mundial; a 6ª cidade correta é o destino final de Gabriel Tito.
- Cada aeroporto oferece como rota correta a próxima cidade da sequência sorteada e duas cidades erradas selecionadas aleatoriamente.
- O reinício precisa restaurar o estado inicial e sortear uma nova sequência de cidades.

## Qualidade e acessibilidade

- Mantenha foco visível em controles interativos e textos alternativos/`aria-label` quando o botão não tiver um rótulo textual claro.
- Em telas menores que `sm`, evite alturas mínimas fixas no painel de investigação e compacte a imagem central para não criar espaço vazio antes das ações.
- Modais devem usar `role="dialog"`, `aria-modal="true"` e ter um mecanismo claro de fechamento, quando aplicável.
- Teste manualmente o fluxo: visitar locais, escolher rota correta e incorreta, animação de viagem, captura e reinício.
- Ao testar uma rota incorreta, confirme a sequência completa: ida com redução animada da carteira, chegada normal à cidade de desvio sem pistas, escolha manual do retorno e retomada da cidade original.

## Deploy

- O workflow `.github/workflows/deploy-pages.yml` publica o site estático no GitHub Pages após pushes para `main` ou `master`, e também pode ser executado manualmente.
- No repositório do GitHub, configure **Settings → Pages → Build and deployment → Source** como **GitHub Actions** antes do primeiro deploy.
