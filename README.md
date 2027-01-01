# Editar vídeos narrados com HyperFrames

Uma skill em português para levar vídeos narrados (sem rosto, documentais ou com apresentador) e Shorts da primeira pergunta ao MP4. Você pode entrar com uma ideia, uma narração ou um projeto em andamento. A skill organiza o roteiro, o corte, o motion e o som, e orienta a revisão no HyperFrames ou no DaVinci Resolve.

**[Baixe o guia em PDF](guia-canal-dark.pdf)** · **[Abra a skill](.agents/skills/editar-canal-dark/SKILL.md)** · **[Veja a demonstração de 12 segundos](exemplo-dois-cafes.mp4)**

O fluxo mantém a composição editável e o MP4 final; escolha 16:9 para vídeos completos ou 9:16 para Shorts/Reels. O mapa de motion, as margens seguras, a revisão pós-corte da voz e o gate técnico orientam a entrega sem sacrificar a narrativa.

## Comece pelo primeiro vídeo

1. No GitHub, use **Code → Download ZIP** e extraia a pasta, ou clone o repositório pelo Git.
2. Abra a pasta extraída no Codex e use o pedido abaixo. A skill fica em `.agents/skills/editar-canal-dark/`. Para usá-la em outro projeto, copie a pasta inteira para `.agents/skills/` na raiz desse projeto e abra uma nova conversa nele.
3. Guarde narração, imagens e resultados em uma pasta do episódio. Descreva o que você já tem e a etapa que quer concluir.

```text
Use $editar-canal-dark. Quero criar um vídeo sem aparecer para quem faz
compras de mercado. Compare um café de 500 g por R$ 20 com outro de
400 g por R$ 18. Use preços fictícios. Comece com uma escolha, mostre a
conta por 100 g e feche retomando a decisão de compra. Entregue primeiro
o roteiro e o mapa de motion. Vou gravar a voz depois.
```

Depois da gravação, experimente: “Retome o episódio com a minha narração. Ajuste o corte, prepare o protótipo no HyperFrames e monte a versão final com créditos.” O [guia de execução](.agents/skills/editar-canal-dark/references/execucao.md) mostra como abrir o exemplo, renderizar e verificar o MP4. O [HTML do exemplo](.agents/skills/editar-canal-dark/assets/dois-cafes/index.html) é editável.

## O que você leva para a montagem

| Começo | Meio | Fim |
| --- | --- | --- |
| Dúvida de busca, promessa, roteiro, narração e corte | Mapa visual por frase, assets com origem, protótipo e composições editáveis | Mix, revisão em celular, MP4 conferido, projeto e créditos |

## Créditos e licença

A skill de edição e a demonstração dos dois cafés são criações originais de **Guilherme Molina** (`MolinaGG`) para o canal **Onde o Capital encontra o Código**. Consulte a [licença MIT](LICENSE).

O [HyperFrames](https://github.com/heygen-com/hyperframes) é um projeto independente com licença Apache-2.0. Esta skill referencia a CLI 0.9.104. A demonstração usa formas e movimento autorais em HTML e CSS, sem dependências visuais externas. Os preços são fictícios.
