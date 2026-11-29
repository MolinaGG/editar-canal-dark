# Do exemplo ao primeiro episódio

O exemplo usa o HyperFrames CLI 0.9.104, Node.js e FFmpeg. Confira os pré-requisitos da versão na [documentação do HyperFrames](https://github.com/heygen-com/hyperframes). No exemplo distribuído, tipografia, formas e animações são locais. A primeira execução de npx pode precisar baixar a CLI e o motor de render.

Na pasta que contém o arquivo index.html do exemplo, rode um comando por vez.

```sh
npx hyperframes@0.9.104 --version
npx hyperframes@0.9.104 lint
npx hyperframes@0.9.104 preview
```

O comando de prévia mostra um endereço local. Para exportar, use outro terminal aberto na mesma pasta.

```sh
npx hyperframes@0.9.104 render -o dois-cafes.mp4
ffprobe -v error -show_entries stream=codec_type,width,height,r_frame_rate:format=duration -of json dois-cafes.mp4
```

**Experimento de 12 segundos.** O exemplo é um estudo visual silencioso em 1280 × 720, 30 fps. Abra o HTML no projeto, altere as etiquetas e confira a comparação antes de reutilizá-lo. Use a prévia ou o MP4 para conferir o movimento. Se alterar os preços, atualize também os resultados.

| Intervalo | Fala sugerida para gravar | O que o público vê |
| --- | --- | --- |
| 0–3 s | “Dezoito reais ou vinte?” | Dois preços fictícios. A pergunta antecede a revelação do peso. |
| 3–8 s | “O de vinte tem quinhentos gramas. O de dezoito tem quatrocentos.” | Cada disco representa cem gramas. Cinco à esquerda, quatro à direita. |
| 8–12 s | “Por cem gramas, quatro reais contra quatro e cinquenta.” | Ambos os valores ficam parados para comparação. |

**Para narrar.** Grave as três frases, meça o áudio e ajuste a duração das cenas ao tempo real. Coloque a fala na faixa A1 do Resolve ou referencie a gravação por caminho relativo no HTML. Na segunda opção, adicione à composição um elemento audio com id único, classe clip, src, data-start, data-duration e data-track-index. O render precisa conter uma faixa de áudio audível. Use ffprobe para verificar sua presença e escute a primeira e a última frase.

**Para montar no Resolve.** V1 recebe o visual-base do episódio, V2 as cenas em tela cheia, V3 as sobreposições com transparência, A1 a voz e A2 em diante os efeitos. Se você importa um MP4 em tela cheia, coloque-o em V2. Para sobreposição que exige transparência, teste um formato com canal alfa aceito pelo seu editor e confira as bordas sobre fundo claro e escuro. Faça a revisão no mesmo fps do projeto.

**Para retomar.** Um estado de exemplo depois do primeiro corte pode ser registrado em estado.md.

```text
Etapa atual = mapa de motion
Corte em uso = corte-v02
Voz = narracao-v01.wav
Último trecho revisado = comparação por 100 g
Pendência = escutar se “cinquenta” coincide com a entrada dos centavos
Próximo passo = protótipo da comparação e conferência em celular
```
