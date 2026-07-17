# Pra onde foi Gabriel Tito?

Um jogo de investigação inspirado em perseguições internacionais: siga as pistas, visite locais, escolha voos e encontre Gabriel Tito antes que a carteira acabe.

## Como jogar

- A investigação começa em Salvador, Brasil, com R$ 25.000,00.
- Cada partida sorteia cinco cidades adicionais. Gabriel Tito está na sexta cidade correta visitada.
- Em cada aeroporto há três opções de voo; apenas uma continua a trilha correta.
- Visitar um local novo consome duas horas e custa R$ 100,00. Três dos quatro locais disponíveis têm informantes.
- As pistas indicam a próxima cidade da sequência. No destino final, elas mostram que Gabriel está próximo.
- Destinos errados levam a uma cidade de desvio sem pistas. O jogador precisa escolher manualmente um voo de retorno no aeroporto.
- Se a carteira chegar a zero, a busca termina.

## Executar localmente

O projeto não exige instalação de dependências ou processo de build.

Abra `index.html` em um navegador moderno. A aplicação usa React, ReactDOM, Babel e Tailwind CSS carregados por CDN.

## Estrutura

- `index.html`: interface, dados do jogo e toda a lógica React.
- `gabriel.png`: retrato exibido no centro do painel de investigação.
- `.github/workflows/deploy-pages.yml`: publicação automática no GitHub Pages.

## Publicação no GitHub Pages

O workflow é executado ao enviar alterações para as branches `main` ou `master`, ou manualmente pela aba **Actions**.

Antes do primeiro deploy, configure o repositório em **Settings → Pages → Build and deployment → Source → GitHub Actions**.
