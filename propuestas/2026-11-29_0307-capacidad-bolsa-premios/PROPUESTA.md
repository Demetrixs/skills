# Capacidad de la bolsa al abrir paquetes de premios

Tipo de propuesta — nueva, `comprobar-capacidad-bolsa-premios`.

## Lección

La capacidad que importa es el número de huecos que ocupa el lote al entregarse. El hueco del propio paquete puede contar si se vacía su pila. Esta comprobación detecta premios imposibles de abrir y avisos de capacidad incorrectos, también cuando el lote se entrega en una sola operación.

## Evidencia

- `C:\Conquer\NUEVO-PROYECTO\T513\revision\REVISION-T505-FUSION.md`, hallazgos M1 y L1. El Juez registró «41 huecos» para un lote cuya «bolsa tiene 40» y avisos que pedían menos espacio del requerido.
- `C:\Conquer\NUEVO-PROYECTO\T513\revision\REVISION-T513c.md`, comprobación 2. Tras el ajuste del lote y del aviso, «el pack libera su hueco» y «apilado x2 no se gasta».

## Una prueba en Forja

Compara las dos entregas revisadas con una bolsa sintética de 40 huecos que contiene solo el paquete. Ejecuta este cálculo en PowerShell y coteja los resultados con la comprobación 2 del Juez.

```powershell
$libres = 39
$loteInicial = (1, 10, 5, 5, 5, 5, 5, 5 | Measure-Object -Sum).Sum
$loteAjustado = (1, 10, 4, 5, 5, 5, 5, 5 | Measure-Object -Sum).Sum
"inicial, unidad suelta: $($loteInicial -le ($libres + 1))"
"ajustado, unidad suelta: $($loteAjustado -le ($libres + 1))"
"ajustado, pila de dos: $($loteAjustado -le $libres)"
```

Sin la instrucción, el lote inicial exige 41 huecos y el paquete queda sin abrir incluso en la bolsa más despejada posible. Con la instrucción, se detecta ese bloqueo y se comprueba que el ajuste revisado cabe con 39 huecos libres cuando se libera el del paquete. La pila de dos sigue sin caber. La salida esperada es `False`, `True`, `False`. El bloque comprueba la cuenta de huecos en memoria. El veredicto documenta el consumo y la entrega observados en el banco de inventario.
