# EX-02: Cross-Platform Prompting – Evaluating Diverse Techniques in AI-Powered Text Summarization

## AIM
To evaluate and compare the effectiveness of prompting techniques (Zero-Shot, Few-Shot, Chain-of-Thought, and Role-Based Prompting) across different AI platforms such as ChatGPT, Gemini, Claude, and Copilot for the task of technical text summarization.

---

## Scenario
You are working as a curriculum developer for an online STEM learning platform aimed at **high school and first-year engineering students**. Your task is to summarize a 500-word technical article on **“Introduction to Quantum Computing”** using multiple AI platforms and prompting strategies.

Your goal is to determine which combination of **prompting technique + platform** provides the best summary in terms of:
- **Accuracy**
- **Coherence**
- **Simplicity**
- **Speed**
- **User Experience**

---

## Algorithm

### Step 1: Select the Topic
Choose a technical article for summarization.
- **Selected Topic:** “Introduction to Quantum Computing”
- **The article includes:**
  - Classical bits vs. Quantum bits (Qubits)
  - Superposition and Entanglement
  - Quantum gates and circuits
  - Real-world applications (cryptography, drug discovery, optimization)
  - Current hardware limitations (decoherence, error correction)

### Step 2: Choose AI Platforms
The following AI tools were selected for experimentation:
- ChatGPT
- Google Gemini
- Claude AI
- Microsoft Copilot

### Step 3: Prepare Prompting Techniques
Four prompting strategies were used:
- **A. Zero-Shot Prompting:** The AI is directly asked to summarize the article without examples.
  - *Example:* “Summarize the following article on Quantum Computing in simple terms.”
- **B. Few-Shot Prompting:** The AI is provided with sample summaries before the actual task.
  - *Example:* Providing 1–2 example STEM summaries before asking for the quantum computing summary.
- **C. Chain-of-Thought Prompting:** The AI is instructed to analyze the article step-by-step before generating the summary.
  - *Example:* “List the core concepts first, then combine them into a concise summary.”
- **D. Role-Based Prompting:** A role or persona is assigned to the AI.
  - *Example:* “Act as a physics teacher explaining quantum computing to first-year students.”

### Step 4: Generate Responses
- The same 500-word quantum computing article was given to every AI platform.
- Each prompting strategy was tested individually in a fresh session.
- The generated summaries were collected and analyzed.

### Step 5: Organize Results
The responses were compared based on:
- Accuracy
- Coherence
- Simplicity
- Speed
- User Experience

---

## Result

### 1. ChatGPT + Role-Based Prompting
- **Prompt Used:**  
  “Act as an enthusiastic physics teacher and summarize this quantum computing article for first-year engineering students in under 100 words.”
- **Summary Generated:**  
  Unlike regular computers that use bits (0s or 1s), quantum computers use qubits, which can exist in multiple states at once—a property called superposition. Through entanglement, qubits link together to process vast amounts of information simultaneously. This makes them ideal for breaking complex encryption, discovering new medicines, and solving optimization problems. However, quantum computers are still fragile and prone to errors, requiring extreme cooling and advanced error correction before everyday use.
- **Evaluation:**
  - Accuracy: 5/5
  - Coherence: 5/5
  - Simplicity: 5/5
  - Speed: 4/5
  - User Experience: 5/5

### 2. Gemini + Chain-of-Thought Prompting
- **Prompt Used:**  
  “Identify the 4 most important concepts in this article step-by-step, then write a clear, student-friendly summary.”
- **Summary Generated:**  
  Quantum computing replaces traditional binary bits with qubits. Using superposition, qubits represent both 0 and 1 simultaneously, while entanglement links qubits so the state of one instantly affects another. Quantum gates manipulate these qubits to perform calculations far faster than classical supercomputers. Key applications include cryptography and molecular simulation, though hardware instability and decoherence remain major hurdles.
- **Evaluation:**
  - Accuracy: 5/5
  - Coherence: 4/5
  - Simplicity: 4/5
  - Speed: 5/5
  - User Experience: 4/5

### 3. Claude AI + Zero-Shot Prompting
- **Prompt Used:**  
  “Summarize the following article on Quantum Computing clearly for STEM students.”
- **Summary Generated:**  
  Quantum computing harnesses quantum mechanics to solve problems too complex for classical computers. Its fundamental unit, the qubit, leverages superposition and entanglement to evaluate many possibilities at once. While promising breakthroughs in drug discovery, finance, and cybersecurity, the technology currently faces significant engineering challenges, particularly qubit instability and high error rates.
- **Evaluation:**
  - Accuracy: 4/5
  - Coherence: 5/5
  - Simplicity: 4/5
  - Speed: 4/5
  - User Experience: 5/5

### 4. Copilot + Few-Shot Prompting
- **Prompt Used:**  
  “Here are two sample STEM summaries. Now summarize the quantum computing article in the same style and length.”
- **Summary Generated:**  
  Quantum computers use qubits instead of standard bits to process data. Because of superposition and entanglement, they can handle complex calculations much faster than normal computers. They are useful for cryptography and medical research, but they are still difficult to build because qubits easily lose their state.
- **Evaluation:**
  - Accuracy: 4/5
  - Coherence: 4/5
  - Simplicity: 5/5
  - Speed: 4/5
  - User Experience: 3/5

---

## Comparison Table

| Platform | Prompting Technique | Accuracy (1-5) | Coherence (1-5) | Simplicity (1-5) | Speed (1-5) | User Experience (1-5) | Total Score | Best For |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| **ChatGPT** | Role-Based | 5 | 5 | 5 | 4 | 5 | **24 / 25** | Engaging, student-friendly explanations |
| **Gemini** | Chain-of-Thought | 5 | 4 | 4 | 5 | 4 | **22 / 25** | Fast, concept-driven technical summaries |
| **Claude AI** | Zero-Shot | 4 | 5 | 4 | 4 | 5 | **22 / 25** | Clean, natural prose without extra prompting |
| **Copilot** | Few-Shot | 4 | 4 | 5 | 4 | 3 | **20 / 25** | Short, format-matched overviews |

---

## Final Result
Different prompting strategies were tested across multiple AI platforms for summarizing a technical article on quantum computing:
- **ChatGPT + Role-Based Prompting** achieved the highest overall score (**24/25**), delivering an engaging, accurate, and easy-to-understand summary tailored to first-year students.
- **Gemini + Chain-of-Thought Prompting** excelled in speed and technical precision, ensuring all core physics concepts were included.
- **Claude AI + Zero-Shot Prompting** produced polished, natural-sounding text even without examples or personas.
- **Copilot + Few-Shot Prompting** followed the target length well but was slightly less detailed.

Overall, **ChatGPT with Role-Based Prompting** was identified as the most effective combination for STEM educational summaries because it naturally adapted the tone and vocabulary to the target audience.
