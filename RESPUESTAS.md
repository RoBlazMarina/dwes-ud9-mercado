# Respuestas · UD9 Mercado del Gremio

## Preguntas de la guía

### Paso 3 · Modos de fetch

1. **Con `FETCH_NUM`, ¿qué índice tiene la primera columna? El temario dice `$row[1]`: ¿es correcto?**
   - No. Con `PDO::FETCH_NUM`, los índices de los arrays en PHP empiezan en `0`. Por lo tanto, la primera columna es `$row[0]` y la segunda columna es `$row[1]`.

2. **¿Qué modo usarías para rellenar un `<select>` con id y nombre?**
   - **`PDO::FETCH_KEY_PAIR`**, utilizado junto con `fetchAll(PDO::FETCH_KEY_PAIR)`. Devuelve directamente un array asociativo con formato `[id => nombre]`, ideal para recorrerlo con un `foreach` y construir las etiquetas `<option value="$id">$nombre</option>`.

---
