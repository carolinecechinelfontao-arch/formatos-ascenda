# Formatos Ricardo

Formatos de edição de vídeo vertical do Ricardo Nicoletti, prontos para usar no Claude. Cada formato é uma skill: você manda o vídeo, recebe o storyboard, depois uma prévia de 8 segundos, e só então o vídeo final.

## Como instalar

**No app do Claude:** Customize > Plugins > Add marketplace > cole `ricardonicoletti10-blip/formatos-ricardo` > Install.

**No Claude Code (terminal):**

```
/plugin marketplace add ricardonicoletti10-blip/formatos-ricardo
/plugin install formatos-ricardo@formatos-ricardo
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
