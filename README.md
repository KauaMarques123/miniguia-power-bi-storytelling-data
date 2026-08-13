# miniguia-power-bi-storytelling-data

# Miniguia de Estudo: Cole Nussbaumer Knaflic e a Visualização de Dados
### Princípios para criação de dashboards no Power BI

> Projeto desenvolvido como parte do desafio de projeto da DIO — curso de Power BI — utilizando o NotebookLM como ferramenta de aprendizagem ativa.

---

## 🎯 Contexto e Objetivos

**Assunto escolhido:** Os princípios de visualização de dados e storytelling com dados desenvolvidos por Cole Nussbaumer Knaflic, e como aplicá-los na construção de dashboards no Power BI.

**Por que este tema?**
Escolhi este tema para gerar um estudo alinhado às competências relacionadas à ferramenta Power BI e me aprofundar em como os dados e sua visualização se relacionam com os mais diversos meios para a tomada de decisões.

**Objetivos de estudo:**
- Entender os princípios centrais de storytelling with data (ex: eliminar "clutter" visual, escolher o gráfico certo, guiar o olhar do usuário).
- Traduzir esses princípios em decisões práticas de design dentro do Power BI (cores, layout, tipos de visual, hierarquia de informação).
- Construir um repositório de prompts reutilizáveis para revisar esse conteúdo no futuro.


---

## 📚 Curadoria de Fontes

Fontes abertas selecionadas e carregadas no NotebookLM:

1. **Storytelling with Data — Talks at Google** — https://www.youtube.com/watch?v=8EMW7io4rSI
   A apresentação mostra a abordagem da Cole para transformar dados em histórias visuais de impacto e aborda conceitos fundamentais de visualização.

2. **How to Declutter Data Visualizations (5 Steps)** — https://www.youtube.com/watch?v=X79o46W5plI
   Fonte oficial do storytelling with data que apresenta cinco ideias para reduzir a desordem visual: percepção, ordem visual, contraste, simplificação e reconstrução do gráfico.

3. **Cole's 10 Tips for Effective Storytelling with Data** — https://www.storytellingwithdata.com/blog/2012/11/celebrating-almost-100-posts-with-10
   Cole apresenta dez princípios, incluindo conhecer o público, evitar determinados tipos de gráfico, rotular eixos, utilizar atributos pré-atentivos, remover elementos desnecessários e usar palavras para tornar a visualização mais acessível.

4. **A Google Example: Preattentive Attributes** — https://www.storytellingwithdata.com/blog/2011/10/google-example-preattentive-attributes
   Explica o conceito de atributos pré-atentivos (cor, tamanho e posição) e mostra como utilizá-los para direcionar a atenção do público e estabelecer hierarquia visual.

5. **What Is Story?** — https://www.storytellingwithdata.com/blog/2017/12/19/what-is-story
   Cole discute o que significa "story" quando se trabalha com dados e por que profissionais de dados devem se preocupar com narrativa e comunicação.

> 💡 Sugestões de fontes abertas sobre o tema: o blog oficial [storytellingwithdata.com/blog](https://www.storytellingwithdata.com/blog), artigos e resumos públicos sobre os capítulos do livro *Storytelling with Data*, documentação oficial da Microsoft sobre boas práticas de design no Power BI ([learn.microsoft.com](https://learn.microsoft.com/power-bi/)), e artigos de plataformas como Nightingale (Data Visualization Society).

---

## 🧪 Engenharia de Prompts e "Cicatrizes"

Aqui documento as perguntas estratégicas feitas ao NotebookLM, as variações testadas e as dificuldades encontradas.

### Prompt 1
**Pergunta:** Organize os conteúdos por tópicos, para eu seguir uma linha de estudo lógica e coesa

**Resposta obtida (resumo):** A IA me retornou uma linha de estudo baseada em 7 módulos, desde os fundamentos até a  aplicação prática avançada e o uso de novas tecnologias.

**Observações / dificuldades:** A priori a resposta foi satisfatória, pois indicou um caminho a ser seguido e explicou brevemente o que cada módulo irá abordar

### Prompt 2
**Pergunta:** "Com base nos princípios dos módulos 2, 3 e 4 (seleção de gráficos, decluttering e direcionamento de atenção), me dê exemplos concretos de como aplicar cada um deles dentro do Power BI — por exemplo, quais configurações, formatações ou recursos específicos da ferramenta usar."

**Resposta obtida (resumo):** A IA detalhou aplicações práticas por módulo: (1) seleção de visuais — usar Cartão para métricas únicas, Formatação Condicional para heatmaps em tabelas, eixo Y iniciando em zero em gráficos de barra, e evitar pizza/rosca/3D; (2) decluttering — desativar bordas, sombras e linhas de grade nos painéis de formatação, simplificar rótulos numéricos (ex: "10K"), e substituir legendas por rotulagem direta; (3) direcionamento de atenção — usar cinza como cor-base e destacar apenas a série com o insight principal, escrever títulos "ativos" que já comuniquem a conclusão (em vez de descritivos), usar caixas de texto para anotações contextuais, e posicionar o gráfico mais importante no canto superior esquerdo (padrão de leitura em "Z").

**Observações:** Resposta satisfatória, novamente, não sendo necessário refinamento, somente se quisesse algo em específico

---

## 📖 Miniguia de Estudo (Entrega Final)

### Resumos Estruturados

**1. Fundamentos e Planejamento Estratégico**
Antes de criar qualquer gráfico, é preciso definir o propósito da comunicação: diferenciar análise exploratória (encontrar insights) de explanatória (comunicá-los), mapear o público-alvo (quem, o quê, como) e sintetizar a mensagem central em uma "Big Idea". O planejamento começa em papel (storyboard), não direto na ferramenta.

**2. Seleção Eficaz de Exibições Visuais**
Escolher o gráfico certo para cada mensagem é essencial. Priorizar texto simples, tabelas com mapa de calor, gráficos de linha, slopegraphs e barras — e evitar gráficos 3D, pizza e rosca, que dificultam a comparação de magnitudes. Gráficos de barra devem sempre partir de uma linha de base zero.

**3. Redução da Carga Cognitiva (Decluttering)**
Como o cérebro tem capacidade limitada de processamento, cada elemento visual desnecessário gera fadiga. Aplicar os princípios de Gestalt (proximidade, similaridade, continuidade) para agrupar informações, e seguir um processo de limpeza: remover bordas, linhas de grade e marcadores redundantes, e usar rotulagem direta.

**4. Design e Direcionamento da Atenção**
Usar atributos pré-atentivos (cor, tamanho, posição) para guiar o olhar do público antes mesmo do processamento consciente. Projetar majoritariamente em tons de cinza, reservando cor vibrante para no máximo ~10% da área (o ponto focal). Alinhamento e espaço em branco reforçam a hierarquia visual.

**5. A Arte do Storytelling com Dados**
Estruturar a apresentação como um arco narrativo de três atos: início (contexto e tensão), meio (argumento analítico) e fim (resolução e chamada para ação). A tensão — a lacuna entre o cenário atual e a meta — é o que motiva o público a agir. Repetição intencional ajuda a fixar mensagens-chave.

**6. Performance e Entrega da Apresentação**
Usar o modelo "Bing, Bang, Bongo" (anunciar, demonstrar, recapitular) para estruturar a fala. Praticar, gravar e revisar transições. Validar a lógica horizontal (títulos dos slides contam a história sozinhos) e vertical (conteúdo sustenta o título).

**7. Aplicação Prática, Casos Reais e IA**
Estudar makeovers de "antes e depois" para entender decisões de design na prática. Usar IA (Claude, Gemini, ChatGPT) como parceira de ideação, mantendo controle estratégico sobre a narrativa. No Power BI especificamente: a ferramenta deve servir aos princípios, não o contrário — evitar configurações padrão que gerem poluição visual e buscar sempre a simplicidade intencional.

### 📘 Glossário

| Termo | Definição |
|---|---|
| **Storytelling with data** | Abordagem que combina dados, visualização e narrativa para comunicar informações de forma clara e persuasiva, guiando o público até uma conclusão ou ação. |
| **Análise exploratória vs. explanatória** | A exploratória é o processo de investigar os dados para encontrar insights ("pérolas"); a explanatória é a etapa de comunicar esses insights já selecionados a um público específico. |
| **Big Idea** | Frase única que sintetiza a mensagem central de uma apresentação de dados, articulando o ponto de vista e o que está em jogo para o público. |
| **Carga cognitiva** | Limite de capacidade de processamento de informação do cérebro humano; cada elemento visual desnecessário em um gráfico aumenta o esforço mental exigido do público. |
| **Decluttering (limpeza visual)** | Processo de remover elementos que não agregam informação a um gráfico — como bordas, linhas de grade e marcadores redundantes — para destacar o que importa. |
| **Princípios de Gestalt** | Conjunto de leis da percepção visual (proximidade, similaridade, continuidade, fechamento, conexão) usadas para agrupar informações de forma intuitiva em um design. |
| **Atributos pré-atentivos** | Características visuais — como cor, tamanho e posição — processadas pelo cérebro antes mesmo da atenção consciente, usadas para direcionar o olhar do público. |
| **Relação dado-tinta (data-ink ratio)** | Proporção entre a "tinta" (elementos visuais) usada para representar dados de fato e o total de tinta usada no gráfico; quanto maior a proporção, mais eficiente o design. |
| **Arco narrativo de três atos** | Estrutura narrativa com início (contexto e tensão), meio (argumento analítico) e fim (resolução e chamada para ação), aplicada à apresentação de dados. |
| **Lógica horizontal e vertical** | Mecanismo de validação de uma apresentação: a lógica horizontal verifica se os títulos dos slides, lidos em sequência, contam a história sozinhos; a vertical verifica se o conteúdo de cada slide sustenta seu título. |
| **Título ativo (funcional)** | Título de gráfico ou dashboard que já comunica a conclusão ou o insight principal, em vez de apenas descrever o conteúdo (ex: "Região Sul lidera vendas" em vez de "Vendas por Região"). |
### 🔁 Prompts Reutilizáveis para Revisão Futura

1. "Organize os conteúdos das fontes carregadas por tópicos, para eu seguir uma linha de estudo lógica e coesa."

2. "Com base nos princípios de [módulo/tópico específico], me dê exemplos concretos de como aplicá-los dentro do Power BI — quais configurações, formatações ou recursos específicos da ferramenta usar."

3. "Resuma os princípios centrais de storytelling with data aplicados a um dashboard de [área de negócio, ex: vendas, RH, financeiro]."

4. "Dado este conjunto de KPIs [liste os KPIs], sugira qual tipo de visual do Power BI melhor representa cada um, seguindo os princípios de decluttering e atributos pré-atentivos."

5. "Explique a diferença entre um título descritivo e um título 'ativo' (funcional), e me dê 3 exemplos de como reescrever títulos genéricos de dashboards em títulos que já comuniquem o insight principal."

6. "Como o conceito de 'Big Idea' se traduz na criação do título e da estrutura de páginas de um relatório no Power BI?"

7. "Revise a descrição deste dashboard [descreva ou cole um print] e aponte 3 melhorias baseadas nos princípios de clareza visual e hierarquia de atenção."

---

## 🛠️ Ferramentas Utilizadas
- [NotebookLM](https://notebooklm.google.com/)
- GitHub
- Claude

## 👤 Autor
**Kauã Marques** — Desafio de Projeto DIO, curso de Power BI
