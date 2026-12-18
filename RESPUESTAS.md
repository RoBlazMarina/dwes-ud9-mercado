# Respuestas · UD9 Mercado del Gremio

## Preguntas de la guía

### Paso 3 · Modos de fetch

1. **Con `FETCH_NUM`, ¿qué índice tiene la primera columna? El temario dice `$row[1]`: ¿es correcto?**
   - No. Con `PDO::FETCH_NUM`, los índices de los arrays en PHP empiezan en `0`. Por lo tanto, la primera columna es `$row[0]` y la segunda columna es `$row[1]`.

2. **¿Qué modo usarías para rellenar un `<select>` con id y nombre?**
   - **`PDO::FETCH_KEY_PAIR`**, utilizado junto con `fetchAll(PDO::FETCH_KEY_PAIR)`. Devuelve directamente un array asociativo con formato `[id => nombre]`, ideal para recorrerlo con un `foreach` y construir las etiquetas `<option value="$id">$nombre</option>`.

---


### Paso 5 · Inyección SQL y login seguro

  

- **¿Por qué entra el ataque en el login inseguro?**

  - **Con usuario `admin' -- ` (con espacio al final):** Al concatenar directamente la entrada del usuario en el texto SQL, la comilla simple (`'`) cierra la cadena del nombre de usuario y `-- ` comenta el resto de la consulta SQL (incluida la comprobación de la contraseña). La consulta queda equivalente a:

    `SELECT ... WHERE usuario = 'admin' -- ' AND clave = '...'`

  - **Con contraseña `' OR '1'='1`:** La comilla simple cierra el campo de la contraseña y añade una condición `OR '1'='1'` que **siempre se evalúa como verdadera**, devolviendo filas aunque la contraseña no coincida.

