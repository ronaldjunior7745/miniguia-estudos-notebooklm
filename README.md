# 📘 Miniguia de Estudos: Fundamentos de LLMs e Engenharia de Prompts

## 🎯 Contexto e Objetivos
Este repositório foi criado como parte de um Desafio de Projeto na plataforma **DIO (Digital Innovation One)**. O objetivo principal deste material é consolidar o conhecimento adquirido sobre o funcionamento interno de **Modelos de Linguagem Grandes (LLMs)**, seus desafios técnicos/éticos e as principais técnicas de **Engenharia de Prompts** para otimização de resultados.

O caderno temático estruturado no **NotebookLM** visa servir como um guia de consulta rápida para o desenvolvimento de prompts mais eficientes, mitigar alucinações e compreender como a IA processa textos em tarefas cotidianas e corporativas.

---

## 📚 Curadoria de Fontes
Para abastecer a base de conhecimento do NotebookLM, foram selecionadas as seguintes fontes abertas e artigos de referência sobre IA Generativa:

1. **[Artigo] Attention Is All You Need (Vaswani et al., 2017)**: O artigo científico base que introduziu a arquitetura Transformer, fundação de todos os LLMs modernos.
2. **[Guia] Prompt Engineering Guide (DAIR.AI)**: Repositório aberto contendo a documentação das principais técnicas de prompts (Zero-shot, Few-shot, CoT).
3. **[Relatório] Scaling Laws for Neural Language Models (OpenAI/Kaplan et al.)**: Estudo que detalha a relação entre parâmetros, dados de treino e capacidade computacional.
4. **[Manual] Práticas de IA Responsável e Ética (Google AI)**: Documentação sobre tratamento de dados, privacidade diferencial e mitigação de vieses.

---

## 🧠 Engenharia de Prompts e "Cicatrizes" (Troubleshooting)

Durante a interação com a IA para a criação deste guia, foram testadas diferentes abordagens de prompts. Abaixo está o registro dos testes, erros e soluções encontradas no processo:

### ❌ Teste Inicial (Prompt Vago / Zero-shot Ineficiente)
*   **Prompt enviado:** *"Me fala sobre os componentes de um prompt."*
*   **Resposta da IA:** Gerou um texto genérico em parágrafos longos, misturando conceitos de código de programação com prompts de comandos de terminal, sem focar em IA Generativa.
*   **Dificuldade encontrada:** O modelo alucinou o contexto porque a palavra "prompt" é ambígua fora do escopo de IA.

### 🎯 Teste Avançado (Role Prompting + Formato de Saída)
*   **Prompt enviado:** *"Aja como um especialista em Engenharia de Prompts. Explique quais são os 4 componentes estruturais de um prompt de alta qualidade para LLMs. Formate a resposta usando uma lista em tópicos claros e use negrito nos termos principais."*
*   **Resposta da IA:** Dividiu perfeitamente a resposta em: Contexto, Instrução, Conteúdo de Suporte e Formato de Saída, exatamente como exigido no escopo técnico.
*   **Lição aprendida ("Cicatriz"):** Delimitar a *persona* (Role) e exigir explicitamente o formato visual (tópicos, JSON, tabelas) economiza tokens e elimina respostas redundantes ou fora do escopo.

---

## 📖 Miniguia de Estudo (Entrega Final)

### 1. Resumos Estruturados do Assunto

#### A. Escalabilidade e Parâmetros
A escalabilidade dos LLMs baseia-se nas **Leis de Escala**, demonstrando que o desempenho melhora à medida que aumentamos os **parâmetros** (conexões matemáticas do modelo), o volume de **dados de treinamento** e o **poder computacional**. O principal gargalo atual é o altíssimo custo financeiro e o grande consumo de energia gerado pelos data centers.

#### B. Funcionamento e Limitações
Os LLMs não pensam como humanos; eles funcionam calculando **probabilidades estatísticas** para prever o próximo **token** (unidades básicas de texto, como palavras ou pedaços de palavras). A memória de curto prazo do modelo durante o chat é limitada pela sua **janela de contexto**. Duas grandes falhas desses modelos são as **alucinações** (inventar dados falsos com tom convincente) e a reprodução de **vieses** ou dados sensíveis presentes na internet.

#### C. O Poder dos Prompts
A **Engenharia de Prompts** permite extrair resultados muito mais personalizados e relevantes da IA sem necessidade de reprogramar o modelo. O uso de instruções claras e o emprego de técnicas estruturadas ditam diretamente a direção e a qualidade do conteúdo gerado.

---

### 2. Glossário de Conceitos-Chave

*   **LLM (Large Language Model):** Grandes modelos de inteligência artificial treinados em redes neurais para compreender e gerar texto em linguagem natural.
*   **Token:** A menor unidade de texto que uma IA consegue processar. Pode ser uma palavra inteira, uma sílaba ou um caractere.
*   **Janela de Contexto:** O limite máximo de tokens que o modelo consegue ler e reter na memória simultaneamente em uma única interação.
*   **Alucinação:** Fenômeno onde a IA gera uma resposta factualmente incorreta, falsa ou inventada, mas com aparência de verdade.
*   **Zero-shot Prompting:** Fazer um pedido direto à IA sem fornecer nenhum exemplo prévio de resposta esperada.
*   **Few-shot Prompting:** Técnica de incluir exemplos explícitos de "entrada e saída" dentro do prompt para guiar o formato da resposta do modelo por analogia.
*   **Chain of Thought (Cadeia de Pensamento):** Técnica de prompt que força a IA a explicar seu raciocínio lógico passo a passo antes de entregar o resultado final.

---

### 3. Prompt Book: Templates Reutilizáveis

#### 🛠️ Template 1: Resumos Técnicos (Zero-shot Avançado)
> **Contexto:** Você é um professor universitário didático e focado em engenharia de dados.
> **Tarefa:** Resuma o texto fornecido abaixo, focando exclusivamente nos conceitos técnicos e arquitetura.
> **Restrição:** Remova metáforas e use no máximo 3 parágrafos curtos.
> **Texto:** [Insira seu texto aqui]

#### 🛠️ Template 2: Padronização de Dados (Few-shot)
> **Instrução:** Classifique o sentimento da avaliação do cliente em POSITIVO, NEGATIVO ou NEUTRO e extraia o produto. Siga estritamente o formato dos exemplos abaixo.
> 
> **Exemplo 1:**
> Entrada: "O celular chegou rápido e a bateria dura muito, adorei."
> Saída: { "produto": "celular", "sentimento": "POSITIVO" }
> 
> **Exemplo 2:**
> Entrada: "O notebook veio com a tela riscada e trava toda hora."
> Saída: { "produto": "notebook", "sentimento": "NEGATIVO" }
> 
> **Entrada Atual:** [Insira o texto do cliente aqui]
> **Saída:**

#### 🛠️ Template 3: Resolução de Problemas Complexos (Chain of Thought)
> **Tarefa:** Analise o seguinte problema de lógica/negócios e determine a melhor estratégia de solução.
> **Instrução:** Antes de me dar a resposta final, pense e escreva explicitamente o seu raciocínio passo a passo, dividindo a análise em: 1) Diagnóstico do problema, 2) Opções de solução e 3) Veredito final fundamentado.
> **Problema:** [Insira a situação complexa aqui]

---
Desafio desenvolvido para a comunidade DIO. Pratique a aprendizagem ativa! 🚀
