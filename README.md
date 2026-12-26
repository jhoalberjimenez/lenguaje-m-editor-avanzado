# lenguaje-m-editor-avanzado

Práctica 2 de Power BI: escritura y depuración de un script de limpieza en lenguaje M dentro del Editor avanzado de Power Query sobre el conjunto manual `ventas_raw` (reducido de 7 filas iniciales a 5 registros válidos).

## Estructura del repositorio

- `script_limpieza.md`: script M completo con comentarios paso a paso.
- `README.md`: documentación y respuestas técnicas de la práctica.

## Preguntas de reflexión

### 1. ¿Qué cambiaría en el filtro si se usara `Text.Upper` en lugar de `Text.Proper`?
El lenguaje M es sensible a mayúsculas y minúsculas (*case-sensitive*). Si se normalizara `categoria` con `Text.Upper`, los valores pasarían a `"PRUEBA"`, `"COMPUTACIÓN"`, `"ACCESORIOS"` y `"AUDIO"`, por lo que el filtro `each [categoria] <> "Prueba"` no eliminaría ninguna fila y habría que cambiar la condición a `<> "PRUEBA"`.

### 2. ¿Se eliminaría `"prueba "` y qué paso agregarías (y dónde) antes de filtrar?
Sin limpiar espacios, `"prueba "` no coincidiría exactamente con `"Prueba"`. Antes de `EliminarPruebas` (y de preferencia justo después de `LimpiarEspacios` o dentro del mismo paso de normalización de texto), agregaría un `Text.Trim` sobre `categoria` para quitar espacios al inicio y al final antes de comparar.

### 3. ¿Cuál es la diferencia entre `Text.Trim` y `Text.Clean`?
- `Text.Trim` elimina espacios en blanco al inicio y al final (o el carácter indicado).
- `Text.Clean` quita caracteres de control no imprimibles (como saltos de línea o tabulaciones ocultas), no necesariamente los espacios normales de los bordes.

### 4. ¿Por qué conviene filtrar los registros de prueba después de estandarizar y no antes?
Porque al unificar mayúsculas/minúsculas (y espacios) primero, evitás que queden colados registros con variantes como `"prueba"`, `"PRUEBA"` o `"Prueba "` que una comparación literal previa habría pasado por alto.
