# 🤖 Miniguia de Estudos — Fundamentos de IA e Machine Learning

> Projeto desenvolvido como parte do desafio da [DIO](https://www.dio.me/), explorando o **NotebookLM** como ferramenta de aprendizagem ativa e curadoria de conhecimento.

---

## 📌 Contexto e Objetivos

**Tema escolhido:** Fundamentos de Inteligência Artificial e Machine Learning  
**Nível:** Iniciante  
**Ferramenta principal:** Google NotebookLM  

### Objetivos de estudo

- **O1** — Compreender o que é IA e como ela se diferencia de Machine Learning e Deep Learning  
- **O2** — Identificar os tipos de aprendizado: supervisionado, não supervisionado e por reforço  
- **O3** — Entender o pipeline básico de um projeto de Machine Learning  
- **O4** — Conhecer aplicações reais de IA no cotidiano e no mercado de trabalho  
- **O5** — Usar o NotebookLM como ferramenta ativa de estudo, curadoria e geração de resumos  

---

## 📚 Curadoria de Fontes

Abaixo estão as 5 fontes abertas selecionadas e carregadas no NotebookLM:

| # | Título | Descrição | Link |
|---|--------|-----------|------|
| 1 | **Elements of AI** — University of Helsinki | Curso gratuito e aberto que cobre os fundamentos de IA de forma acessível e não técnica. Exportar páginas como PDF para upload. | [elementsofai.com](https://www.elementsofai.com) |
| 2 | **ML for Beginners** — Microsoft (GitHub) | Currículo open source com textos em Markdown sobre os principais conceitos de ML. Arquivos `.md` podem ser copiados diretamente. | [github.com/microsoft/ML-For-Beginners](https://github.com/microsoft/ML-For-Beginners) |
| 3 | **AI For Everyone** — Andrew Ng (Coursera) | Transcrições das aulas disponíveis para download. Cobre estratégia, terminologia e aplicações de IA para não-técnicos. | [coursera.org/learn/ai-for-everyone](https://www.coursera.org/learn/ai-for-everyone) |
| 4 | **Inteligência Artificial: Fundamentos e Aplicações** — UFRGS | Material didático em português sobre fundamentos de IA, disponível no repositório institucional da UFRGS. | [lume.ufrgs.br](https://lume.ufrgs.br) |
| 5 | **A Brief Introduction to Machine Learning** — MIT Press | Introdução concisa e acessível aos conceitos centrais de ML, com texto parcialmente aberto. | [mitpress.mit.edu](https://mitpress.mit.edu) |

---

## 🧪 Engenharia de Prompts e "Cicatrizes"

### Prompts de compreensão inicial

| Prompt | Objetivo |
|--------|----------|
| *"Explique a diferença entre Inteligência Artificial, Machine Learning e Deep Learning usando uma analogia simples."* | Entender a hierarquia entre os três conceitos |
| *"Quais são os 3 tipos de aprendizado de máquina? Dê um exemplo do mundo real para cada um."* | Fixar os tipos de aprendizado com exemplos concretos |
| *"O que é um modelo de ML e como ele aprende a partir dos dados?"* | Compreender o conceito central de modelo |

### Prompts de aprofundamento

| Prompt | Objetivo |
|--------|----------|
| *"Descreva as etapas de um projeto de Machine Learning do início ao fim, como se eu fosse um iniciante completo."* | Visualizar o pipeline completo de ML |
| *"Quais problemas do cotidiano já são resolvidos com IA hoje? Liste pelo menos 5 exemplos concretos."* | Conectar teoria com aplicações reais |
| *"O que é overfitting e por que ele é um problema em ML? Como evitá-lo?"* | Entender um dos conceitos mais importantes de ML |

### Prompts de revisão e fixação

| Prompt | Objetivo |
|--------|----------|
| *"Crie 5 perguntas de múltipla escolha sobre os fundamentos de ML para testar meu conhecimento."* | Autoavaliação ativa |
| *"Resuma os conceitos mais importantes das fontes carregadas em no máximo 10 tópicos."* | Síntese do material estudado |
| *"Quais são os termos técnicos essenciais de ML que um iniciante precisa conhecer? Monte um glossário."* | Geração de glossário personalizado |
| *"Compare aprendizado supervisionado e não supervisionado em uma tabela com exemplos, algoritmos típicos e casos de uso."* | Consolidação comparativa |

### Dificuldades encontradas (troubleshooting)

> *Esta seção deve ser preenchida durante o processo de estudo com o NotebookLM.*

- **Problema:** Respostas muito genéricas sem citar as fontes carregadas  
  **Solução:** Adicionar ao prompt: *"Baseie sua resposta exclusivamente nas fontes carregadas no notebook."*

- **Problema:** Glossário gerado com termos muito avançados  
  **Solução:** Adicionar ao prompt: *"Considere que o leitor é iniciante e nunca estudou IA antes. Use linguagem simples."*

- **Problema:** Resumos longos demais, difíceis de revisar  
  **Solução:** Limitar com: *"Resuma em no máximo 5 tópicos, com até 2 frases cada."*

---

## 📖 Miniguia de Estudo (Entrega Final)

### Resumo estruturado

#### O que é Inteligência Artificial?
Inteligência Artificial é um campo da ciência da computação dedicado a criar sistemas capazes de realizar tarefas que, normalmente, exigiriam inteligência humana — como reconhecer imagens, entender linguagem natural e tomar decisões. **Machine Learning** é uma subárea da IA onde os sistemas aprendem a partir de dados, sem serem explicitamente programados para cada situação. **Deep Learning** vai além, usando redes neurais com muitas camadas para aprender representações complexas, como reconhecimento de voz e visão computacional.

#### Os 3 tipos de aprendizado de máquina

| Tipo | Como funciona | Exemplo prático |
|------|--------------|-----------------|
| **Supervisionado** | Aprende com dados rotulados (entrada + resposta correta) | Filtro de spam, diagnóstico médico |
| **Não supervisionado** | Encontra padrões em dados sem rótulos | Segmentação de clientes, detecção de anomalias |
| **Por reforço** | Aprende por tentativa e erro com recompensas | AlphaGo, robôs autônomos |

#### Pipeline básico de um projeto de ML

```
1. Definição do problema
       ↓
2. Coleta e curadoria dos dados
       ↓
3. Exploração e limpeza dos dados
       ↓
4. Escolha e treinamento do modelo
       ↓
5. Avaliação do modelo
       ↓
6. Deploy e monitoramento
```

#### Aplicações reais de IA no cotidiano
- **Recomendações** — Netflix, Spotify e YouTube sugerem conteúdo baseado no seu comportamento
- **Assistentes de voz** — Siri, Alexa e Google Assistant entendem linguagem natural
- **Saúde** — Modelos de ML auxiliam no diagnóstico de doenças a partir de exames de imagem
- **Finanças** — Detecção de fraudes em transações bancárias em tempo real
- **Transporte** — Veículos autônomos e otimização de rotas em apps como Waze

---

### 📝 Glossário

| Termo | Definição |
|-------|-----------|
| **Inteligência Artificial (IA)** | Campo da computação que cria sistemas capazes de realizar tarefas que normalmente exigem inteligência humana. |
| **Machine Learning (ML)** | Subcampo da IA onde algoritmos aprendem padrões a partir de dados, sem serem explicitamente programados para cada tarefa. |
| **Deep Learning** | Subcampo de ML baseado em redes neurais com múltiplas camadas, capaz de aprender representações muito complexas. |
| **Aprendizado supervisionado** | Tipo de ML onde o modelo aprende com dados rotulados (entrada + resposta correta). |
| **Aprendizado não supervisionado** | O modelo encontra padrões em dados sem rótulos, agrupando ou organizando as informações. |
| **Aprendizado por reforço** | O agente aprende por tentativa e erro, recebendo recompensas por boas ações e penalizações por más ações. |
| **Dataset** | Conjunto estruturado de dados usado para treinar, validar e testar um modelo de ML. |
| **Feature** | Variável de entrada usada pelo modelo para fazer previsões. Ex: idade, renda, histórico de compras. |
| **Modelo** | Representação matemática aprendida a partir dos dados, usada para fazer previsões ou decisões. |
| **Treinamento** | Processo de ajustar os parâmetros do modelo usando dados para que ele aprenda a tarefa desejada. |
| **Overfitting** | Quando o modelo aprende os dados de treino "de cor" e perde a capacidade de generalizar para dados novos. |
| **Algoritmo** | Conjunto de instruções matemáticas que define como o modelo aprende. Ex: regressão linear, árvore de decisão. |

---

### 🔁 Prompts reutilizáveis para revisões futuras

```
# Revisão geral
"Faça um quiz com 5 perguntas sobre os fundamentos de IA e ML baseado nas fontes carregadas."

# Analogias e simplificação
"Explique [conceito] usando uma analogia do dia a dia, sem termos técnicos."

# Comparação entre conceitos
"Compare [conceito A] e [conceito B] em uma tabela com definição, exemplo e quando usar cada um."

# Aplicação prática
"Dê 3 exemplos reais de empresas que usam [conceito] e como elas aplicam isso."

# Geração de resumo
"Resuma o capítulo sobre [tema] em no máximo 5 tópicos, com até 2 frases cada."

# Autoavaliação
"Crie 5 questões de múltipla escolha com gabarito sobre [tema] para eu testar meu aprendizado."
```

---

## 🛠️ Ferramentas utilizadas

- [Google NotebookLM](https://notebooklm.google.com/) — curadoria, resumos e geração de insights
- [GitHub](https://github.com/) — documentação e portfólio
- [DIO](https://www.dio.me/) — plataforma do desafio

---

*Projeto desenvolvido para o desafio de projeto da DIO — Explorando IA como Ferramenta de Aprendizagem Ativa.*
