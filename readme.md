# Tarea 011 – Implantación de Odoo 19 Community

Franco Naraza

# Tarea 011 – Configuración y carga de datos en Odoo 19

**Franco Naraza · 2.º DAM · Sistemas de Xestión Empresarial**

Para esta práctica he vuelto a crear la base `real` de Odoo 19 Community en español, con España como país y sin datos de demostración. En esta base he empezado a configurar Odoo para ParguelaPlus S.L.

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


