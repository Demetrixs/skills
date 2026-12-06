---
name: comprobar-recarga-bloque-registro
description: Úsala al escribir o revisar un guion que decide si una recarga en caliente funcionó a partir de un registro con varias líneas por operación.
---
# Comprobar una recarga en su bloque del registro

1. Registra la posición de lectura antes de solicitar la recarga. Busca desde ese punto la cabecera de la operación solicitada y usa su identificador si el registro lo ofrece. Si hay varias operaciones candidatas indistinguibles o se pierde la posición por una rotación, deja el resultado sin confirmar.
2. Lee desde esa cabecera hasta la siguiente, o hasta el final de la salida disponible. Busca las confirmaciones dentro de ese bloque. Una línea por objeto o precio puede desplazar el mensaje final decenas de líneas.
3. Si el resultado llega en varias escrituras, espera dentro del plazo del guion hasta tener las confirmaciones esperadas o un fallo explícito. Si vence el plazo con evidencia incompleta, informa que la recarga quedó sin confirmar. Comprueba por separado cada cambio esperado, como los precios y la relectura de los paquetes, antes de declarar éxito.
4. Ensaya la comprobación con un bloque largo y otro contiguo que también contenga la confirmación. La confirmación tiene que pertenecer a la recarga solicitada. Aplica al resultado el procedimiento de publicación o recuperación que ya esté autorizado.
