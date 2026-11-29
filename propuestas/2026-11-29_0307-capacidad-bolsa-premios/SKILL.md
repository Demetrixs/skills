---
name: comprobar-capacidad-bolsa-premios
description: Úsala al cambiar un paquete de premios o su regla de apertura para comprobar que cada lote cabe en la bolsa y el aviso pide los huecos correctos.
---
# Comprobar los huecos de un paquete de premios

1. Cuenta los huecos que ocupa el lote real según el código de inventario. Distingue unidades sueltas de pilas y comprueba cuándo se puede reutilizar una pila existente. En premios con resultados alternativos, revisa cada lote posible.
2. Compara el lote con la capacidad máxima y calcula los huecos libres necesarios antes de abrir el paquete. El hueco del paquete cuenta solo si se consume la última unidad de su pila y la entrega puede usar ese hueco.
3. Prueba el camino normal de apertura con los huecos exactos y con uno menos. Si el paquete se puede apilar, incluye ese estado en la comprobación de capacidad. En el caso válido, comprueba que se entrega el lote completo y se consume el paquete. En el caso insuficiente, comprueba que se conserva el paquete y que el aviso corresponde al espacio necesario.
4. Si el lote autorizado nunca cabe con la entrega prevista, presenta el cálculo y el caso que falla para que se decida cómo resolverlo. Cambia el contenido del premio solo si el encargo lo autoriza.

Usa los datos y las pruebas de inventario autorizados por el encargo.
