---
name: comprobar-carga-prueba-real
description: Úsala al preparar una compilación o un ensayo que comparta CPU y memoria con el servidor REAL en Forja.
---
# Comprobar el impacto de PRUEBA sobre REAL

1. Comprueba si el compilador, PRUEBA y REAL comparten máquina. Antes de una ejecución autorizada, lee la ocupación de REAL y las señales que usarás para detectar impacto, como las pausas del juego y la presión de memoria. Si el ensayo requiere REAL vacío, verifica esa condición justo antes de empezar.
2. Usa el lanzador de baja prioridad que esté autorizado para la tarea y verifica la prioridad efectiva del proceso que hace el trabajo. Un proceso a prioridad baja sigue consumiendo CPU y memoria. Para ensayos de carga o que ya hayan afectado al REAL, usa la ventana autorizada con REAL vacío.
3. Durante el ensayo, vigila REAL con las señales acordadas antes de empezar. Si se supera el límite acordado o cambia una condición necesaria, detén el trabajo de prueba por el procedimiento autorizado y anota qué mediste. Si careces de permiso para intervenir, informa al operador. Registra la carga y las pausas junto con el resultado funcional del ensayo.
