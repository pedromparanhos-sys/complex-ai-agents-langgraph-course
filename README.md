# LangGraph Complete Course for Beginners – Complex AI Agents with Python

Status: **Concluído / Completed** ✅

Este repositório reúne todo o material desenvolvido durante o curso *LangGraph Complete Course for Beginners – Complex AI Agents with Python*, cobrindo desde os fundamentos de grafos de estado até a construção de agentes de IA completos com ferramentas, memória e recuperação de documentos (RAG).

Um relatório visual do projeto está disponível em [`portfolio-report.html`](portfolio-report.html).

## Conteúdo do repositório

```
├── Graphs/          # Fundamentos do LangGraph (5 notebooks)
├── Exercises/        # Exercícios práticos de fixação (5 notebooks)
├── Agents/           # Agentes de IA completos (5 scripts Python)
└── requirements.txt  # Dependências do projeto
```

### `Graphs/` — Fundamentos de StateGraph

| Notebook | Conceito |
|---|---|
| `Hello_Word.ipynb` | Primeiro grafo: um único nó, entrada e saída |
| `Multiple_Inputs.ipynb` | Estado com múltiplos campos de entrada |
| `Sequential_Agent.ipynb` | Encadeamento de nós em sequência |
| `Conditional_Agent.ipynb` | Roteamento condicional entre nós (`add_conditional_edges`) |
| `Looping.ipynb` | Laços dentro do grafo até uma condição de parada |

### `Exercises/` — Prática guiada

Cinco exercícios que reforçam os conceitos acima, culminando em `Exercise_Graph5.ipynb`: um jogo de adivinhação de números onde o agente refina o intervalo de busca a cada tentativa usando arestas condicionais e loop.

### `Agents/` — Agentes de IA completos

| Script | O que faz |
|---|---|
| `Agent_Bot.py` | Chatbot simples com histórico de conversa e log salvo em `logging.txt` |
| `Memory_Agent.py` | Agente conversacional com memória de curto prazo entre turnos |
| `ReAct.py` | Agente ReAct com *tool calling* (soma, subtração, multiplicação) via `ToolNode` e roteamento condicional |
| `Drafter.py` | Agente de redação com *human-in-the-loop*: atualiza e salva documentos de texto a partir de instruções do usuário |
| `RAG_Agent.py` | Agente de Retrieval-Augmented Generation: indexa `Stock_Market_Performance_2024.pdf` em uma vector store ChromaDB e responde perguntas citando trechos do documento |

## Tecnologias utilizadas

- **[LangGraph](https://github.com/langchain-ai/langgraph)** — orquestração de agentes como grafos de estado
- **[LangChain](https://github.com/langchain-ai/langchain)** — abstrações de LLM, tools e document loaders
- **OpenAI GPT-4o** — modelo de linguagem usado em todos os agentes
- **ChromaDB** — vector store para o agente de RAG
- **PyPDF** — carregamento e chunking de documentos PDF

## Principais conceitos aprendidos

- Modelagem de estado com `TypedDict` e `Annotated`
- Nós, arestas simples e arestas condicionais (`add_conditional_edges`)
- Loops controlados dentro de um grafo
- *Tool calling* e `ToolNode` para dar ferramentas a um LLM
- Padrão ReAct (raciocínio + ação) para agentes autônomos
- Fluxos *human-in-the-loop*
- Pipeline de RAG: carregamento de PDF → chunking → embeddings → retrieval → geração com citação de fontes
- Persistência de memória/conversa entre execuções

## Como executar

1. Crie e ative um ambiente virtual Python.
2. Instale as dependências:
   ```bash
   pip install -r requirements.txt
   ```
3. Crie um arquivo `.env` na raiz do projeto com sua chave da OpenAI:
   ```
   OPENAI_API_KEY=sua-chave-aqui
   ```
4. Execute qualquer agente diretamente, por exemplo:
   ```bash
   python Agents/ReAct.py
   ```
   Ou abra os notebooks de `Graphs/` e `Exercises/` no Jupyter/VS Code.

> Nota: `RAG_Agent.py` gera um índice ChromaDB local a partir do PDF incluído; esses arquivos de índice não são versionados (ver `.gitignore`) e são recriados a cada execução.

---

Projeto de estudo pessoal, desenvolvido como parte do curso *LangGraph Complete Course for Beginners – Complex AI Agents with Python*.
