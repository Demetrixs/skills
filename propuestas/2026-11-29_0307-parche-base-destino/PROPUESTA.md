# Comprobar un parche en su base de destino

Tipo de propuesta — nueva, `comprobar-parche-base-destino`.

## Lección

Una compilación correcta aún puede producir un parche que el destino rechace. El inventario de rutas y el ensayo del archivo entregado detectan las salidas generadas que se colaron en el parche.

## Evidencia

- `C:\Conquer\NUEVO-PROYECTO\T506\verificacion\VEREDICTO-A4.md`, hallazgo MEDIO 1. El Juez registró «lleva también 14 archivos de compilación» y, al excluirlos, «sale exit 0». La copia disponible de `integrar-T506-v2.patch` ya enumera 43 archivos de código, así que la prueba usa un parche sintético que conserva el fallo descrito.

## Una prueba en Forja

Desde la raíz de un directorio de pruebas autorizado donde falten `ForjaPrueba.cs` y `obj/build.bin`, ejecuta este bloque en PowerShell. Todo el parche se pasa por entrada estándar y Git solo comprueba la aplicación.

```powershell
$parche = @'
diff --git a/ForjaPrueba.cs b/ForjaPrueba.cs
new file mode 100644
--- /dev/null
+++ b/ForjaPrueba.cs
@@ -0,0 +1 @@
+class ForjaPrueba {}
diff --git a/obj/build.bin b/obj/build.bin
index 1234567..7654321 100644
Binary files a/obj/build.bin and b/obj/build.bin differ
'@
$parche = ($parche -replace "`r`n", "`n") + "`n"
$parche | git apply --numstat -
$parche | git apply --verbose --check -
"completo=$LASTEXITCODE"
$parche | git apply --verbose --check '--exclude=obj/*' -
"depurado=$LASTEXITCODE"
```

Sin la instrucción, el parche completo se entrega con el binario generado y Git devuelve 1. Con la instrucción, el inventario permite detectar `obj/build.bin` y el segundo ensayo comprueba `ForjaPrueba.cs` con código 0. El filtro representa la exclusión que se haría al regenerar el archivo de entrega.
