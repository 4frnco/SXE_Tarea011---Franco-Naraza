# Tarea 011 – Configuración y carga de datos en Odoo 19

**Franco Naraza · 2.º DAM · Sistemas de Xestión Empresarial**


## Apartado 3. Instalación de aplicaciones

### Ejercicio 1. Dependencias de Facturación

Activé el modo desarrollador y abrí la ficha del módulo **Facturación** (`account`). En **Datos técnicos → Dependencias** comprobé que tiene seis dependencias directas: `base_setup`, `onboarding`, `product`, `analytic`, `portal` y `digest`.

![Dependencias directas de Facturación](capturas/01.png)

Después de instalar solo Facturación, volví a **Aplicaciones**, quité los filtros de búsqueda y dejé únicamente **Instalado**. En ese momento aparecían **57 módulos instalados**, incluidos los módulos básicos que ya estaban en la base:

```text
account, mail, account_add_gln, account_edi_proxy_client, account_edi_ubl_cii, account_payment
account_peppol, account_peppol_response, account_qr_code_sepa, analytic, api_doc, auth_passkey
auth_passkey_portal, auth_signup, auth_totp, auth_totp_mail, auth_totp_portal, base
base_iban, base_import, base_import_module, base_install_request, base_setup, base_vat
bus, certificate, digest, google_gmail, html_editor, iap
iap_mail, l10n_es, l10n_es_edi_facturae, mail_bot, microsoft_outlook, partner_autocomplete
payment, privacy_lookup, product, resource, resource_mail, rpc
sms, snailmail, snailmail_account, spreadsheet, spreadsheet_account, spreadsheet_dashboard
spreadsheet_dashboard_account, uom, web, web_tour, web_unsplash, portal
onboarding, http_routing, phone_validation
```

![lol](capturas/02.png)

A continuación instalé **Contactos, Ventas, Compras e Inventario**. Compras permite guardar el proveedor habitual y su precio de compra en cada producto. Inventario permite controlar las existencias de los equipos.

![lol](capturas/03.png)

## Apartado 4. Configuración de la empresa

### Ejercicio 2. Configuración de ParguelaPlus

#### Datos de la compañía

En **Ajustes → Usuarios y compañías → Compañías**, abrí la compañía que venía creada y la configuré con los datos de la hoja **Empresa**.

| Campo | Valor |
| --- | --- |
| Razón social | ParguelaPlus S.L. |
| NIF | `ESB36102341` |
| Dirección | Rúa Venezuela 45, bajo |
| Código postal | `36203` |
| Ciudad | Vigo |
| Provincia | Pontevedra |
| País | España |
| Teléfono | +34 986 555 100 |
| Correo | info@parguelaplus.example |
| Web | https://parguelaplus.example |
| Moneda | EUR |

![lol](capturas/04.png)

#### Ajustes de facturación

En **Facturación → Configuración → Ajustes**, revisé la localización fiscal de España y el IVA predeterminado del **21 % de bienes** para ventas y compras. El plan contable que pide el enunciado es **PYMEs 2008**.

![lol](capturas/05.png)

#### Diario de banco

En **Facturación → Configuración → Diarios**, abrí el diario **Banco** y guardé el IBAN de la hoja **Empresa** en el campo **Número de cuenta bancaria**.

![lol](capturas/06.png)

#### Funciones contables

En **Ajustes → Usuarios y compañías → Usuarios**, abrí la ficha de **Administrator**. Con el modo desarrollador activo, encontré la casilla **Mostrar características de contabilidad completas** en la sección **Permisos extra**.

![lol](capturas/07.png)


El diseño del PDF se comprobará al imprimir la primera factura de la práctica.


## Apartado 5. Importación de contactos y productos

### Ejercicio 3. Importación de datos

Preparé los archivos CSV a partir de `datos_parguelaplus.xlsx`. Los guardé en UTF-8 dentro de `datos/importacion/`, con el mismo contenido que utilicé para importarlos en Odoo. Antes de cada carga comprobé la asignación de las columnas y pulsé **Probar**.

### Orden de importación

| Orden | Fichero | Registros importados |
| --- | --- | ---: |
| 1 | `01-etiquetas.csv` | 13 etiquetas de contacto |
| 2 | `02-clientes-proveedores.csv` | 8 clientes y 5 proveedores |
| 3 | `03-personas-contacto.csv` | 12 personas de contacto |
| 4 | `04-categorias-producto.csv` | 6 categorías de producto |
| 5 | `05-productos.csv` | 13 productos |

### Etiquetas de contacto

De las hojas **Clientes** y **Proveedores** saqué los valores de la columna **Tipo**. Separé las etiquetas que venían juntas en una misma celda, como `Cliente, Mayorista`, y eliminé las repetidas. Importé las 13 etiquetas desde **Contactos → Configuración → Etiquetas**.

![Lista de las 13 etiquetas importadas](capturas/08.png)

### Empresas y autónomos

Junté las hojas **Clientes** y **Proveedores** en un CSV. Añadí el prefijo `ES` a los NIF españoles y `+34` a los teléfonos españoles que venían sin prefijo. Marqué como individuos a **Ferretería O Castro** y **Marta Gómez Fernández** porque en la hoja figuran como autónomos.

Importé los registros desde la lista principal de **Contactos**. Cada registro conserva un ID externo basado en su código original, como `parguela_c001` o `parguela_p001`.

![Lista de clientes y proveedores importados](capturas/09.png)

### Personas de contacto

Utilicé el campo `parent_id/id` para vincular a cada persona con la empresa correspondiente. Por ejemplo, Lucía Pereira Lago y Brais Otero Sanmartín quedaron vinculados a **Distribuciones Atlántico S.L.** mediante el ID externo `parguela_c001`.

![Lucía y Brais vinculados a Distribuciones Atlántico](capturas/010.png)

### Categorías de producto y cuentas contables

Comprobé los códigos completos en el **Plan contable** y los incluí en el CSV de categorías. Asigné la cuenta de gastos `600000` (Compras de mercaderías) a las seis categorías. Para ingresos asigné `705000` (Prestaciones de servicios) a **Servicios** y `700000` (Ventas de mercaderías) a **Formación, Hardware, Periféricos, Redes y Software**.

![Categoría Servicios con sus cuentas contables](capturas/011.png)

### Productos, impuestos y proveedores

Exporté desde Odoo los ID externos de los impuestos de ventas y compras: el **21 % para bienes**, el **21 % para servicios** y el **4 % para bienes**. Usé esos ID en el CSV de productos para asignar los impuestos a cada ficha. Las licencias y los servicios llevan el 21 % de servicios, y el manual `ED-001` lleva el 4 % de bienes.

También incluí los precios de venta, los costes, las categorías y el control de stock indicado en la hoja. En los productos con proveedor habitual indiqué su ID externo y el precio de compra.

Tras importar 13 productos y crear el pack `KIT-001` a mano, el catálogo de ParguelaPlus quedó con las **14 referencias del Excel**. La vista general muestra **17 registros** porque también aparecen `DUA10`, `DUA21` y `DUA4`, tres productos de valoración de IVA en importaciones.

![Catálogo de ParguelaPlus y registros DUA de Odoo](capturas/012.png)

Para comprobar la importación, abrí la ficha de `HW-001` (Portátil Pro 14″). Verifiqué que tanto el impuesto de venta como el de compra eran del **21 % para bienes** (`21% B`).

![Impuestos de venta y compra de HW-001](capturas/013a.png)

En la pestaña **Compra**, comprobé que el proveedor era **Infodistribución Galicia S.A.** y que el precio de compra era de **640,00 €**.

![Proveedor y precio de compra de HW-001](capturas/013b.png)

### Ajustes manuales

- **`SV-001` · Hora de soporte técnico.** Activé las unidades de medida y seleccioné **Horas**. El precio quedó en **40,00 € por hora sin IVA** y el coste en **0,00 €**.
- **`KIT-001` · Pack puesto de trabajo.** Creé el producto como **Combinación**, con un precio de **1.199,00 €**. Añadí una unidad de cada componente según la hoja **Composición de packs**: `HW-001`, `HW-003`, `HW-004` y `SV-002`.
- **Ferretería O Castro.** Asigné la posición fiscal **Recargo de equivalencia** y marqué **Detectar automáticamente** en su configuración.
- **Tecnologias do Minho Lda.** Comprobé que el país fuera Portugal y asigné la posición fiscal **Régimen Intracomunitario**.

### Incidencias y soluciones

| Incidencia | Solución |
| --- | --- |
| El importador buscaba `Cliente,Mayorista` como categoría de una etiqueta. | Había abierto el CSV desde la vista de etiquetas. Volví a la lista principal de Contactos y lo importé desde allí. |
| Odoo no encontraba `A Coruña` en el campo Provincia. | Cambié el valor de la provincia a `A Coruña (La Coruña)` en las dos filas afectadas. Conservé la ciudad que figuraba en cada ficha. |
| Una persona de contacto aparecía como compañía. | Añadí `is_company=False` al CSV de personas y repetí la importación con los mismos ID externos para actualizar las fichas. |

## Apartado 6. Numeración de las facturas

### Ejercicio 4. Numeración correlativa

Antes de crear las facturas, dupliqué la base `real` desde el gestor de bases de datos de Odoo. Llamé a la copia `real_antes_facturas` y dejé desmarcada la opción **Neutralize** para conservar la configuración en el duplicado. Después volví a entrar en `real` para registrar las facturas.

![Base real y duplicado anterior a las facturas](capturas/014.png)

En la primera factura de cliente escribí `F2026-0101` antes de confirmarla. Introduje las siguientes en orden de fecha y dejé que Odoo asignara los números automáticamente. En la lista final comprobé que las seis facturas estaban registradas y que la serie iba de `F2026-0101` a `F2026-0106` sin saltos. La captura 17 muestra la serie completa.

## Apartado 7. Facturas de octubre

### Ejercicio 5. Facturas emitidas y recibidas

Introduje las facturas a mano a partir de las hojas **Facturas emitidas** y **Facturas recibidas** de `datos_parguelaplus.xlsx`. Comprobé los importes y dejé todas las facturas pendientes de cobro o de pago para la UD3.

#### Facturas emitidas

| Número | Fecha | Cliente | Base | Total |
| --- | --- | --- | ---: | ---: |
| `F2026-0101` | 02/10/2026 | Distribuciones Atlántico S.L. | 3.011,70 € | 3.644,16 € |
| `F2026-0102` | 06/10/2026 | Academia Castelao S.Coop. | 1.520,80 € | 1.840,17 € |
| `F2026-0103` | 09/10/2026 | Ferretería O Castro | 249,00 € | 314,24 € |
| `F2026-0104` | 15/10/2026 | Tecnologias do Minho Lda. | 2.650,50 € | 2.650,50 € |
| `F2026-0105` | 21/10/2026 | Hotel Ría de Arousa S.A. | 480,00 € | 580,80 € |
| `F2026-0106` | 28/10/2026 | Clínica Dental Miramar S.L. | 1.228,00 € | 1.477,38 € |
| **Total** | | | **9.140,00 €** | **10.507,25 €** |

En la factura de **Ferretería O Castro** comprobé que las dos líneas tenían **IVA del 21 %** y **recargo de equivalencia del 5,2 %**. El IVA sumó **52,29 €** y el recargo **12,95 €**. También comprobé que la factura de Distribuciones Atlántico llevaba el IVA del 21 % sin recargo.

![Factura F2026-0103 con IVA y recargo de equivalencia](capturas/015.png)

En la factura de **Tecnologias do Minho**, la posición fiscal **Régimen Intracomunitario** aplicó el impuesto `0% UE B`. La base y el total quedaron en **2.650,50 €**. Corregí la fecha de la factura al **15/10/2026** y comprobé que al confirmarla de nuevo conservaba el número `F2026-0104`.

![Factura intracomunitaria F2026-0104 con IVA del 0 %](capturas/016.png)

La lista de facturas de cliente muestra los seis números consecutivos, las fechas de octubre y el estado **Registrado**.

![Lista de facturas emitidas con la numeración correlativa](capturas/017.png)

Imprimí la factura `F2026-0101` en PDF. Comprobé que aparecen el logo, el nombre, el NIF, la dirección y el IBAN de **ParguelaPlus S.L.**, además del número de factura y el total de **3.644,16 €**.

![PDF de la factura F2026-0101](capturas/018.png)

#### Facturas recibidas

Guardé el número original de cada proveedor en el campo **Referencia de factura**. Odoo asignó por separado el número interno al registrar cada factura.

| Proveedor | Referencia original | Base | Total a pagar |
| --- | --- | ---: | ---: |
| Infodistribución Galicia S.A. | `ID-77812` | 5.635,00 € | 6.818,35 € |
| Licencias Atlántico S.L. | `LA/2026/0458` | 1.468,00 € | 1.776,28 € |
| Telecomunicaciones Vigo S.L. | `TV-26-10-0093` | 89,00 € | 107,69 € |
| Marta Gómez Fernández | `MG-2026-041` | 250,00 € | 265,00 € |
| Inmobiliaria Bouzas S.L. | `AL-2026-10` | 1.100,00 € | 1.122,00 € |
| **Total** | | **8.542,00 €** | **10.089,32 €** |

En las facturas de fibra, asesoría y alquiler introduje una línea con descripción y dejé vacío el campo **Producto**. Para la fibra utilicé la cuenta `629000`, para la asesoría la `623000` y para el alquiler la `621000`.

En la factura de **Marta Gómez Fernández** apliqué el **21 % de IVA** y la **retención del 15 %**. Sobre una base de **250,00 €**, el IVA sumó **52,50 €** y la retención restó **37,50 €**, con un total a pagar de **265,00 €**. En la factura del alquiler, el IVA de **231,00 €** y la retención del **19 %** (**209,00 €**) dejaron un total a pagar de **1.122,00 €**.

![Factura de asesoría con retención del 15 %](capturas/019.png)

En la lista final comprobé que las cinco facturas figuraban como **Registrado** y que cada una mostraba la referencia original del proveedor. En esta vista Odoo muestra los importes de compra en negativo. En cada ficha, el importe adeudado aparece en positivo.

![Lista de facturas recibidas con las referencias de proveedor](capturas/020.png)

## Apartado 8. Exportación y verificación

### Ejercicio 6. Exportación y comparación de datos

Exporté los registros de Odoo en formato XLSX con la opción **Compatible con la importación** activada para incluir los ID externos. Guardé los archivos en `datos/exportacion/` y comparé los recuentos con `datos_parguelaplus.xlsx`. En las hojas de facturas conté los números de factura distintos, ya que una misma factura puede ocupar varias filas.

| Modelo | Registros en el Excel original | Registros exportados de Odoo | Diferencia y causa |
| --- | ---: | ---: | --- |
| Clientes | 8 | 8 | 0 |
| Proveedores | 5 | 5 | 0 |
| Personas de contacto | 12 | 12 | 0 |
| Productos | 14 | 14 | 0. Excluí `DUA10`, `DUA21` y `DUA4` porque son registros de valoración de IVA de Odoo que no forman parte del catálogo de ParguelaPlus. |
| Facturas emitidas | 6 | 6 | 0 |
| Facturas recibidas | 5 | 5 | 0 |

#### Comprobación de contactos y facturas

Comparé el **NIF, la dirección y el teléfono** de Distribuciones Atlántico S.L., Clínica Dental Miramar S.L. e Infodistribución Galicia S.A. Los datos coincidían con el Excel original teniendo en cuenta los ajustes de importación: el prefijo `ES` en los NIF, el `+34` en los teléfonos y el nombre de provincia `A Coruña (La Coruña)`.

En la exportación compatible de las facturas emitidas, Odoo generó dos columnas `id` con los mismos valores aunque seleccioné «ID externo» una sola vez. Conservé ambas columnas y comprobé las seis facturas por su número. El campo «Total (Impuestos incluidos)» exportaba el valor de edición rápida, que salía a cero. Para verificar los importes utilicé el total de la lista de Odoo que se ve en la captura 17. Las seis facturas sumaban **10.507,25 €**, igual que en la tabla del apartado 7.

#### Exportación para la gestoría

Guardé una exportación aparte de los ocho clientes en `datos/exportacion/07-clientes-gestoria.xlsx`. Incluí únicamente **nombre, NIF y dirección postal** (calle, código postal, ciudad, provincia y país).

## Apartado 9. Un módulo más para ParguelaPlus

### Ejercicio 7. Módulo adicional: Proyecto

Elegí **Proyecto** porque ParguelaPlus ofrece soporte técnico y mantenimiento informático. El tablero permite ver qué trabajos están pendientes, cuáles se están realizando y cuáles se han terminado. Para este servicio, ese seguimiento era más útil que gestionar ventas en caja con **Punto de venta** o fichas de personal con **Empleados**.

Consulté la [documentación de Proyecto en Odoo 19](https://www.odoo.com/documentation/19.0/applications/services/project/project_management.html). En mi instalación **Community** pude crear el proyecto, configurar sus etapas y añadir tareas en la vista Kanban.

Creé el proyecto **Mantenimiento informático – Hotel Ría de Arousa**, basado en el servicio de mantenimiento mensual de la factura `F2026-0105`. Configuré las etapas **Pendiente**, **En curso** y **Hecho**, y añadí la tarea de mantenimiento en **Pendiente**. Dejé desmarcada la opción **Facturable**, ya que el servicio ya estaba incluido en esa factura.
![Tablero del proyecto de mantenimiento de Hotel Ría de Arousa](capturas/021.png)


## Apartado 10. Copia de seguridad final
### Ejercicio 8. Copia final

Generé una copia de seguridad de la base `real` en formato ZIP desde el gestor de bases de datos de Odoo. Con fecha `29/11/2026` y comprobé que contiene `dump.sql` y la carpeta `filestore/`. La copia se entrega por separado en el aula virtual.

## Incidencias

| Fecha | Síntoma | Causa | Solución |
| --- | --- | --- | --- |
| 25/11/2026 | Tras instalar Facturación, la vista de aplicaciones mostraba solo ese módulo. | Seguían activos los filtros **Aplicaciones** y **Módulo: fact**. | Quité esos dos filtros y dejé únicamente **Instalado**. Así pude comprobar los **57 módulos** visibles tras instalar Facturación, incluidos los que ya venían en la base. |
| 26/11/2026 | No encontraba el menú **Plan de cuentas** que menciona el enunciado. | En mi instalación, el menú aparece con el nombre **Plan contable**. Al principio comprobé las cuentas desde la ficha de una categoría. | Localicé **Facturación → Configuración → Plan contable** y confirmé el código `705000` de Prestaciones de servicios. |
| 29/11/2026 | El importador de etiquetas mostraba la opción de subir un archivo, pero no ofrecía una plantilla. | En la pantalla de importación de etiquetas no aparecía el botón **Descargar plantilla** indicado en la guía. | Preparé un CSV UTF-8 con las columnas `id` y `name`. Separé los valores de la columna **Tipo** y eliminé los repetidos para importar 13 etiquetas. |
| 29/11/2026 | Odoo buscaba `Cliente,Mayorista` en el campo **Categoría** y dejaba campos como ciudad y teléfono sin asignar. | Abrí el CSV de clientes y proveedores desde la vista que quedó abierta tras importar las etiquetas. | Cancelé la carga y abrí el importador desde la lista principal de **Contactos**. Allí asigné la columna `category_id` al campo **Etiquetas**. |
| 29/11/2026 | Odoo rechazaba `A Coruña` en el campo **Provincia** en dos contactos. | El nombre de la provincia en el Excel era distinto del que usa Odoo. | Cambié el valor de `state_id` a `A Coruña (La Coruña)` en Clínica Dental Miramar e Infodistribución Galicia. Conservé las ciudades originales. |
| 29/11/2026 | Lucía Pereira Lago aparecía como compañía. | El primer CSV de personas de contacto no especificaba el campo `is_company`. | Añadí `is_company=False` a las 12 personas y volví a importar con los mismos ID externos para actualizar sus fichas. Comprobé que Lucía y Brais aparecían vinculados a Distribuciones Atlántico. |
| 29/11/2026 | La importación de productos se bloqueaba con el aviso «Un producto de combinación debe incluir al menos una opción de combinación». | El CSV definía `KIT-001` como **Combinación** sin incluir sus opciones. | Importé los otros 13 productos por CSV y creé `KIT-001` a mano con los cuatro componentes de la hoja **Composición de packs**. |
| 29/11/2026 | En la ficha de `SV-001` no aparecía el selector de unidad de medida. | La opción **Unidades de medida y empaquetados** estaba desactivada. | Activé la opción desde **Inventario → Configuración → Ajustes** y seleccioné **Horas** en `SV-001`. Mantuve el precio de venta en **40,00 € por hora sin IVA**. |
| 29/11/2026 | La vista de productos mostraba 17 registros y el catálogo del Excel tenía 14. | La vista incluía también `DUA10`, `DUA21` y `DUA4`, tres registros de valoración de IVA en importaciones. | Revisé las referencias y comprobé que estaban los 14 productos de ParguelaPlus. Excluí los tres DUA al exportar el catálogo para la comparación. |
| 29/11/2026 | La primera factura de cliente mostraba un recargo del **5,2 %** junto al IVA del **21 %**. | El borrador de Distribuciones Atlántico incluía el recargo de equivalencia previsto para Ferretería O Castro. | Quité el recargo del borrador de `F2026-0101` y mantuve el IVA del 21 %. Antes de confirmar comprobé que el total era **3.644,16 €**. |
| 29/11/2026 | La factura intracomunitaria `F2026-0104` mostraba **29/11/2026** como fecha de factura. | Introduje el **15/10/2026** en **Fecha de vencimiento** en lugar de **Fecha de factura**. | Restablecí la factura a borrador, corregí la fecha al **15/10/2026** y la confirmé de nuevo. Conservó el número `F2026-0104`, el IVA del 0 % y el total de **2.650,50 €**. |
| 29/11/2026 | `ID-77812` aparecía como número interno y el campo **Referencia de factura** estaba vacío. | Escribí la referencia del proveedor en el campo reservado al número interno de Odoo. | Restablecí la factura a borrador, puse `ID-77812` en **Referencia de factura** y dejé que Odoo asignara el número interno `FACTU/2026/10/0001`. |
| 29/11/2026 | La factura de fibra y telefonía mostraba la cuenta `600000` y el impuesto `21% B`. | La línea sin producto quedó con los valores de mercaderías. | Restablecí la factura a borrador y cambié la cuenta a `629000` (**Otros servicios**) y el impuesto a `21% S` de compras. Volví a confirmar y comprobé que el total seguía siendo **107,69 €**. |
| 29/11/2026 | En el XLSX de facturas emitidas, la columna de totales mostraba **0,00 €** en las seis facturas. | El campo etiquetado **Total (Impuestos incluidos)** se exportó como `quick_edit_total_amount`, que corresponde a la edición rápida. | Verifiqué los importes con el total de la lista de facturas de Odoo. La suma de **10.507,25 €** coincidía con la tabla del apartado 7, como se ve en la captura 17. |
| 29/11/2026 | El XLSX de facturas emitidas tenía dos columnas `id` idénticas. | La exportación compatible incluyó dos veces el ID externo, aunque en el selector de campos figuraba una sola vez. | Conservé el XLSX tal como lo generó Odoo. Comprobé las seis filas por el número de factura y anoté la duplicación de la columna. |

## 10. Declaración de uso de IA

Utilicé **Claude** principalmente para preparar y corregir los CSV de importación en Odoo 19. Me ayudó a convertir las hojas del Excel en archivos compatibles con el importador, enlazar personas con empresas mediante ID externos y asignar a los productos los impuestos y proveedores correspondientes. También lo utilicé para resolver dudas durante la práctica y redactar el README a partir de las comprobaciones que hice en Odoo.

Revisé y probé los CSV en mi instalación. Ajusté la provincia de dos contactos al nombre que reconoce Odoo, añadí `is_company=False` para que las personas de contacto quedaran como individuos y retiré `KIT-001` del CSV de productos. Configuré el pack a mano con los cuatro componentes del Excel, porque Odoo exigía que tuviera opciones de combinación al guardarlo.

### Prompt:

> A partir de `datos_parguelaplus.xlsx` y del apartado 5 del enunciado, ayúdame a preparar los CSV de importación para Odoo 19. Respeta el orden de carga y usa ID externos para enlazar las personas con sus empresas y los productos con sus categorías y proveedores. Utiliza los ID de impuestos que exporté de mi Odoo. Dame cada CSV listo para copiar y dime qué campos debo comprobar al pulsar **Probar**. Si un registro necesita un ajuste manual, indícame cuál y por qué.