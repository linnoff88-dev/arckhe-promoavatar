ï»¿# promoavatar

**ê°Å¸â¡Â§ê°Å¸â¡Â· [PortuguêÂªs](README.md) êÂ· ê°Å¸â¡Âºê°Å¸â¡Â¸ [English](README.en.md) êÂ· ê°Å¸â¡Âªê°Å¸â¡Â¸ [EspaêÂ±ol](README.es.md)**

Repo de **domêÂ­nio** do fluxo `/promoavatar` do ARCKHÉccbot: reels de divulgaêÂ§êÂ£o
para 12 pêÂºblicos, com portêÂ£o humano no meio.

> ## Descongelado em 2026-08-09
>
> Entre 2026-08-06 e 2026-08-09 este repo esteve **congelado** ("intocêÂ¡vel"), e o
> trabalho todo ia para o [`promoavatar3`](https://github.com/linnoff88-dev/promoavatar3).
> O dono liberou: **os dois voltam a evoluir**.
>
> Isso **nêÂ£o** os torna um sêÂ³. Eles continuam sistemas separados ê¢â¬â cada um com seu
> motor de reel (`scripts/`), seus layouts (`templates/`), seus alvos e seu prompt.
> Mexer aqui nêÂ£o afeta lêÂ¡, e vice-versa. A diferenêÂ§a de propêÂ³sito continua: aqui êÂ©
> **um vêÂ­deo por pêÂºblico** (12 pêÂºblicos); lêÂ¡ sêÂ£o **trêÂªs** (alcance, autoridade,
> promocional).
>
> **Uma coisa existe sêÂ³ aqui:** a rota `| navega` ê¢â¬â o agente pilotando o estêÂºdio,
> que êÂ© o caminho de volta caso o DOM do HeyGen mude e o script do `| estudio`
> quebre. O promoavatar3 nêÂ£o tem esse plano B.
>
> **Custo da divergêÂªncia dos trêÂªs dias:** o que este repo recebeu no congelamento
> foi sêÂ³ o mêÂ­nimo para nêÂ£o nascer quebrado fora desta mêÂ¡quina ê¢â¬â CTA versionado
> (`3e0da37`), caminhos como variêÂ¡vel de ambiente (`4f10c84`) e o adaptador de
> imagem. O que **nêÂ£o** veio junto foi tudo que o promoavatar3 ganhou de novo no
> perêÂ­odo, e portar isso caso a caso êÂ© decisêÂ£o sua, nêÂ£o automêÂ¡tica.

## ê°Å¸ââ Guia de uso

Guia completo (landing + passo a passo): **https://linnoff88-dev.github.io/arckhe-/guia/**

O bot escreve os roteiros e PARA. VocêÂª grava os avatares no HeyGen; quando
terminar, libera e ele baixa, monta os reels e entrega em cada canal.

Aqui nêÂ£o hêÂ¡ **TypeScript** ê¢â¬â a definiêÂ§êÂ£o do pipeline (`flow.json`, prompts) êÂ© o
coraêÂ§êÂ£o do repo, e um fluxo novo êÂ© uma entrada no registry do bot mais um repo
como este. Mas hêÂ¡ cêÂ³digo Python em `scripts/` (8 arquivos): êÂ© o motor do reel,
que roda como funêÂ§êÂ£o disparada pela fase `reel.montar`.

## O que tem aqui

| arquivo | o que êÂ© |
|---|---|
| `flow.json` | as fases, os 12 pêÂºblicos, o canal e o gatilho de cada um |
| `prompts/fase1-texto.md` | o que o agente recebe para escrever os roteiros |
| `templates/*.json` | os 4 layouts do reel 9:16 + o `mapa.json` formatoê¢â âlayout |
| `scripts/*.py` | os motores do reel (`preparar.py`, `montar-reel.py`) |
| `HELP.md` | a ajuda que aparece no chat em `/promoavatar help` |
| `textos/A<N>/` | os roteiros gerados, um arquivo por pêÂºblico |
| `docs/pipeline.md` | **a tabela de tudo**: etapas, LLM/IA/worker, custo e tempo |
| `docs/canais-e-destinos.md` | para quem e onde fica cada reel |
| `docs/` | as demais decisêÂµes e o que ainda estêÂ¡ aberto |

## Para quem, e onde fica

êâ° a pergunta que mais gera dêÂºvida, entêÂ£o em resumo ê¢â¬â o detalhe estêÂ¡ em
[`docs/canais-e-destinos.md`](docs/canais-e-destinos.md):

| pergunta | quem responde | onde ajustar |
|---|---|---|
| **para quem** êÂ© o reel | este repo | `flow.json`, campo `canal` do pêÂºblico |
| **onde fica** o canal no disco | o bot | derivado: `~/projetos/yt-pub-<canal>/imports/videos` |

Exemplo: `mulheres` tem `"canal": "lives4"`, entêÂ£o o reel dela êÂ© entregue em
`~/projetos/yt-pub-lives4/imports/videos`.

**Essa entrega êÂ© a êÂºltima etapa do pipeline** ê¢â¬â ela acontece dentro da fase
`reel`, nêÂ£o numa fase separada de "publicaêÂ§êÂ£o". NêÂ£o existe fase `publicar` no
`flow.json`: quem diz o destino êÂ© o `canal` de cada pêÂºblico.

O caminho **nêÂ£o estêÂ¡ escrito em lugar nenhum** ê¢â¬â êÂ© sempre
`~/projetos/yt-pub-<canal>/imports/videos`. Por isso:

- **trocar o canal de um pêÂºblico** = editar o `flow.json` (vale no prêÂ³ximo fluxo);
- **criar um canal novo** = `mkdir -p ~/projetos/yt-pub-lives33/imports/videos`,
  sem tocar no bot.

## O ciclo, em uma tela

```
/promoavatar <assunto> [--alvo=mulheres]
        ê¢ââ
        ê¢âÂ¼
  1. texto     UM roteiro por pêÂºblico, gravado em textos/A<N>/<publico>.md
        ê¢ââ
        ê¢ÂÂ¸ê¯Â¸Â  PARA ê¢â¬â o chat te manda cada roteiro com o TêÂTULO do vêÂ­deo
        ê¢ââ      vocêÂª grava no HeyGen com esse nome exato
        ê¢ââ      (êÂ© AQUI que se troca a capa: `capa: A#<N> <publico>` + a foto)
        ê¢ââ      /aprovar A#<N>
        ê¢âÂ¼
  2.5 baixar   acha o vêÂ­deo pelo têÂ­tulo e baixa (janela de 90 min)
        ê¢ââ
        ê¢ÂÂ¸ê¯Â¸Â  PARA ê¢â¬â segundo portêÂ£o: vocêÂª confere os avatares baixados
        ê¢ââ      antes de gastar fila de render
        ê¢âÂ¼
  3. reel      monta o reel 9:16 e ENTREGA no canal do pêÂºblico
        ê¢ââ
        ê¢âÂ¼
  ê¢Åâ¦ link do vêÂ­deo final no chat
```

## As fases e os portêÂµes

SêÂ£o **4 fases lêÂ³gicas e 2 portêÂµes**. Os portêÂµes sêÂ£o o `"pausa_apos": true` das
fases `texto` e `baixar` no `flow.json` ê¢â¬â o pipeline para sozinho ali e sêÂ³ anda
quando vocêÂª libera.

| nêÂº | fase | `id` no `flow.json` | fila | quem faz | portêÂ£o depois? |
|---|---|---|---|---|---|
| 1 | texto | `texto` | `texto` | agente (opus) | ê¢Åâ¦ `/aprovar A#N` |
| 2 | avatar | *5 rotas, abaixo* | ê¢â¬â | **normalmente vocêÂª** | ê¢â¬â |
| 2.5 | baixar | `baixar` | `io` | funêÂ§êÂ£o `heygen.baixar` | ê¢Åâ¦ vocêÂª confere |
| 3 | reel | `reel` | `render` | funêÂ§êÂ£o `reel.montar` | fim (entrega no canal) |

A `baixar` êÂ© meio-fase de propêÂ³sito: nêÂ£o cria nada, sêÂ³ traz pro disco o que jêÂ¡
existe no estêÂºdio.

Aprovar antes vale mais que retentar depois ê¢â¬â render de avatar e fila de reel
custam caro e nêÂ£o se desfazem. Os dois portêÂµes existem para isso: o primeiro
protege o gasto de avatar, o segundo protege o gasto de render.

### A fase 2 tem 5 rotas

SêÂ³ uma roda por fluxo. As quatro automêÂ¡ticas sêÂ£o fases com a chave `opcional` no
`flow.json`; a quinta êÂ© a ausêÂªncia de todas elas.

| rota | `id` / flag `opcional` | quem gera o avatar |
|---|---|---|
| **manual** *(padrêÂ£o do promoavatar)* | *nenhuma* | **vocêÂª**, sem o bot |
| estêÂºdio | `estudio` (`opcional: estudio`) | o bot abre, vocêÂª conclui |
| API | `gerar` (`opcional: api`) | o bot, via API HeyGen |
| crêÂ©ditos | `gerar-creditos` (`opcional: creditos`) | o bot, consumindo crêÂ©ditos |
| navegador | `navega-avatar` (`opcional: navega`) | agente LLM clonando o `TEMPLATE-AVATAR` |

Duas dessas flags estêÂ£o documentadas no chat: **`| api`** (ver a seêÂ§êÂ£o
"OS AVATARES: SUA MêÆO OU A API" do `HELP.md`) e **`| estudio`**. As de
`creditos` e `navega` existem como fase no `flow.json`, mas **nêÂ£o estêÂ£o no
`HELP.md`** ê¢â¬â o nome da flag no chat vem do campo `opcional`, entêÂ£o confirme
antes de usar.

A rota `navega-avatar` êÂ© a mais cara: **~17,8k tokens por pêÂºblico**, ou ~214k no
fluxo de 12 (`docs/pipeline.md`).

**O que amarra as 5 rotas êÂ© o têÂ­tulo.** Em qualquer uma delas o vêÂ­deo tem que se
chamar `A<N>-<publico>-v1`. Na rota manual isso êÂ© 100% responsabilidade sua ê¢â¬â êÂ©
o êÂºnico contrato entre vocêÂª e o pipeline.

## Trocar a imagem de capa por uma sua

As imagens do reel sêÂ£o decididas na fase de texto (seêÂ§êÂ£o `## IMAGENS`, regra
11b) e geradas pelo flux. Para pêÂ´r uma arte **sua** no lugar, mande a **foto no
chat com esta legenda** ê¢â¬â a legenda da imagem, nêÂ£o uma mensagem separada:

| legenda | efeito |
|---|---|
| `capa: A#25 jovens` | IMAGEM 1 (a capa do feed) desse pêÂºblico |
| `capa: A#25 *` | a mesma imagem em **todos** os pêÂºblicos do fluxo |
| `capa: A#25 jovens 3` | troca a IMAGEM 3, nêÂ£o a capa |
| `capa: A#25 jovens cover` | preenche **cortando** as laterais |

O bot escreve a linha `arquivo: <caminho>` na imagem certa do
`textos/A<N>/<publico>.md`, e o `preparar.py` passa a usar a sua foto em vez de
gerar uma.

**O padrêÂ£o êÂ© `contain`:** a imagem cabe INTEIRA e o resto da faixa êÂ© preenchido
com uma cêÂ³pia borrada dela mesma. Imagem enviada por vocêÂª **nunca êÂ© cortada sem
vocêÂª pedir** ê¢â¬â a gerada nasce no tamanho exato, entêÂ£o cortar nêÂ£o tira nada; a
sua jêÂ¡ vem composta, e se traz texto ou um rosto enquadrado, cortar destrêÂ³i o
trabalho. `cover` êÂ© para imagem de fundo, sem texto.

### Quando mandar: no portêÂ£o da fase de texto

êâ° a êÂºnica janela em que trocar a capa êÂ© **de graêÂ§a** ê¢â¬â nenhum avatar gerado,
nenhuma imagem paga no flux, nenhum render. Depois que o reel monta, o comando
ainda escreve no roteiro, mas o vêÂ­deo sêÂ³ muda com `/refazer` ê¢â¬â e o bot avisa
isso na resposta.

Sem foto anexada ele recusa em vez de gravar uma linha vazia. Se vocêÂª jêÂ¡ tem o
arquivo no disco, dêÂ¡ para digitar o caminho:

```
capa: A#25 jovens | arquivo=/caminho/da/imagem.png
```

## O têÂ­tulo êÂ© o contrato

No estêÂºdio, o vêÂ­deo precisa se chamar **exatamente**:

```
A<N>-<publico>-v1        ex.: A8-mulheres-v1
```

O download casa por igualdade exata de string. Nome diferente = vêÂ­deo nunca
encontrado, e a fase expira em 90 minutos. O chat te manda o têÂ­tulo pronto junto
de cada roteiro, justamente para nêÂ£o ser digitado de memêÂ³ria.

## OpêÂ§êÂµes na criaêÂ§êÂ£o

| opêÂ§êÂ£o | padrêÂ£o | o que faz |
|---|---|---|
| `--alvo=jovens` (repetêÂ­vel) ou `\| alvos=a,b` | todos os 12 | sêÂ³ esses pêÂºblicos |
| `\| legenda=nao` | **COM legenda** | desliga a legenda palavra a palavra do reel |
| `\| versao=N` | 1 | muda o `-vN` do têÂ­tulo do estêÂºdio |
| `\| de=<fase>` | ê¢â¬â | comeêÂ§a no meio (vocêÂª jêÂ¡ fez texto e/ou avatar) |
| `\| sombra` | ê¢â¬â | mostra o plano, nêÂ£o enfileira nada |

```
/promoavatar <assunto> --alvo=jovens | legenda=nao
```

**O padrêÂ£o inverteu (2026-08-07): legenda êÂ© LIGADA.** Uma palavra por vez, caixa
alta, branca, com a palavra-chave em êÂ¢mbar, na base da faixa do avatar. O
desenho, as decisêÂµes e o lugar de mudar cor e formato estêÂ£o em
`docs/legenda.md`.

> **AtenêÂ§êÂ£o ê¢â¬â meia implantaêÂ§êÂ£o.** O **motor** jêÂ¡ estêÂ¡ pronto e verificado neste
> repo (`scripts/legendas.py`, camada no `montar.py`, nêÂ³ no template,
> `--sem-legenda` no `preparar.py`/`montar-reel.py`). A **flag do bot ainda
> nêÂ£o**: `| legenda=nao` sêÂ³ passa a valer depois da mudanêÂ§a em
> `ARCKHÉccbot/src/gateway/comandos-fluxo.ts` (`:282`, `:182-186`, `:336`) e do
> restart ê¢â¬â que exige fila vazia. AtêÂ© lêÂ¡, quem roda pela linha de comando jêÂ¡ sai
> com legenda; pelo bot, ainda nêÂ£o.

### Legenda: o que vem da HeyGen e o que êÂ© nosso

Essa opêÂ§êÂ£o controla **sêÂ³ a legenda que o nosso editor desenha**. Ela nêÂ£o vêÂª o
MP4 que veio do HeyGen: se o avatar chegar com legenda **queimada nos pixels**,
ela sobrevive ao reel inteiro, mesmo com a opêÂ§êÂ£o desligada ê¢â¬â nêÂ£o existe etapa de
remoêÂ§êÂ£o, mêÂ¡scara ou inpaint no pipeline.

**A legenda do avatar êÂ© decidida no estêÂºdio.** O que a API do HeyGen oferece
(`video_status.get`):

| campo | o que êÂ© | usamos? |
|---|---|---|
| `video_url` | MP4 **sem** legenda queimada | sim, quando nêÂ£o hêÂ¡ versêÂ£o legendada |
| `video_url_caption` | MP4 **com** legenda queimada | **sim, quando vem preenchido** |
| `caption_url` | legenda solta (arquivo), quando existe | nêÂ£o |

O download do bot prefere o `video_url_caption` e cai no `video_url` quando ele
nêÂ£o vem (`escolherUrl`, `ARCKHÉccbot/src/fila/tarefas/heygen.ts`). Ou seja:
gravou com legenda no estêÂºdio, o reel sai com ela; gravou sem, sai sem.

**NêÂ£o dêÂ¡ para escolher nada na hora de baixar.** O download êÂ© um `GET` numa URL
pronta ê¢â¬â nêÂ£o hêÂ¡ `?estilo=`, `?formato=`, `?idioma=`. Cinco endpoints de legenda
foram sondados (`v1/video.caption`, `v2/video/caption`, `v1/video.subtitle`,
`v1/caption.list`, `v2/caption_styles`) e deram **404**. Estilo, fonte e posiêÂ§êÂ£o
da legenda queimada se decidem **no estêÂºdio, antes de renderizar**; depois disso
estêÂ£o nos pixels, e sêÂ³ regravando.

**O que foi medido (2026-08-01, chave real da conta):** os 25 vêÂ­deos completos
mais recentes ê¢â¬â `video_url_caption` nulo e `caption_url` vazio em **todos**.

**O que foi medido (2026-08-07, no `A35-tecnicos-v1`, `901cc529ê¢â¬Â¦`):** o vêÂ­deo
**tem** legenda quando baixado pela UI, e mesmo assim:

- `GET /v3/videos/{id}` responde **200** (a linha anterior dizia 404 ê¢â¬â era o
  legado `v2/video/{id}`, que segue 404). A resposta inteira êÂ© `id`, `title`,
  `status`, `duration`, `created_at`, `completed_at`, `video_url`,
  `thumbnail_url`, `gif_url`, `video_page_url`. **NêÂ£o existe
  `captioned_video_url` nem `subtitle_url`** ê¢â¬â os campos que a doc pêÂºblica
  descreve nêÂ£o vieram;
- `v1/video_status.get` no mesmo vêÂ­deo: `caption_url` vazio, `video_url_caption`
  nulo.

Ou seja: **legenda ligada no estêÂºdio nêÂ£o chega êÂ  API**, nem como MP4 legendado
nem como arquivo. O MP4 com legenda que a UI baixa êÂ© um render sob demanda,
inalcanêÂ§êÂ¡vel por API. Isso fecha a hipêÂ³tese anterior de que `video_url_caption`
passaria a vir preenchido.

**O que continua NêÆO medido:** o comportamento de um vêÂ­deo criado pelo
`POST /v3/videos` **com `caption`** ê¢â¬â esse êÂ© outro caminho, e pode muito bem
devolver os campos da doc. Irrelevante aqui enquanto a fase 2 for humana: o bot
nunca chama o create.

**ConsequêÂªncia para o pipeline:** legenda de vêÂ­deo jêÂ¡ renderizado sêÂ³ sai do
arquivo local (ASR). Ver `docs/legenda.md`.

ConsequêÂªncias prêÂ¡ticas de gravar com legenda queimada:

- ela vem posicionada para o enquadramento 16:9, nêÂ£o para a faixa do meio do
  9:16 ê¢â¬â pode ser cortada ou colidir com a base;
- com a opêÂ§êÂ£o `legenda` ligada, saem **duas** legendas. **Ligar uma êÂ© decidir
  desligar a outra**: legenda no estêÂºdio ê¢â â reel sem `| legenda`; reel com
  `| legenda` ê¢â â estêÂºdio sem legenda.

## Onde mudar o quêÂª

A regra: **o que êÂ© decisêÂ£o de pêÂºblico ou de campanha mora neste repo; o que êÂ©
identidade visual da marca mora na skill.** A skill êÂ© global ê¢â¬â mexer nela muda
TODO reel, inclusive os disparados direto no chat.

| quero mudarê¢â¬Â¦ | arquivo | camada |
|---|---|---|
| o canal de um pêÂºblico | `flow.json` ê¢â â `alvos.<publico>.canal` | domêÂ­nio |
| o gancho de um pêÂºblico | `flow.json` ê¢â â `alvos.<publico>.gatilho` | domêÂ­nio |
| **como os roteiros sêÂ£o escritos** | `prompts/fase1-texto.md` | domêÂ­nio |
| **o que este fluxo pede ao reel** | `prompts/reel-regras.md` + `templates/*.json` | domêÂ­nio |
| **o clipe de CTA do fim** | `cta/cta-9x16.mp4` ê¢â¬â troque o arquivo | domêÂ­nio |
| a ajuda do chat | `HELP.md` | domêÂ­nio |
| **como o reel êÂ© MONTADO** (cores, fontes, posiêÂ§êÂµes, SFX, modos) | `~/.claude/skills/reel-edita-ARCKHÉ/SKILL.md` | skill (global) |
| o que o agente recebe antes de chamar a skill | `ARCKHÉccbot/prompts/reel.md` | bot |
| filas, timeouts, modelo e esforêÂ§o | `ARCKHÉccbot/config/skills.json` | bot |

### O prompt do texto (`prompts/fase1-texto.md`)

êâ° onde vivem, nesta ordem:

1. **CONTEXTO FIXO** ê¢â¬â o que o agente jêÂ¡ sabe (Nei e Tiza sêÂ£o os gestores da
   comunidade), para nêÂ£o citar nome sem funêÂ§êÂ£o nem inventar quem sêÂ£o.
2. **NêÆO MEXA NA MêÂQUINA** ê¢â¬â proibiêÂ§êÂ£o de instalar qualquer coisa. Um render
   instalou um binêÂ¡rio errado seguindo dica de log e derrubou o render seguinte.
3. **PASSO ZERO** ê¢â¬â tese central, elemento demonstrêÂ¡vel e a escolha explêÂ­cita de
   um formato entre 11. Sem escolher, o agente cai sempre em dorê¢â âsoluêÂ§êÂ£oê¢â âCTA,
   que êÂ© molde de anêÂºncio, e anêÂºncio nêÂ£o êÂ© compartilhado.
4. **OFICINA DE GANCHO** ê¢â¬â cinco primeiras frases por pêÂºblico, quatro
   descartadas POR ESCRITO. O critêÂ©rio êÂ© o teste da lacuna: depois da frase, a
   pessoa precisa da prêÂ³xima para fechar o sentido? Se a frase se basta, êÂ©
   afirmaêÂ§êÂ£o, nêÂ£o gancho. Teto de 9 palavras.
5. **REGRAS DE ESCRITA** ê¢â¬â as 16 regras: gancho nos 2 primeiros segundos, dor
   antes da soluêÂ§êÂ£o, nomear a profissêÂ£o, benefêÂ­cio antes da mecêÂ¢nica, frases
   curtas, promessa do tamanho certo, CTA imperativo, nada de placeholder, nada
   de urgêÂªncia inventada, as SOBREPOSIêâ¡êâ¢ES como roteiro VISUAL com os quatro
   gatilhos (atenêÂ§êÂ£o êÂ· retenêÂ§êÂ£o êÂ· engajamento êÂ· CTA), a lacuna vivendo na FALA,
   valor completo antes da marca, a êÂºltima frase decidindo o compartilhamento, e
   escrever para UMA pessoa concreta.
6. **O contrato de saêÂ­da** ê¢â¬â `{{pasta}}`, `RESULT:`/`ERRO:`.

VariêÂ¡veis que o bot injeta: `{{input}}` (o assunto), `{{publicos}}` (os alvos
REAIS do fluxo), `{{pasta}}` (onde gravar, absoluto), `{{ref}}`, `{{saida}}`.

#### Assunto que êÂ© DEBATE: o prompt crava uma posiêÂ§êÂ£o

Assunto que chega como pergunta em aberto ("isso êÂ© bom ou ruim?", "o que vocêÂª
acha?") tinha um resultado previsêÂ­vel: o agente explicava os dois lados e
fechava em "o importante êÂ© se preparar". Correto e morno ê¢â¬â ninguêÂ©m comenta com
equilibrista, e o vêÂ­deo êÂ© visto e esquecido.

A causa nêÂ£o era falta de talento: sêÂ£o as regras 9 e 10 (nêÂ£o invente dado, nêÂ£o
invente urgêÂªncia) fazendo o agente recuar atêÂ© o meio-termo, que êÂ© o êÂºnico lugar
onde ele tem certeza de nêÂ£o estar afirmando nada.

EntêÂ£o o prompt agora manda **tomar um lado** nesse caso, e **escrever no resumo
qual posiêÂ§êÂ£o cravou e por quêÂª**. Isso nêÂ£o afrouxa as regras 9 e 10: opiniêÂ£o êÂ©
permitida, fato inventado nêÂ£o.

**A posiêÂ§êÂ£o que vocêÂª mandar vence a dele.** Se vocêÂª escreve a sua no assunto, ele
usa a sua; o bloco sêÂ³ existe para quando vocêÂª nêÂ£o escreveu. Escrever a sua
continua sendo o melhor caminho ê¢â¬â junto com um fato concreto (para a linha PROVA
nêÂ£o ficar vazia) e a pergunta que vocêÂª quer nos comentêÂ¡rios.

Como o resumo diz a posiêÂ§êÂ£o escolhida, vocêÂª discorda dela **no portêÂ£o**, antes de
gerar avatar nenhum ê¢â¬â `/refazer` custa um texto, nêÂ£o um render.

### O estilo do reel ê¢â¬â duas camadas

O que ESTE pipeline pede ao reel mora em `prompts/reel-regras.md` e nos
`templates/*.json`: os quatro gatilhos, a headline a partir do `{gatilho}` do
pêÂºblico, e as faixas de cada layout.

A skill `reel-edita-ARCKHÉ` êÂ© quem sabe montar: composiêÂ§êÂ£o empilhada 9:16, cores,
fontes, corte de silêÂªncio, legenda palavra-a-palavra, SFX. Mudar ali muda a
marca inteira.

**Melhorar o reel, na ordem do mais barato:** trocar o clipe de `cta/`; ajustar
`prompts/reel-regras.md` ou o `templates/*.json`; e sêÂ³ entêÂ£o mexer na skill.

## O que NêÆO êÂ© deste repo (êÂ© do ARCKHÉccbot)

Este repo êÂ© **domêÂ­nio**: ele *declara* o pipeline. Quem **executa** êÂ© o
`ARCKHÉccbot`. Procurar aqui algo que êÂ© de lêÂ¡ êÂ© a perda de tempo mais comum, entêÂ£o
segue a lista do que **nêÂ£o** estêÂ¡ neste repo:

| o quêÂª | onde vive de verdade |
|---|---|
| os comandos do chat (`/promoavatar`, `/status`, `/aprovar`, `/refazer`, `/cancelar`) e o parser de `\|` e `--` | o bot. Aqui sêÂ³ existe o `HELP.md`, que êÂ© o **texto** da ajuda, nêÂ£o o cêÂ³digo dela |
| o motor de fases: filas, tentativas, timeouts, o congelamento na criaêÂ§êÂ£o, o prêÂ³prio conceito de portêÂ£o | `ARCKHÉccbot/config/skills.json`. O `flow.json` sêÂ³ declara; quem obedece êÂ© o bot |
| as tarefas `heygen.gerar`, `heygen.estudio`, `heygen.baixar` ê¢â¬â e o `escolherUrl`, que decide entre o MP4 legendado e o limpo | `ARCKHÉccbot/src/fila/tarefas/heygen.ts` |
| o estado dos fluxos e os avatares baixados (`state/artefatos/fluxos/A<N>/`) | o repo do bot |
| as pastas de canal `~/projetos/yt-pub-<canal>/imports/videos` | regra derivada pelo bot; aqui sêÂ³ existe o **nome** do canal |
| **como o reel êÂ© MONTADO** (cores, fontes, posiêÂ§êÂµes, corte de silêÂªncio, SFX) | a skill global `~/.claude/skills/reel-edita-ARCKHÉ/SKILL.md` ê¢â¬â mexer ali muda TODO reel da marca |
| o prompt que o agente recebe antes de chamar a skill do reel | `ARCKHÉccbot/prompts/reel.md` |

**Regra de bolso:** se a mudanêÂ§a afeta *todos* os fluxos, nêÂ£o êÂ© daqui. Se afeta
sêÂ³ o promoavatar, êÂ© daqui.

A exceêÂ§êÂ£o sêÂ£o os `scripts/*.py` ê¢â¬â eles moram aqui e sêÂ£o o motor do reel deste
domêÂ­nio, chamêÂ¡veis direto na mêÂ£o (ver "ParêÂ¢metros").

## Onde defino o prompt, e onde defino os pêÂºblicos

SêÂ£o dois arquivos diferentes, e a confusêÂ£o entre eles êÂ© comum:

| quero mudarê¢â¬Â¦ | arquivo |
|---|---|
| **como se escreve** (tom, regras, ganchos, imagens) | `prompts/fase1-texto.md` |
| **a dor / o êÂ¢ngulo de um pêÂºblico** | `flow.json` ê¢â â `alvos.<publico>.gatilho` |
| **para qual canal vai** | `flow.json` ê¢â â `alvos.<publico>.canal` |
| **o formato do arquivo de saêÂ­da** (FALA / SOBREPOSIêâ¡êâ¢ES / IMAGENS / ESTRUTURA) | a skill `ARCKHÉclub-textos` |

O `prompts/fase1-texto.md` manda usar a skill `ARCKHÉclub-textos` (linha 1), mas
**sobrescreve** a fêÂ³rmula dela: "REGRAS DE ESCRITA (valem acima da fêÂ³rmula
padrêÂ£o da skill)". Ou seja, a skill dêÂ¡ a estrutura; o prompt do fluxo dêÂ¡ as
regras.

Os 12 pêÂºblicos sêÂ£o as chaves de `alvos` no `flow.json`:

```
pessoacomum êÂ· jovens êÂ· profissionais êÂ· mulheres êÂ· empreendedores êÂ· tecnicos
40mais êÂ· 60mais êÂ· educadores êÂ· criadores êÂ· recolocacao êÂ· familia
```

Adicionar um pêÂºblico = mais uma entrada com `canal` e `gatilho`. A chave vira o
`<publico>` do têÂ­tulo `A<N>-<publico>-v1`, entêÂ£o **nada de acento, espaêÂ§o ou
hêÂ­fen**.

## Como alterar: prompts, templates e alvos

As trêÂªs coisas que vocêÂª mais vai querer mexer. Vale para todas a mesma trava:
**tudo êÂ© congelado quando o fluxo nasce** ê¢â¬â editar vale para os PRêâXIMOS, e nem
`/refazer` pega a mudanêÂ§a. Um fluxo em andamento nêÂ£o muda de regra no meio.

### 1. Alterar o PROMPT (como os roteiros sêÂ£o escritos)

Arquivo: **`prompts/fase1-texto.md`**. êâ° o documento inteiro que a fase 1
entrega ao agente. As partes, e o que acontece se vocêÂª mexer em cada uma:

| bloco | mexa aqui paraê¢â¬Â¦ | cuidado |
|---|---|---|
| CONTEXTO FIXO | mudar quem o agente "jêÂ¡ conhece" (hoje: Nei e Tiza como gestores) | nome sem funêÂ§êÂ£o vira enfeite ê¢â¬â o bloco existe para evitar isso |
| PASSO ZERO | mudar a lista dos 11 formatos, ou o que êÂ© tese/prova | **os formatos sêÂ£o chaves do `templates/mapa.json`** ê¢â¬â mudou o nome aqui, mude lêÂ¡ |
| OFICINA DE GANCHO | mudar o critêÂ©rio do gancho (hoje: teste da lacuna, teto de 9 palavras) | êÂ© o bloco que mais move alcance |
| REGRAS DE ESCRITA (as 16) | mudar tom, CTA, o que êÂ© proibido | a 11b define o formato da seêÂ§êÂ£o `## IMAGENS` que o reel LêÅ  |
| contrato de saêÂ­da | mudar onde grava, o `RESULT:`/`ERRO:` | quebrar isso quebra a fase inteira |

Cinco variêÂ¡veis sêÂ£o injetadas pelo bot e **nêÂ£o devem sumir**: `{{input}}` (o
assunto), `{{publicos}}` (os alvos reais do fluxo), `{{pasta}}` (onde gravar,
absoluto), `{{ref}}` e `{{saida}}`.

Regra de convivêÂªncia com a skill: `ARCKHÉclub-textos` dêÂ¡ a **estrutura** do
arquivo (FALA / SOBREPOSIêâ¡êâ¢ES / IMAGENS / ESTRUTURA); este prompt dêÂ¡ as
**regras**, e sobrescreve a skill onde discordarem. Mudou a estrutura do arquivo?
êâ° na skill, e vale para todo mundo ê¢â¬â nêÂ£o sêÂ³ para o promoavatar.

Os outros dois prompts do repo seguem a mesma lêÂ³gica:
`prompts/fase-navega-avatar.md` (a rota navegador da fase 2) e
`prompts/reel-regras.md` (o que este fluxo pede ao reel).

### 2. Alterar os TEMPLATES (o layout do reel)

Dois arquivos diferentes, e a confusêÂ£o entre eles êÂ© comum:

**a) mudar como um layout se parece** ê¢â â edite o `templates/<nome>.json`.
O esquema êÂ© sempre o mesmo:

```jsonc
{
  "nome": "empilhado-capa",
  "descricao": "ê¢â¬Â¦",                       // texto livre, ajuda quem escolhe
  "canvas": { "largura": 1080, "altura": 1920 },
  "cores":  { "fundo": "#0E1116", "texto": "#FFFFFF", "acento": "#F5A623" },
  "faixas": {
    "topo": { "y": 0,    "altura": 704, "fonte": "imagens",
              "escurecer": 0.62,
              "headline": { "tamanho": 76, "peso": 900, "entrelinha": 1.04,
                            "margem_lateral": 48, "base_em": 56,
                            "maiusculas": true } },
    "meio": { "y": 704,  "altura": 608, "fonte": "avatar", "audio": true },
    "base": { "y": 1312, "altura": 608, "fonte": "texto", "painel": true,
              "hook": { "tamanho": 56, "peso": 800, "entrelinha": 1.16,
                        "margem_lateral": 56 } }
  },
  "transicao": { "flash": true, "duracao": 0.42,
                 "escala_entrada": 1.08, "pulso_max_s": 3.6 }
}
```

TrêÂªs regras ao mexer:

- **`y` + `altura` das faixas têÂªm que fechar 1920.** Elas nêÂ£o se empilham
  sozinhas ê¢â¬â `y` êÂ© posiêÂ§êÂ£o absoluta. Faixa faltando = faixa preta.
- **`fonte` êÂ© o que alimenta a faixa**: `imagens` êÂ· `avatar` êÂ· `texto` (o `hook`)
  êÂ· `explicativo` (clipe mudo em loop). Mudar a `fonte` muda o contrato com a
  fase de texto.
- **`escurecer`** êÂ© o vêÂ©u sobre a imagem para a headline ficar legêÂ­vel. Baixar
  demais e o texto some no claro da foto.

Criar um layout novo = mais um `.json` em `templates/`, com `"nome"` igual ao
nome do arquivo. Ele passa a existir para `--template` na hora; para entrar no
automêÂ¡tico, precisa do passo (b).

**b) mudar qual formato cai em qual layout** ê¢â â edite o `templates/mapa.json`.
As chaves sêÂ£o os formatos do PASSO ZERO, **com e sem acento** (o `preparar.py`
casa pelo texto que a fase de texto escreveu, entêÂ£o as duas grafias existem de
propêÂ³sito):

```json
"mito versus realidade": "diptico",
"comparaêÂ§êÂ£o": "diptico",
"comparacao": "diptico",
```

Formato que nêÂ£o estiver no mapa **cai no padrêÂ£o da raiz do `flow.json`** ê¢â¬â nêÂ£o
inventa layout. EntêÂ£o, ao criar um formato novo no prompt, mapeie-o aqui nas
duas grafias, senêÂ£o ele nunca vai usar o layout que vocêÂª quis.

**c) fixar o layout de um pêÂºblico**, ignorando o mapa ê¢â â campo `template` dentro
do alvo, no `flow.json` (exemplo na seêÂ§êÂ£o de parêÂ¢metros). Vence o mapa, perde
para `--template`.

### 3. Alterar os ALVOS (os pêÂºblicos)

Arquivo: **`flow.json`**, chave `alvos`. Cada entrada tem duas chaves
obrigatêÂ³rias e uma opcional:

```json
"empreendedores": {
  "canal": "lives24",
  "gatilho": "Transforme IA em reduêÂ§êÂ£o de custos, vendas e novos negêÂ³cios.",
  "template": "diptico"
}
```

| o que quero | onde |
|---|---|
| mudar a **dor/êÂ¢ngulo** de um pêÂºblico | `gatilho` ê¢â¬â êÂ© o que a regra 2 do prompt manda usar |
| mudar **para onde vai** o reel | `canal` ê¢â¬â vira `~/projetos/yt-pub-<canal>/imports/videos` |
| fixar o **layout** daquele pêÂºblico | `template` (opcional) |
| **adicionar** um pêÂºblico | mais uma entrada; a chave êÂ© o slug |
| **remover** um pêÂºblico | apague a entrada |
| rodar **sêÂ³ alguns** sem mexer em nada | `--alvo=jovens` ou `\| alvos=a,b` na criaêÂ§êÂ£o |

**A chave êÂ© um contrato, nêÂ£o um rêÂ³tulo.** Ela vira:
o nome do arquivo `textos/A<N>/<publico>.md` êÂ· o têÂ­tulo do vêÂ­deo no estêÂºdio
`A<N>-<publico>-v1` êÂ· o `--alvo` do reel êÂ· o `seed-key` das imagens. Por isso:
**minêÂºsculas, sem acento, sem espaêÂ§o e sem hêÂ­fen** (foi por isso que
`pessoa-comum` virou `pessoacomum`).

### 4. Alterar o DESTINO (onde o reel êÂ© entregue)

O destino nêÂ£o êÂ© um caminho escrito em lugar nenhum ê¢â¬â ele êÂ© **derivado do `canal`
do pêÂºblico**, sempre pela mesma regra:

```
<canal>  ê¢â â  ~/projetos/yt-pub-<canal>/imports/videos
```

A separaêÂ§êÂ£o êÂ© proposital: o domêÂ­nio (este repo) diz sêÂ³ o **nome** do canal; a
traduêÂ§êÂ£o para pasta êÂ© do bot (`src/dominio/destinos.ts`), num lugar sêÂ³. Se o
`flow.json` guardasse o caminho completo, viraria uma segunda cêÂ³pia da lista de
canais ê¢â¬â e cêÂ³pias divergem.

| queroê¢â¬Â¦ | como |
|---|---|
| **trocar o canal** de um pêÂºblico | edite `alvos.<publico>.canal` no `flow.json` |
| **criar um canal novo** | `mkdir -p ~/projetos/yt-pub-lives33/imports/videos` ê¢â¬â sêÂ³ isso, o bot nêÂ£o precisa saber |
| **dois pêÂºblicos no mesmo canal** | ponha o mesmo `canal` nos dois; nada impede |
| **mudar a REGRA** (a pasta base, o `imports/videos`) | nêÂ£o êÂ© aqui ê¢â¬â êÂ© o `destinos.ts` do bot, e muda TODOS os fluxos |
| **entregar num reel avulso**, fora do fluxo | rode `scripts/montar-reel.py --saida <caminho>` na mêÂ£o |

Mapa atual dos 12 (de `docs/canais-e-destinos.md`, remapeado em 2026-07-31):

```
empreendedores lives24  pessoacomum lives2   recolocacao lives3   mulheres  lives4
tecnicos       lives6   40mais      lives7   60mais      lives8   educadores lives9
criadores      lives11  jovens      lives22  profissionais lives23  familia  lives31
```

Como tudo aqui, **vale no PRêâXIMO fluxo**: um fluxo em andamento nêÂ£o muda de
destino no meio do caminho.

## Os templates do reel

Ficam em `templates/` (apontado por `"templates_dir": "templates"` no
`flow.json`). SêÂ£o 4 layouts, todos 1080êâ1920, fundo `#0E1116` e acento êÂ¢mbar
`#F5A623`:

| template | topo | meio | base | para que serve |
|---|---|---|---|---|
| **`empilhado-capa`** *(padrêÂ£o da raiz)* | imagem 704px + `headline` | avatar 608px (êÂ¡udio) | painel de texto 608px (`hook`) | capa de impacto ê¢â¬â o formato original |
| **`empilhado-explicativo`** | imagem 704px + `headline` | avatar 608px (êÂ¡udio) | vêÂ­deo explicativo 608px, mudo em loop | quando existe explicativo em vêÂ­deo |
| **`diptico`** | imagem 960px + `headline` | avatar 960px | **nêÂ£o tem** | mitoêârealidade e comparaêÂ§êÂ£o ê¢â¬â a imagem carrega o contraste |
| **`imagem-plena`** | imagem ocupa os 1920px | avatar em recorte no **topo-direita** | ê¢â¬â | pergunta incêÂ´moda, previsêÂ£o, consequêÂªncia inesperada |

No `imagem-plena` o avatar vai no topo-direita por regra de produêÂ§êÂ£o, nêÂ£o por
estêÂ©tica: **o rodapêÂ© êÂ© proibido** ê¢â¬â em produêÂ§êÂ£o a interface da rede (legenda, @,
botêÂµes) cobre o canto inferior e o avatar simplesmente nêÂ£o apareceria.

Cada faixa declara uma `fonte`: `imagens`, `avatar`, `texto` ou `explicativo`. êâ°
daêÂ­ que vem a exigêÂªncia da regra 11b do prompt de texto ê¢â¬â a `headline` vai na
faixa de topo, o `hook` vai no painel de base. **Layout com base e `hook`
faltando = base preta**: foi o que aconteceu no A#23 (`hook` em 0 de 8 imagens).
Por isso o prompt manda escrever `hook` sempre, mesmo nos layouts que nêÂ£o têÂªm
base (`diptico` e `imagem-plena`).

### NinguêÂ©m escolhe layout na hora do render

O layout decorre da linha `Formato escolhido:` que a fase de texto grava em cada
`<publico>.md` (o PASSO ZERO do prompt) ê¢â¬â ou seja, de uma decisêÂ£o editorial que
**vocêÂª jêÂ¡ aprovou no portêÂ£o**. O `templates/mapa.json` faz a traduêÂ§êÂ£o:

```
"mito versus realidade" ê¢â â diptico        "pergunta incêÂ´moda" ê¢â â imagem-plena
"comparaêÂ§êÂ£o"            ê¢â â diptico        ...
```

**PrecedêÂªncia** (resolvida pelo `preparar.py`):

```
--template explêÂ­cito  ê¢â¬Âº  template do ALVO no flow.json  ê¢â¬Âº  mapa.json  ê¢â¬Âº  template da raiz
```

Formato que nêÂ£o estiver no mapa cai no padrêÂ£o ê¢â¬â nêÂ£o inventa. No A#19 real a fase
de texto escolheu **9 formatos diferentes para 12 pêÂºblicos**, entêÂ£o isso produz
variaêÂ§êÂ£o de verdade sem ninguêÂ©m decidir nada em tempo de render.

## ParêÂ¢metros

### No chat (o que o `HELP.md` documenta)

| opêÂ§êÂ£o | efeito |
|---|---|
| `--alvo=jovens` (repetêÂ­vel) ou `\| alvos=a,b` | sêÂ³ esses pêÂºblicos |
| `\| sombra` | mostra o plano, nêÂ£o enfileira |
| `\| legenda` | legenda palavra-a-palavra (padrêÂ£o: sem) |
| `\| versao=N` | muda o `-vN` do têÂ­tulo |
| `\| de=baixar` | comeêÂ§a no meio (texto e avatar jêÂ¡ feitos) |
| `\| api` | o BOT gera o avatar (~US$ 1/min da carteira prêÂ©-paga) |
| `\| api \| sem-portao` | gera E nêÂ£o para para aprovar |
| `/status A#N` êÂ· `/aprovar A#N` êÂ· `/refazer A#N <publico>` êÂ· `/cancelar A#N` | acompanhar |

### Nos motores do reel (`scripts/`)

`montar-reel.py` ê¢â¬â a fase 3 ponta a ponta:

| flag | |
|---|---|
| `--avatar` | **obrigatêÂ³rio** ê¢â¬â o MP4 do HeyGen |
| `--ws` | **obrigatêÂ³rio** ê¢â¬â workspace do reel |
| `--alvo` | pêÂºblico; vira o `seed-key` das imagens (default `reel`) |
| `--textos` | o `<publico>.md` ê¢â¬â êÂ© de onde sai a seêÂ§êÂ£o `## IMAGENS` |
| `--template` | override de layout (vence tudo) |
| `--flow` / `--mapa` | de onde resolver template e mapa |
| `--qualidade` | `high` (default) êÂ· `standard` êÂ· `draft` |
| `--cta` / `--sem-cta` | o clipe de fecho (`cta/cta-9x16.mp4`) |
| `--pular-preparo` | reaproveita o preparo jêÂ¡ feito no `--ws` |
| `--saida` | destino do MP4 |

`preparar.py` ê¢â¬â sêÂ³ a preparaêÂ§êÂ£o (imagens + transcriêÂ§êÂ£o). Tem as mesmas flags,
mais `--explicativo`, `--sem-imagens`, `--sem-transcricao` e `--sem-montar`.

### Exemplos

```bash
# reel padrêÂ£o de um pêÂºblico ê¢â¬â layout sai do mapa
python3 scripts/montar-reel.py \
  --avatar state/artefatos/fluxos/A34/A34-jovens-v1.mp4 \
  --ws /tmp/ws-A34-jovens --alvo jovens \
  --textos textos/A34/jovens.md --flow flow.json

# rascunho barato, sêÂ³ para conferir enquadramento
python3 scripts/montar-reel.py ... --qualidade draft --sem-cta

# forêÂ§ar um layout, ignorando o mapa
python3 scripts/montar-reel.py ... --template imagem-plena

# trocar template/CTA sem regerar as imagens
python3 scripts/montar-reel.py ... --pular-preparo --saida saida/A34-jovens.mp4

# com vêÂ­deo explicativo na faixa de base
python3 scripts/preparar.py ... --alvo tecnicos \
  --explicativo saida/explicativo-tecnicos.mp4 --template empilhado-explicativo

# sêÂ³ preparar agora, montar depois
python3 scripts/preparar.py ... --sem-montar
```

Fixar o layout de um pêÂºblico direto no `flow.json` (vence o mapa, perde para
`--template`):

```json
"empreendedores": {
  "canal": "lives24",
  "gatilho": "Transforme IA em reduêÂ§êÂ£o de custos...",
  "template": "diptico"
}
```

## AtenêÂ§êÂ£o: tudo aqui êÂ© congelado na criaêÂ§êÂ£o

O `flow.json`, os prompts e as opêÂ§êÂµes (`legenda`, `cta`) sêÂ£o **congelados quando
o fluxo nasce**. Editar vale para os PRêâXIMOS ê¢â¬â um fluxo em andamento nêÂ£o muda
de regra no meio do caminho, e por isso nem `/refazer` pega a mudanêÂ§a.

---

Projeto  - ARCKHÉe