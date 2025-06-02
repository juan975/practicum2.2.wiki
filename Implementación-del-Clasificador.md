## Limpieza de Datos
- Lectura del `.ods` usando `pandas`
- Remoción de valores vacíos o duplicados
- Estandarización de columnas

## Función de Clasificación

```python
def modelo(texto):
    prompt = f"""Clasifica el siguiente texto como Positivo (P), Negativo (N) o Neutro (NEU).
Texto: "{texto}"
Clasificación:"""
    response = requests.post(OLLAMA_URL, json={
        "model": MODEL_NAME,
        "prompt": prompt,
        "stream": False
    })
    return response.json()["response"].strip() if response.status_code == 200 else "Error"
