# Mandaditos de pareja

App web para parejas que convierte los favores del día a día en **misiones secundarias** sobre un mapa.

- Cada pareja crea su propio mapa con un código de 6 letras.
- Una persona crea misiones (objetivo, detalles, lugar, recompensa y de 1 a 5 ♥) y las marca en el mapa.
- La otra las acepta, las cumple, y quien las pidió confirma y paga la recompensa. Los corazones se suman al marcador.
- El mapa puede ser ilustrado o una captura del mapa real de su ciudad.
- Cada misión con lugar tiene un botón «Cómo llegar» que abre Google Maps.
- Diseñada primero para teléfonos.

## Estado actual

Es un solo archivo, `index.html`. Guarda los datos con la base de datos de los artifacts de Claude (`claude.use("db")`).
Si la abres fuera de claude.ai, entra en **modo de prueba** y guarda todo solo en el navegador (`localStorage`).

Para usarla fuera de Claude con dos personas, hay que cambiar la capa de datos (las funciones `saveQuest`, `delQuest`, `boot` y `start`) por un backend propio, por ejemplo Firebase o Supabase.
