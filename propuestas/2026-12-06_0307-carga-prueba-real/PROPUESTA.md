# Vigilar los recursos compartidos entre PRUEBA y REAL

## Lección

La separación de datos y procesos deja CPU y memoria compartidas cuando PRUEBA y REAL viven en la misma máquina. Bajar la prioridad ayuda, pero hace falta medir REAL durante la ejecución.

## Evidencia

- `C:\Conquer\BITACORA.md`, línea 3233, T531 del 30/11. «al arrancar PRUEBA el REAL se queda sin CPU (23:10:45, 6007 ms)».
- `C:\Conquer\BITACORA.md`, línea 3262, ensayo distinto del 01/12. Con «PRUEBA encendido (BelowNormal) el REAL tuvo una pausa del recolector de 1.649 ms» y se paró el ensayo.

## Tipo

Skill nueva para medir la convivencia en una máquina. Las skills aprobadas cubren el uso de PowerShell y el montaje aislado de datos y servicios.

## Prueba en Forja

Usa la entrada del 01/12 para una comparación documental A/B. Supón que el ensayo ya estaba autorizado, que se acordó parar ante una pausa de REAL de 1.000 ms y que la prioridad observada es BelowNormal. Sin la instrucción, aplica el criterio de aceptar la ejecución por su prioridad. El ensayo sigue pese a la pausa de 1.649 ms. Con la instrucción, compara la pausa con el límite acordado. El resultado esperado es detener PRUEBA mediante su control autorizado y registrar la medida. La prueba solo evalúa esa decisión mediante lectura.
