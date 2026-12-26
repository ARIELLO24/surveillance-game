# SURVEILLANCE

Terror de vigilância em primeira pessoa, feito na Unreal Engine 5.9 com Blueprints.

Você cobre o turno da noite na Sala 01 da Estação Cota 9, um posto de retransmissão e arquivo de fitas que está oficialmente desativado. Não deveria haver ninguém no prédio.

![Sala de vigilância com monitores CRT, painel de energia e mapa das câmeras](capturas/sala-de-vigilancia.png)

## O jogo

O jogador fica sentado diante dos monitores, das 23:00 às 05:00. É preciso acompanhar cinco câmeras, comparar o relógio de cada uma com o do painel e decidir onde gastar uma energia que não se recupera.

- Uma noite completa, com cerca de 8 minutos
- Cinco câmeras e uma ameaça
- Três pistas opcionais, que continuam guardadas depois de uma derrota
- Legendas em todas as falas e opção para reduzir sustos sonoros

## Capturas

| Menu | Papel do turno |
|---|---|
| ![Menu inicial com as opções Jogar, Opções e Sair do jogo](capturas/menu.png) | ![Papel com as instruções do turno e os controles](capturas/papel-do-turno.png) |

![Tela de opções com volume, sensibilidade, eixo Y, sustos sonoros e tela cheia](capturas/opcoes.png)

Imagens tiradas do jogo empacotado para Windows.

## Como foi feito

- **Lógica:** só Blueprints, com classes separadas para turno, câmeras, monitores, ameaça, porta e save.
- **Dados:** números, falas e pistas da noite ficam em um Data Asset, separados da lógica.
- **Câmeras:** render targets de 512x384. O monitor principal atualiza com mais frequência; os pequenos se revezam, um por vez.
- **Desempenho:** pensado para notebook com vídeo integrado, com luz pré-calculada e Lumen, Nanite e sombras virtuais desligados.
- **Assets:** malhas, texturas e sons do cenário gerados por scripts em Python, com Blender e NumPy.

## Estado atual

A primeira noite está jogável, com menu, pausa e save. As vozes ainda são provisórias. Uma segunda noite está em estudo.

## Sobre este repositório

Aqui ficam só a apresentação e as capturas. O projeto da Unreal está em um repositório privado, e ainda não há versão para baixar.

© 2026 Ariel Lorenz. Todos os direitos reservados. Unreal Engine é uma marca da Epic Games, Inc.
