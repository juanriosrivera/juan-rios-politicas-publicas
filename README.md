# Juan Rios - Politicas Publicas

Sistema local para transformar palestras, aulas, slides e transcricoes longas em conteudo curto, claro e recorrente sobre avaliacao de politicas publicas.

O objetivo principal e produzir conteudo em portugues para Instagram, com possibilidade de reaproveitamento futuro em TikTok, YouTube Shorts e newsletters curtas.

## Ideia central

Juan Rios explica politica publica com rigor, mas sem jargao desnecessario. O foco e ajudar uma audiencia ampla a pensar melhor sobre escolhas publicas: custo, beneficio, incentivos, efeitos distributivos, eficiencia e tradeoffs.

## Fluxo de producao

### 1. Long talk

Entrada: uma palestra de 40-60 minutos, aula, entrevista, apresentacao com slides ou talk gravada.

Exemplo de fonte:

- "Avaliacao Unificada de Politicas Publicas / Avaliacao Empirica de Politicas Publicas: O MVPF"

Acao pratica:

- salve slides em `content/slides/`
- salve transcricoes em `content/transcripts/`
- salve anotacoes brutas da gravacao em `content/raw_video_notes/`

### 2. Transcript

Gere ou revise uma transcricao com timestamps aproximados.

O objetivo nao e ter uma transcricao perfeita. O objetivo e localizar momentos com potencial de virar clips.

Procure por:

- frases claras e fortes
- explicacoes de mecanismo
- exemplos brasileiros
- contrastes simples: "parece barato, mas nao e necessariamente bom"
- momentos em que uma pergunta publica comum e reformulada de modo mais preciso

### 3. Clip selection

Preencha um arquivo em `content/clips_inventory/` usando `templates/clip_entry_template.md`.

Cada clip deve ter:

- uma pergunta central
- uma ideia unica
- um exemplo concreto
- uma duracao ideal
- uma sugestao visual simples

Regra pratica: se o clip tenta explicar tres conceitos, ele provavelmente deve virar tres clips.

### 4. Short script

Use `templates/short_script_template.md` para transformar o trecho bruto em roteiro de 30-90 segundos.

Estrutura recomendada:

1. Hook: uma frase que cria curiosidade ou corrige uma intuicao comum.
2. Setup: qual e a pergunta publica?
3. Mecanismo: o que realmente precisa ser comparado?
4. Exemplo: Bolsa Familia, previdencia, imposto, fiscalizacao, seguro-desemprego etc.
5. Payoff: a ideia que a pessoa leva embora.
6. CTA: convite simples para comentar, salvar ou seguir a serie.

### 5. Caption

Use `templates/caption_template.md` para criar uma legenda curta.

A legenda deve:

- reforcar a ideia principal
- evitar linguagem academica desnecessaria
- incluir um exemplo ou pergunta
- terminar com uma chamada para conversa

### 6. Editing notes

Use `templates/editing_template.md`.

As notas de edicao devem ser objetivas:

- onde cortar
- quando inserir slide
- quando aproximar no rosto
- quais palavras entram como texto na tela
- como tratar legendas

Evite depender de edicao complexa. A qualidade recorrente vem de clareza, ritmo e consistencia.

### 7. Publication

Antes de publicar, cheque:

- o video responde uma pergunta unica?
- o primeiro segundo tem uma frase forte?
- o exemplo e compreensivel para nao economistas?
- a legenda reforca a mensagem?
- ha um CTA simples?

Arquive versoes finais ou links em `content/exports/`.

### 8. Analytics review

Depois de 24-72 horas, registre em `content/analytics/`:

- views
- retencao aproximada
- salvamentos
- compartilhamentos
- comentarios qualitativos
- hook usado
- formato usado
- hipotese para o proximo teste

O objetivo nao e perseguir viralizacao a qualquer custo. O objetivo e descobrir quais formas tornam ideias rigorosas mais claras e compartilhaveis.

## Estrutura

- `content/slides/`: slides originais ou exportados.
- `content/transcripts/`: transcricoes com timestamps.
- `content/clips_inventory/`: lista de clips potenciais por palestra.
- `content/scripts/`: roteiros curtos.
- `content/captions/`: legendas prontas ou quase prontas.
- `content/analytics/`: revisoes de desempenho.
- `content/ideas/`: ideias soltas, series e backlog.
- `content/raw_video_notes/`: notas sobre videos brutos.
- `content/exports/`: referencias a versoes exportadas.
- `templates/`: modelos reutilizaveis.
- `docs/`: posicionamento, audiencia, pilares e workflow.

## Principio editorial

Toda peca deve passar por uma pergunta:

> Depois de assistir, uma pessoa inteligente mas nao especialista consegue explicar a ideia para outra pessoa?

Se sim, o conteudo esta no caminho certo.
