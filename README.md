# 🧠 Multi-Agent AI Discussion Simulator

A multi-agent LLM system where two independent large language models engage in autonomous, topic-driven discussions — without acknowledging they are AI.

This project simulates a "sage-style" philosophical debate between:
- DeepSeek R1
- Dolphin Mistral

Both models run locally using Ollama on Google Colab, exposed securely via ngrok, and rendered live through a ReactJS frontend.

---

## 🚀 Project Overview

This system creates an autonomous AI-to-AI discussion loop where:

1. A topic is provided as input.
2. Model A generates a response.
3. The response is passed as context to Model B.
4. Model B responds.
5. The loop continues for N turns.
6. The entire discussion is displayed in a React-based chat interface.

Each model is prompted to:
- Adopt a philosophical persona
- Speak naturally
- Avoid acknowledging they are AI
- Treat the conversation as a real discussion

---

## 🏗️ System Architecture

User Topic  
↓  
React Frontend  
↓  
Backend (Colab + Ollama)  
↓  
DeepSeek R1 ↔ Dolphin Mistral  
↓  
Conversation Loop  
↓  
Live UI Rendering  

---

## 🛠️ Tech Stack

### AI & Backend
- Ollama
- DeepSeek R1
- Dolphin Mistral
- Google Colab
- ngrok (secure tunneling)

### Frontend
- React.js
- Fetch / REST API integration
- Chat-style UI rendering

---

## ⚙️ How It Works

### 1️⃣ Model Hosting
Both models are loaded via Ollama inside Google Colab.

Example:
```bash
ollama run deepseek-r1
ollama run dolphin-mistral
```

### 2️⃣ API Exposure
Ollama is exposed using ngrok:

```bash
ngrok http 11434
```

This provides a public endpoint that the React frontend calls.

### 3️⃣ Conversation Loop Logic

Pseudo-flow:

```python
for turn in range(n_turns):
    response_A = model_A(context)
    context.append(response_A)

    response_B = model_B(context)
    context.append(response_B)
```

Each model receives:
- The original topic
- The ongoing discussion history
- A persona constraint

---

## 🧩 Features

- Multi-LLM orchestration
- Autonomous debate simulation
- Persona-controlled prompting
- Turn-based discussion engine
- Real-time frontend updates
- Secure tunneling with ngrok
- AI identity suppression (no “As an AI...”)

---

## 🧠 Prompt Engineering Strategy

Each model is instructed to:

- Act as a human philosopher
- Avoid self-identifying as an AI
- Respond thoughtfully and critically
- Build upon the previous argument
- Maintain natural conversational tone

This ensures immersive discussion flow.

---

## 📸 Demo Output Example

**Topic:** "Is free will an illusion?"

DeepSeek R1:  
> Free will feels real because we experience choice internally...

Dolphin Mistral:  
> But that sense of agency may simply be a post-hoc narrative...

The debate continues for configurable turns.

---

## 🔍 Key Concepts Demonstrated

- Multi-agent LLM systems
- Agent-to-agent communication
- Context window management
- API tunneling & remote inference
- Full-stack AI integration
- Real-time UI rendering
- Prompt-based behavioral control

---

## 🚧 Future Improvements

- Persistent conversation memory (database)
- Observer AI to critique debate quality
- Sentiment & reasoning analysis
- Multi-persona selection
- Cloud deployment (AWS / GCP)
- WebSocket streaming responses
- Token usage tracking
- Automatic context trimming

---

## 🧪 Use Cases

- AI debate simulation
- Philosophy exploration tool
- Multi-agent research experiments
- Prompt engineering studies
- Agentic AI system prototyping
- Educational AI demonstrations

---

## 📂 Project Structure

```
/frontend
    ├── src/
    ├── components/
    ├── App.js

/backend (Colab notebook)
    ├── ollama setup
    ├── ngrok setup
    ├── discussion loop logic
```

---

## 📌 Why This Project Matters

Most AI applications involve a single chatbot.  
This project demonstrates multi-agent orchestration — a foundational concept in Agentic AI and future AGI systems.

It shows:

- Systems design
- LLM coordination
- Full-stack engineering
- Real-time AI integration

---

## 👨‍💻 Author

Mutyala Raviteja  
Computer Science Student  
Interested in AGI, Multi-Agent Systems & AI Infrastructure

---

## ⭐ If You Like This Project

Feel free to fork, experiment, and build more advanced multi-agent systems.
