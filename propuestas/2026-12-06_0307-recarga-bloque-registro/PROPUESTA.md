# Confirmar recargas con bloques completos

## Lección

Una recarga escribe una cantidad variable de líneas. Si el guion revisa solo las primeras, puede interpretar una recarga correcta como fallida y disparar una vuelta atrás.

## Evidencia

- `C:\Conquer\NUEVO-PROYECTO\T538\REVISION-MYTHOS-FALLO-v17.md`, líneas 29 y 30. La revisión encontró que el guion buscaba «solo en las 6 lineas» y que «la frase queda 59 lineas mas abajo».
- `C:\Conquer\BITACORA.md`, línea 3296. La publicación registró «Vuelta atras automatica» y el cambio posterior «lee hasta la siguiente cabecera».

## Tipo

Skill nueva para interpretar confirmaciones en registros. La propuesta de recuperación del 1 de noviembre se ocupa de restaurar el estado cuando corresponde.

## Prueba en Forja

Haz una comparación documental A/B con las líneas 23 a 30 y 43 de la revisión citada. Trata la cabecera 614 y la confirmación 673 como la recarga solicitada, y la cabecera 675 y la confirmación 734 como una segunda recarga. Da por marcada la posición anterior a 614. Sin la instrucción, la ventana de seis líneas termina en 620 y da por ausente la confirmación. Con la instrucción, el bloque 614–674 contiene la confirmación en 673. Como control del mismo caso, omite mentalmente la línea 673. La línea 734 debe quedar fuera de la decisión sobre la primera recarga.
