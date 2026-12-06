---
name: comprobar-estado-inicial-regresion
description: Úsala al escribir o revisar una prueba de regresión del juego que depende del catálogo, el inventario o la configuración ya cargados.
---
# Comprobar el estado inicial de una regresión

1. Antes de ejercitar la función, verifica que los datos que hacen posible el caso están cargados. Para abrir un paquete, comprueba su definición efectiva. Para medir entregas o retiros, toma una instantánea de las cantidades o instancias relevantes antes de la acción.
2. Evalúa el cambio entre el estado inicial y el final. Si hay objetos previos con el mismo ID de tipo, compara cantidades cuando sean apilables o identificadores de instancia cuando importe saber qué objeto apareció o se retiró.
3. Si faltan datos necesarios o el estado inicial impide observar el cambio, marca el caso como inválido y señala la condición que falta. Repite con datos de prueba autorizados cuando puedas comprobar esa condición. Para atribuir una diferencia a un cambio de código, usa el mismo estado inicial con la versión de referencia y con la candidata.
