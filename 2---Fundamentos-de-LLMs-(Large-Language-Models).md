![](attachment/311bb8b55209fa837b834f3521b1a42b.png)

# 2. Módulo 1 – Fundamentos de LLMs e Arquiteturas de Agentes

## 2.1. Sumário do Módulo

Este módulo terá **2 horas de conteúdo total**, dividido em 5 tópicos:

Perfeito! Vamos **ajustar a seção de sumário do Módulo 1** conforme você solicitou, mantendo todo o resto intacto.

Segue o trecho atualizado em **Markdown**, para substituição **apenas da parte 2.1 (Sumário do Módulo)**:

---

## 2.1. Sumário do Módulo

Este módulo terá **2 horas de conteúdo total**, dividido em 5 tópicos:

1. **Como funcionam as LLMs: cliente → contexto → modelo** *(20 min)*
2. **Memória de curto e longo prazo em fluxos com LLMs** *(20 min)*
3. **Casos de uso reais: copilotos, atendimento, automações inteligentes** *(20 min)*
4. **Arquiteturas de agentes: autônomos, reativos, deliberativos, multiagente coordenado** *(20 min)*
5. **Exercício prático: identificação de padrões arquiteturais em soluções reais (CrewAI, copilotos etc.)** *(30 min)*

---

## 2.2. Tópico 1 – Como funcionam as LLMs: cliente → contexto → modelo

### 2.2.1. Visão geral

As **LLMs (Large Language Models)**, como GPT, Claude, Mixtral ou LLaMA, são modelos gigantescos de linguagem treinados para prever a próxima palavra ou token em um texto. Mas na prática, o fluxo de uso de um LLM é mais estruturado do que apenas “gerar texto”.

Para criar **aplicações reais**, você precisa entender o ciclo **cliente → contexto → modelo**. Essa visão ajuda a planejar sistemas robustos e preparar **prompting**, **memória de conversação** e **recuperação de contexto (RAG)** de forma clara.

---

### 2.2.2. O ciclo básico: Cliente → Contexto → Modelo

Vamos dividir em partes:

#### a) Cliente (User / App)

* Ponto de entrada do usuário ou sistema.
* Pode ser um app web, um chatbot, uma API, um agente autônomo.
* Define o **objetivo da interação** (ex.: responder pergunta, gerar código, escrever email).

**Exemplo prático:**

> Usuário pergunta no app: "Qual é o melhor framework para construir agentes inteligentes em Python?"

---

#### b) Contexto

* Toda a **informação adicional** que você envia junto da pergunta para ajudar o modelo a responder melhor.
* Pode incluir:

  * Histórico da conversa
  * Instruções especiais
  * Documentos relevantes (em RAG)
  * Dados do usuário

**Por que é importante?**

* Modelos não têm memória contínua (fora do prompt).
* Tudo que ele "sabe" no momento vem **do contexto injetado**.

**Exemplo prático:**

```json
{
  "history": [
    {"role": "user", "content": "Olá! Preciso de dicas sobre IA generativa."},
    {"role": "assistant", "content": "Claro! Sobre qual aspecto você quer falar?"}
  ],
  "question": "Qual é o melhor framework para construir agentes inteligentes em Python?"
}
```

---

#### c) Modelo

* A chamada ao LLM propriamente dita.
* Recebe um prompt (texto grande estruturado) e devolve uma **resposta gerada**.
* O resultado depende do prompt, do sistema utilizado (ex.: OpenAI, Anthropic, Ollama) e das configurações:

  * **Temperatura** (criatividade vs precisão)
  * **Max tokens** (limite de comprimento)
  * **Top-p**, **frequency penalty**, etc.

**Fluxo mínimo:**

```
INPUT → [Prompt com contexto] → Modelo → OUTPUT
```

---

### 2.2.3. Diagrama conceitual

```
+---------+          +------------+          +---------+
| Cliente |  ----->  |  Contexto  |  ----->  |  Modelo |
+---------+          +------------+          +---------+
       |                                        |
       |<--------------- Resposta --------------|
```

---

### 2.2.4. Aplicação prática: Construindo um prompt

Quando você programa uma integração com LLMs, geralmente monta algo assim:

```
Sistema: Você é um assistente especializado em IA generativa.
Usuário: Qual é o melhor framework para agentes?
```

Em código (exemplo em Python com OpenAI):

```python
messages = [
    {"role": "system", "content": "Você é um assistente especializado em IA generativa."},
    {"role": "user", "content": "Qual é o melhor framework para agentes?"}
]
response = client.chat.completions.create(
    model="gpt-4o",
    messages=messages
)
```

**Pontos importantes:**

* O “system prompt” define tom, estilo, regras.
* O histórico do usuário mantém o **contexto conversacional**.

---

### 2.2.5. A importância de controlar o contexto

* Cada chamada ao modelo **custa tokens** (portanto, dinheiro e latência).
* Contexto mal feito → respostas ruins.
* Contexto bem planejado → respostas relevantes e personalizadas.

**Boas práticas:**

* Resumir histórico para economizar tokens.
* Usar RAG para buscar documentos externos.
* Limitar instruções redundantes.
* Padronizar prompts com **templates bem definidos**.

---

### 2.2.6. Como isso se conecta a agentes e RAG?

* Agentes inteligentes **automatizam** o ciclo Cliente → Contexto → Modelo → Ação.
* Em RAG, você **recupera dados externos** para enriquecer o contexto antes da chamada ao modelo.
* Ferramentas como **CrewAI** ou **Langflow** implementam pipelines para gerenciar esse fluxo com facilidade.

---

### 2.2.7. Resumão do Tópico

✅ Cliente → define objetivo
✅ Contexto → fornece informação ao modelo
✅ Modelo → gera resposta com base no contexto

> **Dica profissional:** Dominar o design do **prompt com contexto** é a principal habilidade para quem quer construir **produtos de IA generativa** que funcionam de verdade.

---

### 2.2.8. Exercício sugerido

**Tempo estimado:** 10–15 minutos

1. Escreva um system prompt claro para um assistente jurídico.
2. Crie 3 mensagens de histórico com perguntas e respostas.
3. Modele a entrada final para enviar ao LLM.
4. Analise como mudaria a resposta se retirasse o histórico.

> **Objetivo:** Entender o impacto real do **contexto** na qualidade da resposta.

---

### 2.2.9. Conclusão do Tópico

Dominar o ciclo **Cliente → Contexto → Modelo** é o primeiro passo para construir **qualquer solução baseada em LLMs**, seja um **chatbot simples** ou um **agente complexo com RAG**.

Este conhecimento vai te ajudar a **pensar como um arquiteto de IA** – organizando dados, prompts e chamadas de forma eficiente e estratégica.




