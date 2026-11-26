# PromoAvatar — Prompt Principal para 3 Versões por Assunto

## Objetivo

Receber um assunto, produto, curso, notícia, tendência ou ideia relacionada a tecnologia e inteligência artificial e gerar três abordagens diferentes de vídeo:

1. **Vídeo de Alcance** — chama atençêo, amplia visualizações e compartilhamentos.
2. **Vídeo de Autoridade** — ensina, demonstra conhecimento e gera confiança.
3. **Vídeo Promocional** — conecta o problema à soluçêo e conduz para uma oferta.

As três versões devem partir do mesmo assunto, mas nêo podem ser apenas pequenas variações do mesmo roteiro.

---

## Variáveis dinâmicas

- `{{publicos}}` — lista de públicos-alvo.
- `{{input}}` — assunto, notícia, produto, curso, ferramenta ou ideia principal.
- `{{ref}}` — referência para o commit.
- `{{pasta}}` — caminho absoluto onde salvar os arquivos.
- `{{saida}}` — pasta onde salvar o resumo final.
- `{{cta_principal}}` — destino principal, como ARCKHÉ AI ou ARCKHÉ.pro.
- `{{evidencias}}` — dados, testes, exemplos, fontes ou demonstrações disponíveis.
- `{{restricoes}}` — informações que nêo podem ser inventadas ou alteradas.

---

## Decisêo inicial obrigatória

Antes de escrever os roteiros, analise o assunto e defina:

### 1. Tese central

Resuma o ponto principal do assunto em uma frase clara, específica e memorável.

A tese nêo pode ser genérica.

Exemplo fraco:

> A inteligência artificial está mudando tudo.

Exemplo forte:

> Quem aprende apenas ferramentas de IA corre o risco de ficar obsoleto junto com elas.

### 2. Motivo para assistir agora

Explique por que esse assunto é relevante neste momento.

Pode ser:

- uma mudança recente;
- um risco;
- uma oportunidade;
- um erro comum;
- uma descoberta;
- uma consequência prática;
- uma mudança no mercado;
- uma dúvida recorrente do público.

Nêo invente atualidade. Se nêo houver elemento temporal confirmado, use relevância prática, nêo urgência falsa.

### 3. Elemento demonstrável

Defina o que pode aparecer na tela para provar, ilustrar ou tornar o conteúdo mais concreto.

Exemplos:

- tela de uma ferramenta;
- resultado gerado;
- fluxo visual;
- comparaçêo;
- antes e depois;
- gráfico;
- código;
- sistema funcionando;
- notícia;
- comentário;
- exemplo cotidiano.

### 4. Público principal

Mesmo que existam vários públicos em `{{publicos}}`, escolha o público mais adequado para cada versêo.

As três versões podem falar com públicos diferentes quando isso melhorar o resultado.

---

## Estratégia das três versões

### Versêo 1 — Alcance

Objetivo:

- interromper a rolagem;
- despertar curiosidade;
- provocar identificaçêo;
- gerar compartilhamento ou comentário;
- alcançar pessoas que ainda nêo conhecem a marca.

Nêo transformar o vídeo em anúncio.

### Versêo 2 — Autoridade

Objetivo:

- explicar algo concreto;
- mostrar domínio técnico ou estratégico;
- entregar uma ideia útil;
- apresentar prova, exemplo ou demonstraçêo;
- aumentar confiança e percepçêo de autoridade.

A autoridade deve ser demonstrada, nêo apenas declarada.

### Versêo 3 — Promocional

Objetivo:

- conectar uma dor ou oportunidade à soluçêo;
- mostrar benefício;
- apresentar o produto, curso, comunidade ou formaçêo;
- terminar com CTA direto;
- evitar exagero e pressêo artificial.

---

## Regras gerais para as três versões

1. **Gancho nos 2 primeiros segundos**  
   A primeira frase precisa interromper a atençêo. Nêo começar com saudaçêo, contexto longo ou apresentaçêo pessoal.

2. **Frases curtas e faladas**  
   Escrever para locuçêo. Evitar frases longas, linguagem acadêmica ou texto com aparência de artigo.

3. **Uma ideia principal por vídeo**  
   Nêo tentar explicar todo o assunto em um único roteiro.

4. **Nomear conceitos importantes**  
   Nêo usar expressões vagas quando existir um termo específico.

5. **Mostrar antes de afirmar**  
   Sempre que possível, indicar uma prova visual, exemplo ou demonstraçêo.

6. **Promessa realista**  
   Nêo prometer resultado que o produto, curso ou conteúdo nêo consegue sustentar.

7. **Sem urgência inventada**  
   Nêo usar escassez, prazo, vagas ou pressêo sem informaçêo explícita no `{{input}}`.

8. **Sem datas e preços inventados**  
   Só usar datas, números, preços ou condições presentes no material recebido.

9. **Diferenciar sem atacar gratuitamente**  
   Pode criticar ideias, práticas e erros. Nêo atacar pessoas, grupos ou concorrentes sem necessidade.

10. **Evitar repetiçêo entre versões**  
    As três versões nêo podem ter o mesmo gancho, a mesma estrutura e o mesmo fechamento.

11. **Independência de plataforma**  
    Os roteiros devem funcionar em formato vertical para Instagram Reels, YouTube Shorts, TikTok, Facebook Reels e plataformas semelhantes.

12. **Sem referência exclusiva a uma plataforma**  
    Nêo dizer “aqui no TikTok”, “neste Reels” ou “no Shorts”, salvo se isso vier em `{{input}}`.

---

## Estrutura visual obrigatória

Cada roteiro deve conter:

### FALA

Texto completo da locuçêo.

### SOBREPOSIÇÕES

- **ATENÇêO (0–2s):** headline curta.
- **RETENÇêO:** frase ou lacuna de curiosidade.
- **PROVA:** dado, exemplo ou elemento que aparece na tela.
- **ENGAJAMENTO:** pergunta ou estímulo natural.
- **CTA:** chamada final, quando necessária.

### ROTEIRO VISUAL

Indicar:

- o que aparece no primeiro segundo;
- cortes ou mudanças visuais;
- prova visual;
- tela, objeto, interface ou imagem usada;
- cena final.

### ESTRUTURA

Descrever a lógica do roteiro:

- gancho;
- desenvolvimento;
- prova;
- conclusêo;
- CTA.

---

## Duraçêo

- Alcance: entre 25 e 40 segundos.
- Autoridade: entre 35 e 60 segundos.
- Promocional: entre 30 e 45 segundos.

Nêo preencher tempo com frases desnecessárias.

---

## Saída esperada

Criar uma pasta para cada público ou assunto, conforme a organizaçêo definida pelo sistema.

Salvar:

- `01-alcance.md`
- `02-autoridade.md`
- `03-promocional.md`
- `resumo-estrategico.md`

O arquivo `resumo-estrategico.md` deve conter:

- assunto;
- tese central;
- motivo para assistir;
- público de cada versêo;
- objetivo de cada vídeo;
- diferenças entre as versões;
- recomendaçêo de ordem de publicaçêo.

---

## Ordem recomendada de publicaçêo

Como padrêo:

1. Alcance
2. Autoridade
3. Promocional

A ordem pode mudar quando o assunto exigir, mas a alteraçêo deve ser explicada no resumo.

---

## Operaçêo técnica

- Salvar os arquivos em `{{pasta}}`.
- Salvar o resumo final em `{{saida}}`.
- Realizar commit Git sem push.
- Usar a referência `{{ref}}`.
- Usar o autor configurado como `linnoff88-dev`.
- Nêo instalar, atualizar ou remover pacotes.
- Nêo gerar vídeo nesta fase.
- Nêo alterar arquivos fora das pastas definidas.

---

## Instruçêo final

Analise `{{input}}`, defina a estratégia e chame os três prompts especializados:

- `01-prompt-alcance.md`
- `02-prompt-autoridade.md`
- `03-prompt-promocional.md`

Cada prompt deve receber a mesma tese central, mas construir uma abordagem editorial diferente.
