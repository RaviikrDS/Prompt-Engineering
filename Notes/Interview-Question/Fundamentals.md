
---

# 🔹 1. What is **Prompt Engineering**?

### 🎤 Interview Answer

> *Prompt Engineering is the practice of designing and optimizing inputs to an LLM so that it produces accurate, reliable, and task-specific outputs. It involves structuring instructions, context, and examples to guide the model’s reasoning and behavior.*

### 📌 Example

> For example, adding role instructions like *“You are a financial analyst”* and asking for structured output significantly improves response quality.

### 💡 Practical Insight

> It’s a lightweight alternative to fine-tuning and is often the **first optimization step** in GenAI systems.

---

# 🔹 2. Why are prompts important for **LLMs**?

### 🎤 Interview Answer

> *LLMs don’t understand intent implicitly; they respond purely based on the prompt. Prompts act as the interface between human intent and model behavior, defining task scope, tone, format, and constraints.*

### 📌 Example

> Asking *“Summarize this text”* vs *“Summarize in 3 bullet points for a non-technical audience”* produces very different outputs.

### 💡 Practical Insight

> Poor prompts lead to hallucinations, while good prompts significantly improve accuracy without changing the model.

---

# 🔹 3. What are the key components of a **good prompt**?

### 🎤 Interview Answer

> *A good prompt typically includes four components: clear instructions, relevant context, examples when needed, and explicit output constraints.*

### 📌 Example

```
Role: You are a legal assistant
Task: Summarize the document
Constraints: Use only provided text
Output: Bullet points
```

### 💡 Practical Insight

> The more complex the task, the more structured the prompt should be.

---

# 🔹 4. Difference between **prompt** and **instruction**?

### 🎤 Interview Answer

> *An instruction is a specific directive like “summarize” or “classify,” while a prompt is the complete input that includes instructions, context, role definition, and output format.*

### 📌 Example

* Instruction: *“Translate this text”*
* Prompt: *“You are a professional translator. Translate the following text into formal French and preserve meaning.”*

### 💡 Practical Insight

> Instructions are a subset of prompts, not a replacement.

---

# 🔹 5. What is **prompt sensitivity**?

### 🎤 Interview Answer

> *Prompt sensitivity refers to the phenomenon where small changes in wording, structure, or ordering of a prompt lead to significantly different model outputs.*

### 📌 Example

> “Explain briefly” vs “Explain in detail with examples” changes response depth.

### 💡 Practical Insight

> This is why prompt versioning and testing are essential in production systems.

---

# 🔹 6. How does **temperature** affect prompt responses?

### 🎤 Interview Answer

> *Temperature controls randomness in model output. Lower temperature makes responses more deterministic and factual, while higher temperature increases creativity and variability.*

### 📌 Example

* Temperature = 0.2 → factual QA
* Temperature = 0.8 → creative writing

### 💡 Practical Insight

> In enterprise systems, temperature is usually kept low to reduce hallucinations.

---

# 🔹 7. What is **token limit**, and how does it affect prompts?

### 🎤 Interview Answer

> *The token limit defines how much text the model can process as input and output combined. If the prompt exceeds this limit, the model may truncate context or lose critical information.*

### 📌 Example

> In RAG systems, long documents must be chunked to fit within the context window.

### 💡 Practical Insight

> Effective prompt design balances context richness with token efficiency.

---

# 🔹 8. Why do LLMs sometimes **hallucinate** even with good prompts?

### 🎤 Interview Answer

> *LLMs hallucinate because they generate probabilistic text rather than retrieving verified facts. If the model lacks sufficient context or grounding, it may confidently generate incorrect information.*

### 📌 Example

> Asking about niche or outdated topics without providing context often leads to fabricated answers.

### 💡 Practical Insight

> Hallucinations are reduced by grounding prompts with context, using RAG, lowering temperature, and instructing the model to say “I don’t know” when unsure.

---

# 🏆 Final Interview Power Summary (30 Seconds)

> *Prompt Engineering is about precisely guiding LLM behavior through well-structured inputs. Prompts matter because they define task intent, scope, and constraints. Good prompts include clear instructions, context, examples, and output formatting. Prompt sensitivity requires careful testing, temperature controls randomness, token limits affect context handling, and hallucinations occur due to probabilistic generation, which can be mitigated using grounding and retrieval techniques.*

---

## 🚀 Want Next?

I can:

* 🎤 Simulate **live interviewer follow-ups**
* 🧠 Provide **trap questions & best answers**
* 📋 Convert this into a **spoken rehearsal script**
* 💼 Prepare you for **system design GenAI interviews**

Just tell me 👍
