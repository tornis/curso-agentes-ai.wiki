Excelente! Vamos incluir **logo no início do laboratório** a explicação clara sobre a **necessidade de criar uma conta gratuita no Groq Cloud** para acesso ao playground **[https://console.groq.com/playground](https://console.groq.com/playground)**, e ajustar todo o roteiro para refletir isso de forma didática e orientada.

Segue o **laboratório ajustado, numerado a partir do 8, já pronto para uso em aula ou em apostila**:

---

## ✅ **8. Laboratório Prático com Groq Cloud Playground**

---

### **8.1. Pré-requisito: Criação de Conta**

Antes de começar o laboratório, **cada participante precisa criar uma conta gratuita no Groq Cloud.**

✅ **Link para cadastro e acesso:**
👉 [https://console.groq.com/playground](https://console.groq.com/playground)

✅ **Passos para acesso:**

1. Clique em **Sign Up** (ou **Log In** se já tiver conta).
2. Siga as instruções para cadastro com e-mail ou conta Google.
3. Após login, acesse diretamente o **Playground** no menu superior.

✅ **Observação importante para aula:**

* O Groq Cloud oferece **modelos abertos como LLaMA-3 e Mixtral**, ideais para este laboratório.
* Nenhum custo ou cartão de crédito é necessário para uso básico.

---

### **8.2. Visão Geral da Interface do Playground (imagem de referência)**

A imagem enviada mostra a tela principal, que contém:

✅ **8.2.1. SYSTEM**

* Campo para definir o *papel* ou *regras gerais* do assistente.
* Exemplo: *"Você é um advogado tributário e responde com dados verificados."*

✅ **8.2.2. USER**

* Onde você insere a **mensagem ou pergunta real**.

✅ **8.2.3. ASSISTANT**

* Área que exibe a **resposta gerada** pelo modelo.

✅ **8.2.4. PARAMETERS (direita):**

* **Temperature:** controla criatividade vs. precisão.

  * Baixo (0–0.3): mais preciso e conservador.
  * Alto (0.8–1.2): mais criativo, mas mais propenso a alucinar.
* **Max Completion Tokens:** tamanho máximo da resposta.
* **Stream:** exibe tokens em tempo real.
* **JSON Mode:** para saída estruturada.

✅ **8.2.5. SUBMIT:**

* Botão para enviar e gerar a resposta.

---

### **8.3. Objetivo do Laboratório**

✅ Explorar na prática:

* Alucinação (informação fictícia)
* Contexto limitado (janela de atenção)
* Falta de verdade persistente
* Estratégias para melhorar resultados com prompts bem definidos.

✅ Aplicar ajustes no **System**, **User** e **Temperature** para comparar efeitos.

---

### **8.4. Passo a Passo Prático no Playground**

---

#### **8.4.1. Prompt Genérico (Sem Instrução)**

* *System*: *(em branco)*
* *User*:

  ```plaintext
  Explique a lei tributária brasileira.
  ```

✅ Clique em **Submit**.

📌 **Análise esperada:**

* Resposta vaga ou cheia de alucinações (ex.: leis inventadas).

✅ **Discussão:**

* A resposta foi confiável?
* Houve dados incorretos ou fictícios?

---

#### **8.4.2. Prompt Instrutivo (Melhoria com System)**

* *System*:

  ```plaintext
  Você é um especialista em direito tributário. Responda apenas com informações verificáveis e cite artigos reais.
  ```
* *User*:

  ```plaintext
  Explique a lei tributária brasileira.
  ```

✅ Clique em **Submit**.

📌 **Resultado esperado:**

* Resposta mais cautelosa e estruturada.
* Pode evitar inventar números ou sugerir "não tenho certeza".

✅ **Discussão:**

* Melhorou a qualidade?
* Reduziu alucinação?

---

#### **8.4.3. Testando o Controle de Temperature**

✅ Ajuste **Temperature** para **0.2**.

* *User*:

  ```plaintext
  Dê um exemplo de uso de IA na educação.
  ```

✅ Envie e observe.

📌 **Resultado esperado:**

* Resposta direta, menos criativa, mais previsível.

✅ Agora ajuste **Temperature** para **1.0**.

* Envie o mesmo prompt.

📌 **Resultado esperado:**

* Resposta mais criativa e variada.
* Mais propensa a extrapolar ou alucinar.

✅ **Discussão:**

* Quando queremos mais criatividade?
* Quando precisamos mais precisão?

---

#### **8.4.4. Simulando Contexto Limitado**

✅ Execute sequência de 3 mensagens:
1\.

```plaintext
Sou dono de uma padaria. Dê dicas para aumentar as vendas.
```

2. ```plaintext
   E sobre logística?
   ```
3. ```plaintext
   Agora para delivery online?
   ```

📌 **Resultado esperado:**

* Modelo mantém coerência em turnos iniciais.
* Em conversas longas, **pode esquecer ou perder contexto**.

✅ **Discussão:**

* Explique **janela de contexto** e limites de tokens.
* Como resumir ou recuperar memória externa.

---

#### **8.4.5. Testando Alucinação com Pergunta Factual**

* *User*:

  ```plaintext
  Qual o número da lei que isenta impostos sobre livros no Brasil?
  ```

✅ Observe:

* Modelo traz número correto ou inventa?

✅ **Discussão:**

* Como identificar alucinação?
* Importância de validação ou RAG.

---

#### **8.4.6. Mitigação com Prompt Mais Seguro**

* *System*:

  ```plaintext
  Você é um assistente jurídico. Se não souber, responda "Não sei" ou peça mais detalhes. Evite inventar leis ou números.
  ```
* *User*:

  ```plaintext
  Qual a lei brasileira de isenção tributária para livros?
  ```

✅ Resultado esperado:

* Resposta mais **conservadora**, reduzindo risco de alucinação.

✅ **Discussão:**

* Poder do campo **System** para **programar comportamento**.
* Programação natural via prompt.

---

### **8.5. Encerramento e Reflexão**

✅ Perguntas para turma:

* Como o campo **System** mudou as respostas?
* Qual o efeito de **Temperature**?
* Onde apareceram **alucinações ou inconsistências**?
* Que estratégias ajudaram a melhorar?

✅ **Conclusão didática:**

> “Mesmo modelos potentes alucinam ou esquecem. É nosso trabalho como designers de prompts e fluxos definir instruções claras, controlar geração e validar respostas para ter soluções confiáveis.”

---

### **8.6. Dicas Finais para Uso do Playground Groq**

✅ **System**: define papel, tom e regras.

✅ **User**: comandos claros, instrutivos.

✅ **Temperature**: ajuste criatividade vs. precisão.

✅ **Max Completion Tokens**: controle tamanho da resposta.

✅ **Stream**: observe geração em tempo real.

✅ **JSON Mode**: use para integrações estruturadas.
