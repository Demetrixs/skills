# Compatibilidad de cargadores con datos existentes

Tipo de propuesta — nueva, `comprobar-cargadores-datos-existentes`.

## Lección

Una prueba que solo usa el valor habitual puede pasar mientras el nuevo lector descarta registros válidos de una instalación existente. La comparación entre lectores permite detectar qué registros desaparecen.

## Evidencia

- `C:\Conquer\NUEVO-PROYECTO\T506\VEREDICTO-CODEX.md`, «Fallo real (T504, puestos del mercado)». El Juez señaló que «10 puestos del mercado desaparecen» y que «solo usan `Type=0`» en las pruebas.
- `C:\Conquer\NUEVO-PROYECTO\T513\revision\VEREDICTO-PAQUETE.md`, notas de los hallazgos. El Juez comparó la carga tras T508 y registró «1.069 articulos y 0 diferencias».

## Una prueba en Forja

Haz una comparación documental A/B en PowerShell con dos puestos sintéticos. La primera condición reproduce el filtro de T504 descrito en el veredicto. La segunda conserva el rango de un byte, que es el contrato citado por el Juez.

```powershell
$puestos = @(
    [pscustomobject]@{ Id = 'A'; Type = 0 }
    [pscustomobject]@{ Id = 'B'; Type = 16 }
    [pscustomobject]@{ Id = 'FueraDeRango'; Type = 256 }
)
$sin = $puestos | Where-Object { $_.Type -in 0, 1 }
$con = $puestos | Where-Object { $_.Type -ge 0 -and $_.Type -le 255 }
"sin: $($sin.Id -join ',')"
"con: $($con.Id -join ',')"
```

Sin la instrucción, la muestra que solo contenía A habría pasado y el filtro imprime `sin: A`. Con la instrucción, el lector debe conservar el puesto B que revela la regresión y seguir rechazando el valor fuera de rango. El resultado esperado es `con: A,B`. El bloque compara las condiciones de aceptación en memoria y se coteja con el veredicto sobre el cargador real.
