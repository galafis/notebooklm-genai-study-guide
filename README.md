# Miniguia de Estudos: IA Generativa e LLMs com NotebookLM

> Projeto do Bootcamp **Bradesco - GenAI & Dados** na [DIO](https://www.dio.me/)  
> Autor: **Gabriel Demetrios Lafis** | [LinkedIn](https://www.linkedin.com/in/gabriel-demetrios-lafis/) | [GitHub](https://github.com/galafis)

---

## 1. Contexto e Objetivos

Este projeto utiliza o **Google NotebookLM** como ferramenta de aprendizagem ativa para aprofundar conhecimentos em **Inteligencia Artificial Generativa, Large Language Models (LLMs) e suas aplicacoes no mercado financeiro**.

### Objetivos de Estudo
- Compreender os fundamentos e a arquitetura dos LLMs (Transformers, atencao, tokenizacao)
- Explorar aplicacoes praticas de IA Generativa no setor financeiro (deteccao de fraudes, analise de risco, chatbots)
- Analisar desafios eticos e tecnicos no desenvolvimento de LLMs
- Investigar o impacto dos LLMs na transformacao digital de instituicoes financeiras
- Criar um conjunto de prompts reutilizaveis para futuras revisoes

---

## 2. Curadoria de Fontes

Foram selecionadas 5 fontes abertas para upload no NotebookLM:

| # | Fonte | Tipo | Link |
|---|-------|------|------|
| 1 | "Attention Is All You Need" - Vaswani et al. (2017) | Paper (PDF) | [arXiv](https://arxiv.org/abs/1706.03762) |
| 2 | Google AI - Introduction to Large Language Models | Artigo | [Google Cloud](https://cloud.google.com/ai/llms) |
| 3 | BCB - Inteligencia Artificial no Sistema Financeiro | Relatorio | [Banco Central](https://www.bcb.gov.br/) |
| 4 | "A Survey of Large Language Models" - Wayne Xin Zhao et al. | Paper (PDF) | [arXiv](https://arxiv.org/abs/2303.18223) |
| 5 | OECD - AI in Finance | Relatorio | [OECD](https://www.oecd.org/finance/artificial-intelligence-machine-learning-big-data-in-finance.htm) |

---

## 3. Engenharia de Prompts e Cicatrizes

### 3.1 Perguntas Estrategicas Elaboradas

| # | Prompt | Objetivo |
|---|--------|----------|
| 1 | "Resuma os principais conceitos do mecanismo de atencao em Transformers, comparando self-attention com multi-head attention" | Compreensao tecnica da arquitetura |
| 2 | "Quais sao as aplicacoes praticas de LLMs no setor bancario brasileiro? Cite exemplos com referencias das fontes" | Aplicacao no contexto financeiro |
| 3 | "Compare os desafios de alucinacao e vies em LLMs. Como instituicoes financeiras podem mitigar esses riscos?" | Analise critica de riscos |
| 4 | "Crie um glossario com os 15 termos mais importantes sobre LLMs mencionados nas fontes" | Organizacao do conhecimento |
| 5 | "Elabore um roteiro de estudo de 5 dias sobre IA Generativa para um cientista de dados" | Aplicacao pratica pessoal |

### 3.2 Variacoes de Prompts Testadas

**Prompt Original:** "Explique LLMs"  
**Problema:** Resposta muito generica, sem profundidade  

**Variacao 1:** "Explique LLMs com base exclusivamente nas fontes carregadas"  
**Resultado:** Melhor, mas ainda superficial  

**Variacao 2:** "Com base nas fontes, explique a arquitetura Transformer dos LLMs, incluindo: (a) mecanismo de atencao, (b) processo de treinamento, (c) limitacoes conhecidas. Cite as referencias."  
**Resultado:** Resposta estruturada, com citacoes das fontes e profundidade tecnica adequada

### 3.3 Dificuldades Encontradas (Troubleshooting)

| Problema | Solucao |
|----------|--------|
| Respostas muito genericas | Adicionar restricoes e estrutura ao prompt (bullet points, topicos obrigatorios) |
| Falta de citacao das fontes | Incluir "cite as referencias" ou "com base nas fontes carregadas" |
| Mistura de informacoes externas | Usar "exclusivamente com base nos documentos fornecidos" |
| Glossario incompleto | Especificar numero minimo de termos e pedir organizacao alfabetica |

---

## 4. Miniguia de Estudo (Entrega Final)

### 4.1 Resumos Estruturados

#### O que sao LLMs?
Modelos de linguagem de grande escala (LLMs) sao redes neurais profundas baseadas na arquitetura Transformer, treinados em grandes volumes de dados textuais. Eles realizam tarefas como geracao de texto, traducao, sumarizacao, analise de sentimentos e geracao de codigo.

#### Arquitetura Transformer
- **Self-Attention:** Permite que o modelo avalie a relevancia de cada palavra em relacao as demais na sequencia
- **Multi-Head Attention:** Multiplica as "cabecas" de atencao para capturar diferentes padroes linguisticos
- **Treinamento:** Pre-treinamento em grandes corpora + fine-tuning para tarefas especificas
- **RLHF:** Reinforcement Learning from Human Feedback para alinhamento com preferencias humanas

#### LLMs no Setor Financeiro
- **Deteccao de fraudes:** Analise de padroes anomalos em transacoes em tempo real
- **Atendimento ao cliente:** Chatbots inteligentes com compreensao de linguagem natural
- **Analise de risco:** Processamento de documentos e relatorios para avaliacao de credito
- **Compliance:** Monitoramento automatizado de regulacoes e normas
- **Geracao de relatorios:** Sumarizacao automatica de dados financeiros

#### Desafios e Riscos
- **Alucinacoes:** Geracao de informacoes falsas ou inventadas
- **Vies:** Reproducao de preconceitos presentes nos dados de treinamento
- **Privacidade:** Riscos de exposicao de dados sensiveis
- **Custo computacional:** Alto consumo de recursos para treinamento e inferencia
- **Regulacao:** Necessidade de frameworks eticos e legais

### 4.2 Glossario de Conceitos

| Termo | Definicao |
|-------|----------|
| **Attention Mechanism** | Mecanismo que permite ao modelo ponderar a importancia de diferentes partes da entrada |
| **Fine-tuning** | Ajuste de um modelo pre-treinado para uma tarefa especifica |
| **Hallucination** | Geracao de conteudo falso ou inventado pelo modelo |
| **LLM** | Large Language Model - modelo de linguagem de grande escala |
| **NLP** | Natural Language Processing - processamento de linguagem natural |
| **RLHF** | Reinforcement Learning from Human Feedback - tecnica de alinhamento |
| **Self-Attention** | Mecanismo onde cada token avalia sua relacao com todos os outros tokens |
| **Token** | Unidade basica de texto processada pelo modelo |
| **Transformer** | Arquitetura de rede neural base dos LLMs modernos |
| **Zero-shot** | Capacidade do modelo de realizar tarefas sem exemplos previos |
| **Few-shot** | Aprendizado com poucos exemplos fornecidos no prompt |
| **Prompt Engineering** | Tecnica de elaboracao de instrucoes para otimizar respostas de LLMs |
| **RAG** | Retrieval-Augmented Generation - combinacao de busca com geracao |
| **Temperature** | Parametro que controla a aleatoriedade das respostas |
| **Embedding** | Representacao numerica (vetorial) de texto para processamento por modelos |

### 4.3 Prompts Reutilizaveis

```
# Prompt 1 - Resumo Tecnico
"Com base nas fontes, resuma [TOPICO] em 5 pontos principais, incluindo definicoes tecnicas e exemplos praticos. Cite as referencias."

# Prompt 2 - Comparacao
"Compare [CONCEITO_A] com [CONCEITO_B] utilizando as fontes fornecidas. Apresente em formato de tabela com criterios: definicao, aplicacao, vantagens e limitacoes."

# Prompt 3 - Aplicacao Pratica
"Como [TECNOLOGIA] pode ser aplicada em [SETOR/CONTEXTO]? Forneça 3 casos de uso detalhados com base nas fontes."

# Prompt 4 - Glossario Tematico
"Crie um glossario com os [N] termos mais importantes sobre [TEMA] mencionados nas fontes. Organize em ordem alfabetica com definicoes concisas."

# Prompt 5 - Roteiro de Estudo
"Elabore um plano de estudo de [N] dias sobre [TEMA], com objetivos diarios, leituras recomendadas das fontes e exercicios praticos."

# Prompt 6 - Analise Critica
"Identifique os principais desafios e limitacoes de [TECNOLOGIA] segundo as fontes. Para cada desafio, sugira uma estrategia de mitigacao."
```

---

## 5. Tecnologias e Ferramentas Utilizadas

- **Google NotebookLM** - Plataforma de IA para criacao de cadernos tematicos
- **GitHub** - Versionamento e documentacao do projeto
- **Markdown** - Formatacao do README

---

## 6. Sobre o Autor

**Gabriel Demetrios Lafis** - Cientista de Dados com experiencia em Machine Learning, Deep Learning e IA Generativa (LLMs/RLHF). Atuacao no ciclo completo: ETL/ELT, modelagem preditiva, deploy, MLOps e monitoramento.

- [LinkedIn](https://www.linkedin.com/in/gabriel-demetrios-lafis/)
- [GitHub](https://github.com/galafis)
- [Credly](https://www.credly.com/users/gabriel-lafis)

---

## Licenca

Este projeto esta sob a licenca MIT. Veja o arquivo [LICENSE](LICENSE) para mais detalhes.

---

> Projeto desenvolvido como parte do Bootcamp **Bradesco - GenAI & Dados** na plataforma [DIO](https://www.dio.me/).
