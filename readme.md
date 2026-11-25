# Tarea 011 – Implantación de Odoo 19 Community

Franco Naraza

## Ejercicio 1. Instalación de Facturación y sus dependencias

En la base `real` activé el modo desarrollador y consulté la ficha de
Facturación (`account`). En **Datos técnicos → Dependencias** aparecen
`base_setup`, `onboarding`, `product`, `analytic`, `portal` y `digest`.

![Dependencias directas de Facturación](capturas/01.png)

Después de instalar Facturación, abrí Aplicaciones, quité el filtro
«Aplicaciones» y dejé solo «Instalado». En ese momento había **57 módulos
instalados**, incluidos los módulos base que ya estaban en Odoo.

![Módulos instalados tras instalar solo Facturación](capturas/02.png)

Los módulos que aparecían en la lista eran:

