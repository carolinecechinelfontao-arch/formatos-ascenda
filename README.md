# Formatos Ascenda

Formatos de edição de vídeo vertical do Ricardo Nicoletti, prontos para usar no Claude. Cada formato é uma skill (pasta em `skills/`, com o `SKILL.md` e, quando houver, um `exemplo.mp4`): você manda o vídeo, recebe o storyboard, depois uma prévia de 8 segundos, e só então o vídeo final.

## Como instalar

**No app do Claude:** Customize > Plugins > Add marketplace > cole `carolinecechinelfontao-arch/formatos-ascenda` > Install.

**No Claude Code (terminal):**

```
/plugin marketplace add carolinecechinelfontao-arch/formatos-ascenda
/plugin install formatos-ascenda@formatos-ascenda
```

Enquanto o repositório for privado, só quem tiver acesso a ele no GitHub consegue instalar.

## Formatos

| Formato | O que faz |
|---|---|
| `tela-verde` | Você recortado na parte de baixo; atrás, a notícia, o print ou a foto do assunto. |
| `tela-dividida` | Conteúdo em cima, você comentando embaixo, legenda na linha do meio. |
| `vlog-narrado` | Sua narração conduz; cenas curtas e mudas passam por cima. |
| `vlog-dia-comigo` | Gancho escrito no céu, legenda com brilho, cortes rápidos, só voz e efeitos. |
| `mapa-mental` | Resumo desenhado à mão acima da sua cabeça, palavras-chave em amarelo. |
| `anuncio-caixa-vinho` | Anúncio falado com títulos serifados em caixa vinho, depoimento em card e b-roll com você recortado. |
| `anuncio-evento-banner` | Dor em amarelo, tela dividida, marco de ano e b-roll do evento com banner fixo embaixo. |
| `chamada-procura-se` | Faixa "Procura-se ... de [cidade]", b-roll com a marca fixa embaixo e cartela com botão de vaga. |
| `narracao-broll-evento` | Só b-roll do evento com sua narração, legenda discreta e banner fixo. |
| `tela-dividida-depoimento` | Tela dividida com legenda itálica na divisória, números grandes e print de conversa com marca-texto. |
| `vsl-ugc-ritmo` | VSL vertical com cortes rápidos, legenda palavra a palavra, números em lilás e figurinhas. |

## Como pedir

```
Edite o vídeo [arquivo], que está na pasta [pasta], no formato tela-verde.
```

## Como criar um formato novo

1. Mande um vídeo de referência (ou prints) e peça: "Analise esta referência e crie um formato chamado [nome] com esse estilo, só a edição, sem copiar conteúdo."
2. O Claude escreve `skills/[nome]/SKILL.md` com: como o formato é, o que pedir para a pessoa, e o fluxo (storyboard, prévia, final).
3. Teste num vídeo seu, ajuste o que não gostou e peça para atualizar o SKILL.md.

Todos os textos deste repositório são originais do Ricardo.
