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
```
El prompt obliga al modelo a dar como respuesta únicamente P, N o NEU.


---

## Evaluacion-con-Pandas-y-Polars.md

# Evaluación con Pandas y Polars

## Clasificador usando `pandas`
```python
def clasificador(df, cantidad):
    subset = df.head(cantidad).copy()
    subset["polaridad2"] = subset["feedback"].apply(modelo)
    return subset

## Clasificador usando `polars`
def clasificador2(df, cantidad):
    subset = df.head(cantidad)
    resultado = subset.with_columns(
        pl.col("feedback").apply(modelo).alias("polaridad2")
    )
    return resultado
