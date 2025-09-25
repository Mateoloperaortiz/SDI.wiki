# Automatización de facturas (Outlook → SharePoint/AI Builder → Excel)

> **Objetivo:** Extraer datos de facturas recibidas por correo, priorizando XML UBL cuando exista y usando IA para PDF “solo-imagen”, aplicar validaciones/deduplicados y registrar los resultados en una **Tabla** de Excel en SharePoint/OneDrive.

---

## 1) Alcance

* **Entradas:** correos con adjuntos PDF y/o XML UBL 2.1.
* **Procesamiento:**

  1. Detección y parseo UBL (CUFE/CUDE, totales, impuestos, fechas, proveedor).
  2. Si no hay XML: extracción vía **AI Builder – Invoice (prebuilt)**.
  3. Reglas de negocio, deduplicado y *confidence threshold*.
* **Salidas:** fila en **Tabla** de Excel (encabezado + líneas/ítems) y cola de revisión para excepciones.

**Referencias clave:** disparador de correo en Power Automate, modelo prebuilt de facturas (AI Builder), conector Excel Online, API Graph para agregar filas, y anexo técnico DIAN para CUFE/CUDE. ([[Microsoft Learn](https://learn.microsoft.com/en-us/power-automate/email-triggers)])

---

## 2) Arquitectura (alto nivel)

<img width="3840" height="390" alt="Untitled diagram _ Mermaid Chart-2025-09-25-222322" src="https://github.com/user-attachments/assets/f7ecbbfc-3d2e-460c-b0ac-b020bdb69c1d" />
[Link](https://www.mermaidchart.com/app/projects/04ae3424-f09d-4682-82fb-80082354151e/diagrams/d4f94eca-f37a-42d0-8764-699a4fc43e90/version/v0.1/edit)

* **Trigger:** *When a new email arrives (V3)*. ([[Microsoft Learn](https://learn.microsoft.com/en-us/power-automate/email-triggers)])
* **XML & XPath (cloud flows):** funciones `xml()`/`xpath()` (Workflow Definition Language). ([[Microsoft Learn](https://learn.microsoft.com/en-us/azure/logic-apps/expression-functions-reference)])
* **IA para PDF:** **AI Builder – prebuilt invoice**. ([[Microsoft Learn](https://learn.microsoft.com/en-us/ai-builder/prebuilt-invoice-processing)])
* **Excel Online (Business):** “Add a row into a table”. ([[Microsoft Learn](https://learn.microsoft.com/en-us/connectors/excelonlinebusiness/)])
* **Graph (alternativa/batch):** `.../workbook/tables/{table}/rows/add` (requiere **Tabla**, no rangos sueltos). ([[Microsoft Learn](https://learn.microsoft.com/en-us/graph/api/table-post-rows?view=graph-rest-1.0)])
* **Aprobaciones:** *Start and wait for an approval*. ([[Microsoft Learn](https://learn.microsoft.com/en-us/power-automate/modern-approvals)])
* **Normativa CL:** CUFE/CUDE y UBL 2.1 ([DIAN](https://www.dian.gov.co/impuestos/factura-electronica/Documents/Anexo-Tecnico-Factura-Electronica-de-Venta-vr-1-9.pdf)). ([DIAN])

---

## 3) Requisitos

* **Microsoft 365:** Outlook, SharePoint/OneDrive, Power Automate.
* **Archivo de destino:** `Facturas.xlsx` con una **Tabla** llamada `FacturasTbl` (Excel Online/SharePoint). ([[Microsoft Learn](https://learn.microsoft.com/en-us/connectors/excelonlinebusiness/])
* **Permisos:** cuenta de servicio con acceso a la carpeta de correo y a la biblioteca de SharePoint.
* **AI Builder:** capacidad/“credits” asignados en el entorno si se usa el modelo de facturas. ([[Microsoft Learn](https://learn.microsoft.com/en-us/ai-builder/credit-management)])

---

## 4) Flujo de implementación

1. **Correo → Trigger**
   Configurar *When a new email arrives (V3)* filtrando carpeta “Facturas” y “con adjuntos”. ([[Microsoft Learn](https://learn.microsoft.com/en-us/power-automate/email-triggers)])

2. **Persistencia de adjuntos**
   Guardar PDF/XML en una biblioteca de SharePoint con metadatos (remitente, asunto, id mensaje).

3. **Rama XML (preferente en Colombia)**

   * Cargar contenido del `.xml` → `xml(<contenido>)` → `xpath()` para extraer campos UBL.
   * Usar `local-name()` en XPath para evitar problemas de namespaces.
   * **Ejemplo (genérico):**

     ```text
     xpath(
       xml(variables('xmlContent')),
       '//*[local-name()="Invoice"]/*[local-name()="ID"]/text()'
     )
     ```

   **Referencia de funciones (WDL):** xml/xpath. ([[Microsoft Learn](https://learn.microsoft.com/en-us/azure/logic-apps/expression-functions-reference)])

4. **Rama PDF (AI Builder)**
   Acción **Invoice processing (prebuilt)** devuelve encabezado y **líneas** de la factura con “confidence”. ([[Microsoft Learn](https://learn.microsoft.com/en-us/ai-builder/prebuilt-invoice-processing)])

5. **Normalizador y reglas**

   * `subtotal + impuestos − retenciones = total` (tolerancia configurable).
   * Validar **NIT** contra maestro de proveedores.
   * **Deduplicados:** por **CUFE** (si viene XML) o por hash `(nit+numero+fecha+total)` en PDF. ([[DIAN](https://www.dian.gov.co/impuestos/factura-electronica/Documents/Anexo-Tecnico-Factura-Electronica-de-Venta-vr-1-9.pdf)])

6. **Salida a Excel**

   * Conector: **Excel Online (Business) – Add a row into a table** → `FacturasTbl`. ([[Microsoft Learn](https://learn.microsoft.com/en-us/connectors/excelonlinebusiness/)])
   * Alternativa **Graph** (mejor para lote):

     ```http
     POST https://graph.microsoft.com/v1.0/sites/{site-id}/drives/{drive-id}/items/{item-id}/workbook/tables/FacturasTbl/rows/add
     Content-Type: application/json
     {
       "values": [
         ["{cufe}","{numero}","{proveedor_nit}", "{fecha_emision}", "{total}", "..."]
       ]
     }
     ```

     **Nota:** Graph agrega filas **solo** sobre **Tablas**; no funciona con rangos “crudos”. ([[Microsoft Learn](https://learn.microsoft.com/en-us/graph/api/table-post-rows?view=graph-rest-1.0)])

7. **Excepciones y revisión**

   * Si `confidence < umbral` o fallan reglas → **Aprobación** (Teams/Outlook). ([[Microsoft Learn](https://learn.microsoft.com/en-us/power-automate/modern-approvals)])

> **Alternativa**: **SharePoint Premium – Prebuilt Invoices** para extraer metadatos “al cargar” en la biblioteca, y luego un flujo escribe en Excel. ([[Microsoft Learn](https://learn.microsoft.com/en-us/microsoft-365/documentprocessing/prebuilt-overview?view=o365-worldwide)])

---

## 5) Esquema de datos (mínimo viable)

**Encabezado (Tabla `FacturasTbl`):**
`cufe`, `numero`, `proveedor_nit`, `proveedor_nombre`, `fecha_emision`, `fecha_venc`, `moneda`, `subtotal`, `iva`, `ret_fuente`, `ret_ica`, `total`, `correo_origen`, `ruta_pdf`, `ruta_xml`, `motor` (`xml`/`ai_builder`), `confianza`.

**Detalle (líneas):** tabla hija o segunda hoja:
`factura_id`, `descripcion/sku`, `cantidad`, `precio_unit`, `iva_item`, `total_item`.
*(AI Builder y modelos prebuilt devuelven líneas; mapear 1:N desde el encabezado.)* ([[Microsoft Learn](https://learn.microsoft.com/en-us/ai-builder/prebuilt-invoice-processing)])

---

## 6) Operación y métricas

* **Touchless rate** (% de facturas sin intervención).
* **Tiempo medio** de procesamiento por factura.
* **% con XML** vs **% solo PDF**.
* **Errores por causa** (OCR, validación, duplicado).
* **Créditos AI Builder** consumidos/mes y alertas. ([[Microsoft Learn](https://learn.microsoft.com/en-us/ai-builder/credit-management)])

---

## 7) Costos y licenciamiento (resumen orientativo)

* **Power Automate**: planes y características (Premium/Process/Hosted Process). ([[Microsoft](https://www.microsoft.com/en-us/power-platform/products/power-automate/pricing)])
* **AI Builder**: se usa por **créditos**; asignación y monitoreo en el Admin Center. Consulte la **guía de créditos** para estimar. ([[Microsoft Learn](https://learn.microsoft.com/en-us/ai-builder/credit-management)])
  *(Las cifras exactas cambian; revisar la guía vigente de licenciamiento de Microsoft y el “rate card”.)*

---

## 8) Seguridad y cumplimiento

* Minimizar **PII** en logs.
* Controlar acceso a la biblioteca y al Excel (permisos de SharePoint).
* **DLP** en Power Platform para limitar conectores.
* Retención acorde a política contable.

---

## 9) Roadmap (alto nivel)

* **Semana 1**: Flujo de correo, guardado en SharePoint, rama XML.
* **Semana 2**: AI Builder Invoice + normalización + validaciones.
* **Semana 3**: Escritura a Excel (conector y/o Graph), deduplicados, aprobaciones.
* **Semana 4**: Métricas, endurecimiento, pruebas UAT, traspaso.

---

## 10) Glosario rápido

* **UBL 2.1**: estándar XML de facturación; en Colombia incluye **CUFE/CUDE**. ([[DIAN](https://www.dian.gov.co/impuestos/factura-electronica/Documents/Anexo-Tecnico-Factura-Electronica-de-Venta-vr-1-9.pdf)])
* **AI Builder – Invoice**: modelo preentrenado para extraer campos y líneas de facturas. ([[Microsoft Learn](https://learn.microsoft.com/en-us/ai-builder/prebuilt-invoice-processing)])
* **Tabla de Excel**: requisito para escribir filas con conector/Graph. ([[Microsoft Learn](https://learn.microsoft.com/en-us/connectors/excelonlinebusiness/)])