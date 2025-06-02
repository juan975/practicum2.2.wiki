
---

## `Chats-con-Modelos-LLM.md`

```markdown
#  Chats con Modelos LLM

Este módulo contiene aplicaciones creadas con Streamlit para interactuar con modelos LLM especializados.

## 🔸 Mistral – `app.py`
- Modelo usado: `mistral`
- Prompt contextual: experto en computación
- Comunicación mediante `requests` hacia `localhost:11434`
- Historial básico de conversación

## 🔸 LLaMA – `chatLlama.py`
- Modelo usado: `llama3`
- Prompt: clasificador temático (política, salud, etc.)
- Uso de streaming de respuestas con `ollama.chat`
- Visualización progresiva del texto generado

## 🔸 Qwen – `chatQwen.py`
- Modelo usado: `qwen`
- Prompt contextual: experto en arquitectura
- Mismo mecanismo que Mistral pero para otra especialidad

Estas interfaces permiten probar las capacidades conversacionales de cada modelo.
