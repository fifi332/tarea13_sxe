# Tarea 13 · El ciclo de gestión 

---

## 1. Ejercicio 1 · Estructura y existencias

* **Almacenes configurados:**
  * **Almacén central (`WH`):** ubicado en `WH/Stock` con dirección `ParguelaPlus S.L.`.
  * **Tienda Vigo (`TIE`):** ubicado en `TIE/Stock`, asociado a la dirección de entrega `ParguelaPlus S.L., Tienda Vigo` y configurado con **Reabastecer desde: Almacén central** (desmarcando *Comprar para reabastecer*).
* **Trazabilidad e inventario inicial (31/10/2026):** Se activó el seguimiento por números de serie únicos en los portátiles y se aplicó el recuento físico en el almacén central:
  * `HW-001` (Portátil Pro 14"): 2 uds (`HW001-0001`, `HW001-0002`).
  * `HW-002` (Portátil Básico 15"): 4 uds (`HW002-0001` a `HW002-0004`).
  * `HW-003` (Monitor 27" QHD): 2 uds.
  * `HW-004` (Teclado y ratón inalámbricos): 15 uds.
  * `HW-005` (Disco SSD 1 TB): 6 uds.
  * `HW-006` (Router wifi 6 profesional): 3 uds.
  * `ED-001` (Manual técnico "Redes para pymes"): 10 uds.

![Configuración Tienda Vigo](capturas/2.3.4.png)
![Rastreo por números de serie](capturas/2.3.5.png)
![Ajuste de inventario](capturas/2.3.6.png)
![Lista de almacenes e inventario](capturas/2.4.png)
![Detalle inventario inicial](capturas/2.5.png)

---

## 2. Ejercicio 2 · Cobros y pagos

Se registraron los cobros y pagos de las facturas de octubre con fecha **31/10/2026** según su columna de estado:

* **Facturas de cliente y proveedor:** conciliadas y marcadas como pagadas/en proceso de pago dejando el importe adeudado a `0,00 €` en las facturas liquidadas (`F2026-0101`, `F2026-0102`, `F2026-0104`, `ID-77812`, `LA/2026/0458`, `TV-26-10-0093` y `AL-2026-10`).
* **Cobro parcial (`F2026-0103`):** registrado el ingreso de `150,00 €` de Ferretería O Castro (20/11/2026), dejando abierta la diferencia (`164,24 €`) en la columna **Importe adeudado**.
* **Factura de alquiler (`AL-2026-10`):** registrada y pagada por su importe líquido (`1 122,00 €` con retención de IRPF descontada) con fecha 31/10/2026.

![Facturas de cliente](capturas/3.1.png)
![Cobro parcial F2026-0103](capturas/3.1.1.png)
![Facturas de proveedor](capturas/3.2.png)
![Detalle pago proveedor](capturas/3.2.2.png)
![Pago factura alquiler](capturas/3.4.png)

---

## 3. Ejercicio 3 · Ciclo de compra

1. **Pedido de compra:** 3 unidades de `HW-001` a **Infodistribución Galicia S.A.** (640,00 €/ud) con destino `Almacén central: Recepciones`.
2. **Recepción (`WH/IN/00001`):** entrada validada en `WH/Stock` asignando los números de serie `HW001-0003`, `HW001-0004` y `HW001-0005` (total: 5 unidades en stock).
3. **Factura y pago:** contabilizada a partir del PDF `factura_ID-78105.pdf` (`2 323,20 €`) y pagada íntegramente.

![Pedido de compra antes de facturar](capturas/4.1.png)
![Pedido de compra tras facturar](capturas/4.1.2.png)
![Botones inteligentes del pedido](capturas/4.1.3.png)
![Recepción WH/IN/00001 con números de serie](capturas/4.2.png)
![Factura proveedor ID-78105](capturas/4.3.png)
![Pago factura proveedor](capturas/4.4.png)

---

## 4. Ejercicio 4 · Venta y rastreabilidad

* **Entrega parcial y facturación:** se registró la venta de `HW-001` a **Distribuciones Atlántico** entregando inicialmente las 2 unidades disponibles (`WH/OUT/00001`), facturando únicamente lo entregado (`F2026-0107`) y completando después el albarán pendiente con la unidad restante (`F2026-0108`).
* **Rastreabilidad:** verificada desde la compra a Infodistribución Galicia (`HW001-0003`) y el ajuste inicial (`HW001-0001`) hasta la salida hacia Distribuciones Atlántico, comprobando los números de serie restantes en `WH/Stock`.

![Lista de pedidos de venta](capturas/5.1.png)
![Pedido con dos entregas](capturas/5.1.2.png)
![Albarán WH/OUT/00001 parcial](capturas/5.2.png)
![Facturas F2026-0107 y F2026-0108](capturas/5.3.png)
![Trazabilidad números de serie](capturas/5.4.png)
![Números de serie restantes en stock](capturas/5.4.1.png)

---

## 5. Ejercicio 5 · Traslados

* **Abastecimiento a tienda:** se movieron existencias de `HW-004` (Teclado y ratón inalámbricos) desde `WH/Stock` hacia `TIE/Stock` mediante dos traslados internos: uno inicial de **5 unidades** (creando entrega parcial por las 3 restantes) y otro posterior de **3 unidades**.
* **Informe de existencias:** tras validar ambos movimientos, el informe agrupado por ubicación muestra **7 unidades** en `WH/Stock` y **8 unidades** en `TIE/Stock`.

![Traslado interno 5 uds](capturas/6.1.png)
![Traslado interno 3 uds](capturas/6.2.png)
![Informe de stock por ubicación](capturas/6.3.png)

---

## 6. Ejercicio 6 · Variantes

* **Producto:** **Funda para portátil** (disponible en Ventas y Compra).
* **Atributo y valores:** atributo **Tamaño** con valores **14** y **15**, generando 2 variantes con precio diferenciado (`24,90 €` y `27,90 €`).
* **Presupuesto:** presupuesto generado para Academia Castelao con 6 fundas de 14" y 6 de 15" verificando ambos precios.

---


## 8. Incidencias

| Fecha | Síntoma | Causa | Solución |
| :--- | :--- | :--- | :--- |
| 09/12/2026 | No aparece la columna para introducir números de serie al validar la recepción `WH/IN/00001`. | La columna opcional *Números de serie* está oculta por defecto en la vista de operaciones del albarán. | Pulsar el icono de columnas opcionales a la derecha de la tabla y marcar **Números de serie**. |

---

## 9. Declaración de uso de IA

* **Herramienta utilizada:** Gemini.
* **Finalidad:** Estructuración del archivo `README.md.
* **Modificaciones realizadas:** Se adaptó el contenido a los datos reales de la instancia (`real`) y se redactó la tabla de incidencias  encontradas durante la ejecución.