# SIGVAL — Sistema Integral de Gestión de Ventas y Almacen

SIGVAL es una aplicación web de gestión comercial creada para demostrar el diseño de un backend transaccional consistente y una experiencia administrativa completa para ventas, compras, inventario y documentos empresariales.

## El problema

Una operación comercial pequeña o mediana necesita mantener sincronizados ventas, pagos, cuentas por cobrar, compras, existencias y documentos. Cuando cada proceso se gestiona por separado aparecen saldos incorrectos, stock inconsistente y poca trazabilidad.

## La solución

SIGVAL concentra esos recorridos en una interfaz responsive y una API protegida por roles. Las anulaciones revierten los efectos financieros y de inventario, el kardex conserva trazabilidad y los documentos mantienen vínculos con sus operaciones originales.

## Stack

- PHP 8.2 y Laravel 12
- Laravel Sanctum
- MySQL/MariaDB
- Blade, Tailwind CSS 4, Axios y Vite 7
- PHPUnit 11

## Arquitectura a alto nivel

```text
Blade + módulos JavaScript
          │ Axios / JSON
          ▼
API Laravel ── autenticación y matriz de roles
          │
          ├── servicios de dominio transaccionales
          ├── cálculo tributario configurable
          ├── auditoría
          └── MySQL/MariaDB
```

## Funcionalidades destacadas

- Dashboard comercial con indicadores y gráficos.
- Maestros de empresa, sucursales, almacenes, personas y productos.
- Ventas al contado y crédito, pagos parciales y cuentas por cobrar.
- Compras, stock por almacén y kardex.
- Traslados entre sedes con guía relacionada.
- Comprobantes y notas con trazabilidad financiera.
- Autorización por rol y aislamiento por sucursal.
- Auditoría de operaciones críticas.
- Escenario de demostración reproducible sobre MariaDB aislado.

## Roles demostrados

- Administrador
- Ventas
- Supervisor de almacén

## Recorrido visual

Las capturas se obtuvieron de una instancia local preparada con los datos ficticios de `DemoSeeder`.

![Inicio de sesión de SIGVAL](screenshots/01-login.png)

![Dashboard comercial](screenshots/02-dashboard.png)

![Registro de venta con cálculo tributario](screenshots/03-venta.png)

![Inventario por almacén](screenshots/04-inventario.png)

![Traslado con guía relacionada](screenshots/05-traslado-guia.png)

![Nota de débito e impacto financiero](screenshots/06-documentos-nota.png)

También se incluyen vistas de auditoría y reportes operativos en la carpeta `screenshots/`.

## Estado

**v1 Demo / Portfolio.** El flujo funcional previsto está cerrado y dispone de pruebas automatizadas y preparación reproducible.

SUNAT es un **SIMULADOR**: no existe comunicación productiva, firma digital ni facturación electrónica real. SIGVAL tampoco es actualmente un SaaS ni una solución multitenant.

## Código fuente

El código fuente se mantiene en un repositorio privado. Este material público está orientado a presentar decisiones de arquitectura, alcance funcional y calidad técnica sin distribuir la implementación.
