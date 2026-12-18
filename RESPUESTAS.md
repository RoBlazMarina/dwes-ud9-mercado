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

### Paso 6 · La compra como transacción



- **¿Qué ha pasado al marcar *Simular fallo* + *SIN transacción*?**

  - Al no estar envueltas las 4 escrituras en una transacción (`beginTransaction()` / `commit()` / `rollBack()`), cada sentencia `UPDATE` / `INSERT` se ejecuta en modo *autocommit* y queda guardada de forma permanente nada más lanzarse. Cuando ocurre el fallo a mitad de la operación, los cambios anteriores **no se deshacen**: Lío pierde el oro (y se descuenta el stock), pero el objeto no entra en su zurrón ni se registra la compra, dejando la base de datos en un **estado inconsistente**.



---



## Capturas de los pasos funcionando

- **Paso 1 · Conexión PDO**
  ![Paso 1 - Conexión](capturas/paso1_conexion.jpg)
  - *Prueba de error cambiando la BD a `'mercado'` en `config.php`:*
  ![Prueba cambio de BD](capturas/CambioBD.jpg)

- **Paso 2 · Catálogo con filtros**
  ![Paso 2 - Filtros](capturas/paso2_filtros.jpg)

- **Paso 4 · CRUD de objetos**
  ![Paso 4 - CRUD](capturas/paso4_crud.jpg)

- **Paso 5 · Login seguro**
  ![Paso 5 - Login seguro](capturas/paso5_login.jpg)

- **Paso 6 · Compra con transacción**
  ![Paso 6 - Transacción](capturas/paso6_transaccion.jpg)

- **Paso 7 · Importación CSV**
  ![Paso 7 - Importar CSV](capturas/paso7_csv.jpg)

---

## Qué me ha costado más y cómo lo he resuelto

- **Error `Access denied for user 'dwes'@'172.19.0.3'` en el Paso 1:**
  - *Causa:* Mi `docker-compose.yml` creaba por defecto el usuario `mi_usuario`, mientras que `config.php` se conectaba con `dwes`.

  - *Solución:* Entré en phpMyAdmin (`http://localhost:8000`) como `root` y creé el usuario `dwes` con contraseña `dwes`, otorgándole todos los privilegios sobre la base de datos `mercado_gremio` (`CREATE USER`, `GRANT ALL PRIVILEGES` y `FLUSH PRIVILEGES`).

- **Duplicación de la clase y nombres de variables en `src/Conexion.php`:**
  - *Causa:* Inicialmente confundí las claves del array `$c` de `config.php` (estaban en español: `puerto`, `bd`, `usuario`, `clave`), dupliqué la declaración de la clase por error al copiar y pegar, y cometí dos erratas tipográficas: `ytf8mb4` en lugar de `utf8mb4` y `$dns` en lugar de `$dsn` (lo que lanzaba un `Undefined variable $dsn` y un error en `PDO::__construct()`).
  - *Solución:* Limpié la clase, ajusté las claves exactas de `config.php` y corregí el charset y el nombre de la variable `$dsn`.

- **Aviso `throw new Pendiente(...)` en `modelo/MercadoModelo.php` (Paso 6):**
  - *Causa:* Al completar el método `comprar()`, el marcador `throw new Pendiente(...)` del final del método impedía que se ejecutase la compra y siempre lanzaba la excepción.
  - *Solución:* Eliminé las líneas de instrucciones y el `throw new Pendiente(...)` dejando únicamente el bloque `try/catch` con `commit()` y `rollBack()`.

- **Error `Call to undefined function mysqli_report()` en el Paso 9 (`09_mysqli.php`):**
  - *Causa:* Aunque la conexión a la base de datos funciona correctamente y el resto de pasos (incluido el Paso 8 con gráficas) usan PDO sin problemas, la imagen de PHP de mi entorno Docker no tiene instalada la extensión `mysqli` (solo `pdo_mysql`).
  - *Solución:* Dado que el entorno Docker no debe modificarse para esta práctica y que el Paso 9 es únicamente una comparativa visual de lectura/contraste, se deja documentada la incidencia sin alterar el `Dockerfile`.

---

## Declaración de uso de IA

He utilizado inteligencia artificial (Gemini) como asistente de apoyo durante el desarrollo de la práctica para:
- Diagnosticar y resolver los errores de conexión entre Docker, MySQL y PDO (`Access denied` y extensión `mysqli` ausente en el contenedor).
- Corregir errores de sintaxis, nombres de variables y claves de configuración en `src/Conexion.php`.
- Consultar cómo estructurar en implementar los métodos en `modelo/ObjetoModelo.php` (Pasos 2 y 4), `modelo/AventureroModelo.php` (Paso 5) y `modelo/MercadoModelo.php` (Pasos 6 y 7), y su posterior revisión
- Revisar y dar formato a este archivo `RESPUESTAS.md`.
- Implementar los tags en commits anteriores.