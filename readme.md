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
