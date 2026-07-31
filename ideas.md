# Direção de design do Código VIVA

## Três abordagens consideradas

### 1. Herbário Clínico Contemporâneo

**Tema:** Herbário Clínico Contemporâneo  
**Introdução:** Uma interface de nutrição com rigor clínico e calor editorial. Papel creme, verdes botânicos, tipografia precisa e pequenos sinais visuais de cuidado tornam o uso sereno, humano e confiável.  
**Probabilidade:** 0,021

### 2. Instrumento Clínico Modular

**Tema:** Instrumento Clínico Modular  
**Introdução:** Uma estética de equipamento profissional, com painéis claros, escalas, indicadores e forte hierarquia funcional. A experiência comunica precisão, agilidade e segurança.  
**Probabilidade:** 0,073

### 3. Caderno Mediterrâneo

**Tema:** Caderno Mediterrâneo  
**Introdução:** Uma direção alimentar mais sensorial, inspirada em livros de receitas autorais, ilustrações orgânicas e luz natural. A experiência privilegia prazer, acolhimento e variedade.  
**Probabilidade:** 0,009

## Abordagem escolhida: Herbário Clínico Contemporâneo

### Movimento de design

O produto seguirá uma interpretação digital do **design editorial botânico contemporâneo**, combinada a princípios de interfaces clínicas humanizadas. Não será um painel hospitalar nem um blog de receitas. Será uma ferramenta diária que transforma sinais do corpo em decisões alimentares simples.

### Princípios centrais

1. **Clareza antes da decoração:** cada elemento deve orientar uma escolha, evitar um erro ou mostrar o próximo passo.
2. **Calma com precisão:** tons naturais e respiro reduzem ansiedade, enquanto rótulos objetivos e estados visíveis preservam a confiança.
3. **Personalização evidente:** a interface deve sempre mostrar por que uma refeição apareceu e qual sintoma ela considera.
4. **Mobile como contexto principal:** controles grandes, cartões escaneáveis e ações alcançáveis com o polegar.

### Filosofia de cor

O creme quente `#FDFAF5` funciona como papel e reduz a sensação de ambiente clínico frio. O verde floresta `#244B35` representa vitalidade estável, não uma promessa de cura. O verde sálvia `#91A76D` sinaliza progresso e escolhas recomendadas. O terracota suave `#C87555` fica reservado para atenção e gatilhos alimentares, evitando o uso excessivo de vermelho. O grafite azulado `#1E293B` preserva leitura e credibilidade.

### Paradigma de layout

A estrutura será uma **trilha vertical assimétrica**, com uma coluna de navegação compacta no desktop e uma barra inferior no mobile. O plano do dia ocupa o eixo principal; ferramentas auxiliares aparecem como gavetas e painéis contextuais. A composição evita uma sequência de blocos centralizados e cria ritmo com margens deslocadas, trilhas horárias e recortes editoriais.

### Elementos de assinatura

1. **Linha VIVA:** uma trilha vertical fina que conecta check-in, refeições e registro do dia.
2. **Folha-cursor:** uma pequena folha dupla marca o estado recomendado, a etapa atual e o progresso.
3. **Carimbo “por quê”:** cada receita traz um selo curto, como “leve para náusea” ou “fibra gradual”, explicando a recomendação.

### Filosofia de interação

Toda interação deve produzir uma resposta visível e útil em até um toque. O quiz revela uma recomendação progressivamente, as trocas de refeição explicam o impacto da mudança e as marcações salvas retornam na próxima visita. A interface nunca dependerá de uma ação escondida para completar uma tarefa essencial.

### Animação

Entradas usam `opacity` e `translateY` discretos, com 180–260 ms e curva de saída rápida. Cartões respondem ao toque com escala de 0,98 por cerca de 140 ms. Resultados do quiz entram em sequência curta para evidenciar a hierarquia. Não haverá bounce, giro, brilho pulsante ou animações contínuas. `prefers-reduced-motion` será respeitado.

### Sistema tipográfico

**Sora** será usada em títulos, números de progresso e rótulos de destaque. **Inter** será usada em texto corrido, controles e instruções. Títulos serão curtos, com contraste de peso entre 600 e 700. O corpo ficará entre 15 e 17 px, com entrelinha confortável. Informações críticas nunca dependerão apenas de caixa alta.

### Essência da marca

**Posicionamento:** um copiloto alimentar para quem usa canetas GLP-1 e precisa transformar o desconforto do dia em refeições possíveis, variadas e práticas.  
**Personalidade:** acolhedora, precisa e leve.

### Voz da marca

Títulos falam como uma orientação calma e direta. CTAs descrevem a próxima ação, não uma promessa genérica. Microcopy explica o motivo das recomendações sem dramatizar sintomas.

Exemplos: **“Conte como seu corpo está hoje.”** e **“Monte um dia que desça bem.”**

### Wordmark e símbolo

O wordmark combina **CÓDIGO** condensado e estruturado com **VIVA** mais aberto. O primeiro “V” recebe duas folhas pequenas, formando um broto sem comprometer a leitura. O símbolo isolado é esse “V” botânico, usado em navegação, favicon e marcadores de progresso.

### Cor proprietária

**Verde VIVA `#5F7A45`**, um verde sálvia profundo que conecta alimento, equilíbrio e vitalidade sem se confundir com o verde hospitalar ou o neon de aplicativos fitness.

## Style Decisions

- A **Linha VIVA** é a estrutura recorrente da jornada, conectando contexto do sintoma, organização alimentar, refeições, trocas e progresso com marcadores botânicos.
- O wordmark usa a marca gráfica recortada para destacar **CÓDIGO** estruturado, **VIVA** aberto e o broto no primeiro V; a folha reaparece em etapas e estados ativos.
- Toda recomendação de refeição traz um carimbo visível de **“por quê”**, sempre ligado a sintoma, tolerância ou restrição prática.
- O **Verde VIVA** assume ações, progresso e marcadores; o terracota permanece reservado a atenção e sinais de alerta.
- O acervo longo é quebrado em paradas da **Linha VIVA**, agrupadas por momento alimentar; filtros continuam disponíveis para buscas objetivas.
- Nomes de receitas usam caixa editorial legível, enquanto código, categoria e motivo assumem funções visuais distintas.
- Sintomas aparecem em carimbos terracota de **“por quê”**; o verde permanece reservado a ações, uso pré/pós-treino e recomendações positivas.
- A **Linha VIVA** também estrutura páginas utilitárias: perfil, registro diário e evolução semanal formam uma jornada conectada, não uma grade de widgets.
- Resultados calculados assumem aparência de **ficha clínica em papel botânico**, com régua verde para progresso, terracota suave para cautela e justificativas em carimbos curtos.
- A **folha-cursor** marca o ponto atual em barras de progresso e etapas; ícones genéricos permanecem apenas quando esclarecem uma função específica.
- Toda rota, inclusive estados 404, vazio ou indisponível, permanece em português e usa papel creme, Verde VIVA, broto e uma próxima ação calma.
- A rota dedicada do plano reutiliza a jornada real do check-in; nunca apresenta um estado de sistema genérico ou um beco sem saída.
- Azul e vermelho genéricos não entram em estados do produto: ações usam Verde VIVA e atenção usa somente terracota suave.
