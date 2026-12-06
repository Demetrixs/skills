# Verificar los datos iniciales de una regresión

## Lección

Un guion puede atribuir un fallo al juego cuando PRUEBA carece de los datos requeridos o cuando una cuenta reutilizada ya trae objetos del mismo tipo. El guion necesita verificar las condiciones de partida y medir el cambio producido.

## Evidencia

- `C:\Conquer\BITACORA.md`, línea 3305, T538. «PRUEBA sin packs T534».
- `C:\Conquer\BITACORA.md`, línea 3307, T555b. «los 4 fallos del resumen eran del guion» y «el bot ya tenia 3 objetos con esos IDs».

## Tipo

Skill nueva para validar los datos de partida y las comprobaciones de una regresión. Las propuestas de identidad de prueba y capacidad de bolsa se ocupan de la cuenta autorizada y del espacio disponible, respectivamente.

## Prueba en Forja

Con el caso T555b como referencia, compara dos criterios sobre un inventario sintético en memoria. Antes de entregar un kit hay una pieza de tipo 42 con identificador de instancia 1001. Después hay dos de tipo 42, con identificadores 1001 y 2001. El contrato pide añadir una pieza de ese tipo. Sin la instrucción, el criterio que exige exactamente una coincidencia en el inventario final falla al contar dos. Con la instrucción, compara ambas listas para comprobar que apareció solo la instancia 2001 y que sigue la 1001. El caso pasa sin editar una cuenta ni arrancar el juego.
