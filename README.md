# Formatos Ascenda

Formatos de edição de vídeo vertical prontos para usar no Claude. Cada formato é um comando: você manda o vídeo, recebe o **storyboard**, depois uma **prévia de 8 segundos**, e só então o **vídeo final**.

## Como instalar

**No app do Claude:** Customize > Plugins > Add marketplace > cole o endereço abaixo > Install.

```
carolinecechinelfontao-arch/formatos-ascenda
```

**No Claude Code (terminal):**

```
/plugin marketplace add carolinecechinelfontao-arch/formatos-ascenda
/plugin install formatos-ascenda@formatos-ascenda
```

Enquanto o repositório for privado, só quem tiver acesso a ele no GitHub consegue instalar.

## Formatos

Clique na prévia para ver o vídeo de exemplo completo. Copie o comando do formato e troque o nome do arquivo.

### Anúncio caixa vinho

<a href="skills/anuncio-caixa-vinho/exemplo.mp4"><img src="previews/anuncio-caixa-vinho.gif" width="200" alt="Prévia do formato Anúncio caixa vinho"></a>

Anúncio falado para a câmera com títulos serifados em caixa vinho, gancho em duas caixas, legenda branca simples, depoimento em card escuro e b-roll em cima com a pessoa recortada embaixo.

```
Edite o vídeo [nome do arquivo] no formato anuncio-caixa-vinho.
```

[Instruções completas](skills/anuncio-caixa-vinho/SKILL.md)

### Anúncio de evento com banner

<a href="skills/anuncio-evento-banner/exemplo.mp4"><img src="previews/anuncio-evento-banner.gif" width="200" alt="Prévia do formato Anúncio de evento com banner"></a>

Começa com a pessoa falando da dor do público (palavras-dor em amarelo, tela dividida, marco de ano), e termina em b-roll do evento com um banner fixo do evento embaixo e o cartaz no final.

```
Edite o vídeo [nome do arquivo] no formato anuncio-evento-banner.
```

[Instruções completas](skills/anuncio-evento-banner/SKILL.md)

### Chamada "Procura-se"

<a href="skills/chamada-procura-se/exemplo.mp4"><img src="previews/chamada-procura-se.gif" width="200" alt="Prévia do formato Chamada "Procura-se""></a>

Abre com uma faixa colorida "Procura-se [quem] de [cidade]" e a promessa em texto grande, segue em b-roll com legenda central e a marca da turma fixa embaixo, fecha com a pessoa falando e uma cartela de oferta.

```
Edite o vídeo [nome do arquivo] no formato chamada-procura-se.
```

[Instruções completas](skills/chamada-procura-se/SKILL.md)

### Narração sobre b-roll de evento

<a href="skills/narracao-broll-evento/exemplo.mp4"><img src="previews/narracao-broll-evento.gif" width="200" alt="Prévia do formato Narração sobre b-roll de evento"></a>

Vídeo inteiro em b-roll de bastidor e prática com a narração por cima, legenda pequena e discreta, banner fixo do evento embaixo e cartaz no final.

```
Edite o vídeo [nome do arquivo] no formato narracao-broll-evento.
```

[Instruções completas](skills/narracao-broll-evento/SKILL.md)

### Tela dividida com depoimento

<a href="skills/tela-dividida-depoimento/exemplo.mp4"><img src="previews/tela-dividida-depoimento.gif" width="200" alt="Prévia do formato Tela dividida com depoimento"></a>

Pessoa falando ao ar livre, alternando tela cheia e tela dividida com b-roll em cima, legenda em maiúsculas itálicas na divisória, números grandes, print de conversa com marca-texto e "Clique aqui" no final.

```
Edite o vídeo [nome do arquivo] no formato tela-dividida-depoimento.
```

[Instruções completas](skills/tela-dividida-depoimento/SKILL.md)

### Vlog "1 dia comigo"

<a href="skills/vlog-dia-comigo/exemplo.mp4"><img src="previews/vlog-dia-comigo.gif" width="200" alt="Prévia do formato Vlog "1 dia comigo""></a>

Formato "1 dia comigo" do Ricardo (padrão aprovado no vlog ENEC Roma). Gancho escrito no céu, legendas palavra a palavra com brilho, cortes rápidos com zoom lento, só voz e efeitos.

```
Edite o vídeo [nome do arquivo] no formato vlog-dia-comigo.
```

[Instruções completas](skills/vlog-dia-comigo/SKILL.md)

### Mapa mental

<a href="skills/mapa-mental/exemplo.mp4"><img src="previews/mapa-mental.gif" width="200" alt="Prévia do formato Mapa mental"></a>

Enquanto a pessoa fala, um resumo desenhado à mão aparece acima da cabeça, em letra de mão, com as palavras-chave em amarelo.

```
Edite o vídeo [nome do arquivo] no formato mapa-mental.
```

[Instruções completas](skills/mapa-mental/SKILL.md)

### Formato VSL UGC com ritmo

<a href="skills/vsl-ugc-ritmo/exemplo.mp4"><img src="previews/vsl-ugc-ritmo.gif" width="200" alt="Prévia do formato Formato VSL UGC com ritmo"></a>

Formato de edição "VSL UGC com ritmo" — vídeo vertical falado, cortes a cada ~1s no gancho, legenda palavra a palavra, números em lilás circulados, letra de mão amarela, figurinhas de meme, prints de prova e tela dividida.

```
Edite o vídeo [nome do arquivo] no formato vsl-ugc-ritmo.
```

[Instruções completas](skills/vsl-ugc-ritmo/SKILL.md)

### Tela verde

Você recortado do fundo na parte de baixo da tela, e atrás, em tela cheia, a notícia, o print ou a foto do assunto.

```
Edite o vídeo [nome do arquivo] no formato tela-verde.
```

[Instruções completas](skills/tela-verde/SKILL.md)

### Tela dividida

Metade de cima com a notícia, print ou outro vídeo; metade de baixo com você comentando; legenda sobre a linha do meio.

```
Edite o vídeo [nome do arquivo] no formato tela-dividida.
```

[Instruções completas](skills/tela-dividida/SKILL.md)

### Vlog narrado

A narração conduz o vídeo e cenas curtas do dia passam por cima, mudas; quando a pessoa fala para a câmera, o som dela volta.

```
Edite o vídeo [nome do arquivo] no formato vlog-narrado.
```

[Instruções completas](skills/vlog-narrado/SKILL.md)

## Como funciona cada edição

1. Você pede o formato com o vídeo.
2. O Claude manda o storyboard: os cortes, o que entra na tela e o som.
3. Você pede ajustes, se quiser.
4. O Claude manda uma prévia leve de 8 segundos.
5. Você aprova e recebe o vídeo final (e uma versão leve para o celular).

Precisa de `ffmpeg` e Node no computador (o Claude oferece instalar se faltar).

## Como criar um formato novo

Mande um vídeo de referência e peça:

```
Analise este vídeo e crie um formato chamado [nome] com esse estilo de edição, só a edição, sem copiar o conteúdo. Salve em skills/[nome]/SKILL.md com um exemplo.mp4 leve.
```

Teste num vídeo seu, ajuste o que não gostou e peça para atualizar o SKILL.md.
