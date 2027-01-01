---
name: editar-canal-dark
description: Use quando o usuário quiser criar, retomar ou revisar vídeos narrados, documentais, com apresentador, Shorts ou Reels; preparar roteiro, cortes, legendas e motion no HyperFrames ou finalizar a montagem no DaVinci Resolve.
---

# Editar vídeos narrados e Shorts

Skill autoral de Guilherme Molina (MolinaGG), criada para o canal Onde o Capital encontra o Código.

Trabalhe na pasta do episódio indicada pela pessoa. Identifique a entrega desta vez (por exemplo, roteiro, protótipo ou filme completo). Se já houver um projeto, leia o briefing, o estado e a última revisão antes de mexer na timeline. Preserve originais, crie versões para as entregas e respeite o formato escolhido. Em Windows, prefira o aplicativo desktop do HyperFrames para prévia e o DaVinci Resolve para a montagem quando disponível. Para um fluxo só com HyperFrames, finalize em MP4 pela CLI.

## Perfil da entrega e contrato visual

Escolha o perfil antes de montar; não transforme automaticamente todo vídeo em canal dark:
- **Vídeo completo 16:9:** narração documental, talking-head ou híbrido, 1920 × 1080 como ponto de partida. O apresentador em tela inteira continua sendo a referência quando o briefing pede rosto.
- **Short/Reel 9:16:** 1080 × 1920, trecho autônomo com ação ou pergunta legível nos primeiros 1–3 s; prova/desfecho dentro do próprio corte. Preserve o enquadramento do protagonista, sem simplesmente recortar o vídeo horizontal. Para um Reel autoral com cena 3D, consulte o [fluxo complementar](https://github.com/MolinaGG/reels-com-ia/blob/main/padrao-reels.md).
- Preserve a cadência de fps da fonte quando houver motivo (por exemplo, ação em pista). Para composição original, 30 fps é o padrão inicial; confirme com o briefing.
- Em lote, um vídeo completo + cinco Shorts por semana é um ponto de partida de produção, não obrigação nem promessa de audiência. Escolha cortes distintos, com promessa e desfecho próprios. Use dados reais de retenção por abertura e compare vídeos do mesmo formato antes de ajustar a próxima pauta.

Padrão de montagem: narrativa primeiro, edição depois. Use material autorizado do usuário prioritariamente; B-roll e imagens geradas precisam corresponder ao assunto, manter proporções, iluminação e continuidade. Identifique simulações e ilustrações quando possam parecer registros reais. Código, números, interfaces e comparações devem ser verificáveis e legíveis. Favoreça uma composição visual coerente, gestos e transições motivados pela fala; variar o quadro a cada 2–3 s é hipótese de ritmo, não regra quando o espectador precisa ler. Anime com aceleração/desaceleração; determine direção e use motion blur somente enquanto o elemento/câmera realmente se move. Sem shake aleatório, deformações humanas e transições que encubram informação ou distorçam o contexto. Não descarte o original nem busque mídia protegida.

## Começo · a pergunta e a voz

1. **Briefing.** Registre público, dúvida nas palavras do espectador, promessa, duração e restrições. Desenhe o último quadro antes de escrever o primeiro. Qual resposta a pessoa precisa conseguir dar quando o vídeo acabar?
2. **Roteiro.** Abra com uma decisão, um som ou uma imagem relacionada à dúvida. No meio, demonstre a resposta com evidência, exemplo ou ação. Volte à decisão inicial no final e mostre o que mudou. Separe fala limpa de notas para o editor. Identifique simulações e fontes nas cenas em que forem necessárias.
3. **Preparar e cortar.** Inventarie a narração e os arquivos recebidos. Meça duração, frequência de áudio e fps. Se houver voz gravada, transcreva e alinhe as palavras ou marque as frases à mão em uma cópia de trabalho. Prefira a tomada completa e inteligível. Preserve a pausa para a resposta. Salve os intervalos escolhidos e a versão do corte. Se houver só roteiro, marque os tempos como estimados. Para um filme narrado, combine a origem da voz quando ainda faltar.

## Meio · montar a explicação

4. **Mapa de motion.** Para cada virada, anote frase-gatilho, entrada/ápice/saída, informação que o olho deve encontrar, posição da câmera virtual, som e alternativa simples. A narração monta o relógio do episódio. Use o contrato de mapa abaixo (tempos reais quando houver gravação, estimados explicitamente se não houver). Planeje o quadro em que a resposta já está legível e anime os elementos até ele. Comece pelo [exemplo dos dois cafés](assets/dois-cafes/index.html) se a cena comparar quantidades.
5. **Assets e protótipo.** Use material próprio, liberado ou gerado com direitos adequados ao projeto. Registre origem, autor, licença e alterações. Procure o efeito no catálogo do HyperFrames e confira o projeto e a licença oficiais antes de incorporar código ou mídia. Para uma técnica nova, registre a versão e teste 8 a 15 segundos com a frase e a volta à cena seguinte. Confira entrada, ápice e saída na prévia desktop. No fluxo de navegador, use a prévia local da CLI.
6. **Montagem.** Construa as cenas como composições editáveis e com relógio determinístico. Mantenha números e unidades em texto editável. Valide com o comando disponível na versão usada. Renderize o trecho de maior risco antes de ampliar. Quando o episódio mudar de corte, recalcule gatilhos, efeitos, legendas e capítulos. O [guia de execução](references/execucao.md) inclui comandos e mapa de trilhas.

| TC início–fim | Palavra/frase-gatilho | Intenção/prova | Mídia (arquivo/ID e origem) | Movimento, easing e blur | Voz, música ou SFX | Legenda/overlay | Conferência |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 00:00–00:03 | “Dezoito reais ou vinte?” | Mostrar os dois preços fictícios antes de revelar os pesos | Formas próprias do exemplo de dois cafés | Entrada lateral suave, blur só na entrada, números parados no ápice | Voz original; efeito discreto da entrada | Dois preços e pergunta | Primeiro quadro e final em celular; números corretos |

## Fim · som, revisão e entrega

7. **Som e finalização.** Use a voz como referência do mix e alinhe cada efeito à ação que o motivou. Revise transcrição e legendas depois de cortar hesitações, repetições ou takes ruins. Faça a emenda sem truncar sílaba ou frase; confira áudio e imagem nos gatilhos e a última palavra de cada corte, os números falados e o silêncio de leitura. Use preferencialmente áudio original, efeitos autorizados e música original, licenciada ou fornecida pelo usuário com autorização de uso; não reconstrua faixa protegida nem busque música externa protegida. Se a pessoa indicar um trecho autorizado e ponto de início, preserve-o. Voz em primeiro plano, efeitos pontuais, ducking sob fala e fades de entrada/saída. Como ponto de partida, tente -14 a -16 LUFS integrados e pico verdadeiro ≤ -1 dBTP quando viável; escute em alto-falante de celular. No fluxo Resolve, confira a montagem no editor. Para intercâmbio por XML, teste primeiro um trecho com as mídias vinculadas. No fluxo só com HyperFrames, inclua a narração na composição antes do render final.
8. **Entregar.** Assista ao arquivo exportado no tamanho de um celular e ouça com e sem fones. Confira resolução, duração, áudio, começo, resolução da pergunta e ausência de cortes abruptos. Não considere uma prévia diferente do render final como prova de entrega. Entregue o MP4, projeto editável com mídias e créditos. Quando solicitado, entregue também legenda, capa e capítulos derivados do corte final. Registre em que versão a revisão foi feita, o que foi verificado e o que depende de escuta ou aprovação. Publicação e agendamento dependem do pedido do dono do canal.

### Gate de qualidade antes de entregar ou agendar

- **Retenção:** primeiro quadro tem relação com a promessa, não vinheta longa. No Short, a ação/pergunta deve ser legível até 3 s; prove o desfecho, sem prometer viralização ou falsificar conflito. CTA discreto só depois da resposta.
- **Imagem:** revisão visual do primeiro, meio e último quadro e início/ápice/fim de cada transição de risco; sem barras ou crops acidentais, logos/títulos íntegros, rosto enquadrado, nenhum texto em movimento quando precisa ser lido. Legendas com até duas linhas, contraste adequado e margens seguras: inspecione a interface de destino em celular e ajuste zonas cobertas por botões, barra inferior e descrições. Se não houver acesso ao preview da plataforma, declare que a revisão foi simulada.
- **Áudio:** ouça o começo e final de cada emenda suspeita e o arquivo final todo; compare voz/cortes/legendas com a transcrição atualizada. Não mascarar falhas de fala com música.
- **Técnico:** confirme ffprobe (codec, fps, dimensões, duração e faixa AAC audível quando esperada); valide decode integral com FFmpeg (consulte guia), além de verificar frame inicial/final no MP4. H.264/AAC para entrega comum; preserve originais e projeto editável.
- **Evidências e entrega:** anote quais checks realmente foram feitos, o resultado, versão do MP4 e qualquer exceção. Se faltarem fonte, arquivo, aprovação, escuta ou prévia, não apresente como final verificado; mantenha como revisão pendente. Publicação requer autorização e status confirmado no destino.

Ao encerrar uma etapa ou retomar outro dia, atualize um registro leve na pasta do episódio. Inclua etapa, arquivo da última entrega, versão da narração/corte, revisão pendente e próximo passo. Aproveite o registro que já existir na pasta.
