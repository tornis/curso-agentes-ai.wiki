# Curso de AI Generativa, Agentes Inteligentes e RAG na Prática

**Foco em CrewAI, Langflow, A2A Protocol, MCP Servers, LiteLLM e Langfuse**

![](attachment/ca7e60e6d5e830a3a207f30554e743cb.png)

Olá! Seja bem vindo ao treinamento de AI Generativa, Agentes Inteligentes e RAG na prática. Esse treinamento aborda os seguintes tópicos: 

### **Módulo 1 – Fundamentos de LLMs e Arquiteturas de Agentes (2h)**

- Como funcionam as LLMs: cliente → contexto → modelo
    
- Memória de curto e longo prazo em fluxos com LLMs
    
- Casos de uso reais: copilotos, atendimento, automações inteligentes
    
- Arquiteturas de agentes: autônomos, reativos, deliberativos, multiagente coordenado
    
- **Exercício prático**: identificação de padrões arquiteturais em soluções reais (CrewAI, copilotos etc.)
    

---

### **Módulo 2 – Prompt Engineering e LLMs na Prática (3h)**

- Tipos de prompt: zero-shot, few-shot, chain-of-thought
    
- Técnicas de geração, classificação, extração e decisão com LLMs
    
- Templates com LangChain, Langflow e CrewAI
    
- Visão geral das APIs (OpenAI, Anthropic, Hugging Face)
    
- **Laboratório**: Criação de prompts para 3 tarefas específicas (resumo, classificação, question answering)
    

---

### **Módulo 3 – Orquestração com Langflow, N8N e WAHA (7h)**

- Criação de fluxos em Langflow com ferramentas, memória e agentes
    
- Conexão com arquivos externos (CSV, PDF, Web Search, APIs REST)
    
- N8N como orquestrador low-code: Webhooks, lógica condicional, notificações
    
- **Integração da WAHA API (WhatsApp)** com N8N e Langflow:
    
    - Gatilhos via mensagens de WhatsApp
        
    - Envio de respostas automáticas com base em LLMs
        
    - Conexão entre N8N → agente → resposta via WAHA API
        
- **Laboratório**: fluxo completo (usuário envia pergunta por WhatsApp → agente responde com N8N → resposta enviada automaticamente via WAHA)
    

---

### **Módulo 4 – Agentes Inteligentes com CrewAI (5h)**

- Agentes com papéis, objetivos, ferramentas e coordenação
    
- CrewAI com MCP Servers: controle de contexto, histórico e orquestração
    
- Protocolo A2A: comunicação entre múltiplos agentes
    
- **Laboratório**: Criação de agentes para cenário corporativo (RH + Fiscal, Jurídico + Atendimento)
    

---

### **Módulo 5 – RAG Eficiente e Aplicado (5h)**

- Conceito de RAG: por que usar e onde aplicar
    
- Embeddings e vetores: OpenAI, Cohere, Hugging Face (apresentação)
    
- Vetorização com ChromaDB/Qdrant + integração Langflow/CrewAI
    
- **Laboratório**: chatbot consultivo com base documental (ex: documentos PDFs)
    

---

### **Módulo 6 – Observabilidade e Roteamento com Langfuse + LiteLLM (2h)**

- Langfuse: rastreamento, logging e análise de fluxos
    
- LiteLLM: proxy inteligente com roteamento e cache de modelos
    
- Integração para controle de custo, fallback e monitoramento de uso
    
- **Laboratório**: monitoramento completo de um agente CrewAI com observabilidade e fallback
    

---

### **Módulo 7 – Projeto Final: Solução Completa com IA Generativa (20h)**

- Escolha de um desafio real: jurídico, helpdesk, fiscal, educação, suporte
    
- Planejamento: fontes → embeddings → prompts → agentes → retorno
    
- Montagem de workflow com:
    
    - Langflow (frontend e fluxo)
        
    - CrewAI (agentes coordenados)
        
    - N8N (orquestração e automações)
        
    - Vetorização com Qdrant ou ChromaDB
        
    - Observabilidade via Langfuse + LiteLLM
        
- **Fase de mentoria**: acompanhamento da implementação
    
- **Fase de apresentação**:
    
    - Demonstração técnica e análise da arquitetura
        
    - Diagnóstico de pontos de melhoria
        
    - Sugestões de evolução futura