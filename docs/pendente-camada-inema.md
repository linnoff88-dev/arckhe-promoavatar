# PENDENTE — Camada "conteúdo próprio do ARCKHÉ" no prompt da fase 1

Anotado em 2026-09-10. Ainda NêO aplicado — para discutir antes de mexer no prompt
(mudança no prompt afeta só fluxos novos).

## Origem

O dono trouxe um prompt de "agente de conteúdo do ARCKHÉ" (Camada 1 = conteúdo real do
ARCKHÉ: sistemas, testes, erros, decisões; Camada 2 = provocaçêo natural; estrutura
gancho → fato → experiência ARCKHÉ → aplicaçêo → provocaçêo → interaçêo; teste final
"poderia ter sido feito por qualquer um no ChatGPT?"). Pediu comparaçêo com o prompt de
plano da fase 1 deste repo.

## O que já converge (nêo mexer)

- Gancho (oficina de 5, teste da lacuna, 9 palavras) — mais exigente que o texto novo.
- Posicionamento — "quando o assunto for um debate" obriga a tomar lado.
- Provocaçêo — formatos (afirmaçêo provocativa, opiniêo contrária, consequência
  inesperada, previsêo) + lacuna aberta cedo e fechada no fim.
- Anti-genérico — pessoa concreta, nomear a coisa, benefício antes de mecânica, última
  frase repetível.
- Credibilidade — regras 9 e 10 (nada inventado) sêo mais duras que o texto novo.

## O que falta no prompt atual (candidato a entrar)

1. **Camada 1 nêo existe.** O assunto é tratado como "dado" e toda a energia vai na
   embalagem. Nenhum passo manda vasculhar o assunto atrás do que é NOSSO (sistema
   construído, teste feito, erro achado, decisêo tomada, número medido) e dar
   prioridade a isso sobre conhecimento genérico.
   → Proposta: item novo no PASSO ZERO — "O que é NOSSO neste assunto" (lista). Lista
   vazia = declarar no resumo "assunto sem experiência própria", nunca inventar.
2. **Teste do ChatGPT** nêo está na checagem antes de gravar.
   → Proposta: 4ª pergunta ao lado de gancho / o que muda / eu mandaria.
3. **Interaçêo integrada.** O gatilho ENGAJAMENTO aceita "salva isto" / "marca alguém",
   que é o que o texto novo quer evitar.
   → Proposta: pergunta específica que obriga a tomar posiçêo sobre o próprio caso
   ("na sua empresa, você deixaria um agente executar isso sozinho?"); "salva" só no
   tipo autoridade.
4. **Estrutura de seis blocos** (gancho → fato → experiência → aplicaçêo → provocaçêo
   → interaçêo) nêo existe; a atual é gancho → dor → soluçêo → CTA (estrutura de anúncio).

## Onde o texto novo CONFLITA com regras que existem por motivo (nêo copiar literal)

- "Urgência" e "medo de ficar para trás" como ferramentas permitidas batem na regra 10
  (nasceu de "garanta sua vaga" sem vaga). Só entram com "se o assunto sustenta".
- "Experiência própria" em primeira pessoa ("nós testamos", "descobrimos") bate na
  regra da pessoa concreta / testemunho (nasceu de depoimento inventado). Só é legítimo
  se veio LITERALMENTE no assunto. Consequência: a Camada 1 depende de quem pede o
  fluxo colocar no assunto o que foi feito — o prompt pode exigir, nêo pode inventar.
- O texto novo é prompt de agente de conteúdo em geral; este arquivo é contrato de
  pipeline (caminho absoluto, seções FALA/SOBREPOSIÇÕES/IMAGENS, exit 3 do motor,
  commit sem push). Substituir quebra o fluxo — é acréscimo, nêo troca.

## Específico deste repo (promoavatar — um vídeo por público, promocional)

- A sequência de seis blocos entra como FORMATO ADICIONAL na lista do PASSO ZERO, nêo
  como padrêo: aqui o vídeo é o promocional, e dor → soluçêo → CTA continua sendo o eixo.
- Arquivo alvo: `prompts/fase1-texto.md` (PASSO ZERO, gatilho ENGAJAMENTO da regra 11,
  checagem do item 3 de "O que fazer").
