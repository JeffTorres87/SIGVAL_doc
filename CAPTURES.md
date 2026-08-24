# Guion de capturas para portafolio

Usar exclusivamente la base creada por `sigval:demo:prepare`. Antes de capturar, comprobar que no se vean `.env`, contraseñas, tokens, consola, URL con parámetros sensibles ni datos ajenos al `DemoSeeder`.

| Orden | Pantalla | Ruta | Qué debe verse |
|---:|---|---|---|
| 1 | Login | `/login` | Marca SIGVAL, formulario y aviso visible `SUNAT · SIMULADOR` |
| 2 | Dashboard | `/app/dashboard` | KPI, gráfico de ventas, últimas operaciones y stock bajo |
| 3 | Venta | `/app/ventas` | Modal de registro con cliente, productos y desglose base/IGV/total |
| 4 | Cobranza | `/app/ventas` | Pestaña CxC y detalle de movimientos de una cuenta parcial |
| 5 | Catálogo | `/app/maestros/productos` | Productos y servicios ficticios, estado e IGV |
| 6 | Inventario | `/app/inventario` | Stock por almacén y kardex con filtros |
| 7 | Traslado | `/app/traslados` | Detalle del traslado Demo y guía relacionada |
| 8 | Documentos | `/app/documentos/comprobantes` | Comprobante, documento original y nota relacionada; banner simulador |
| 9 | Reportes | `/app/reportes` | Resumen y tabla con filtros del periodo demo |
| 10 | Auditoría | `/app/auditoria` | Usuario, acción, entidad, fecha y metadatos sanitizados |

Formato recomendado: PNG, viewport de escritorio entre 1440×900 y 1600×1000, sin recortar elementos esenciales. Conservar de seis a ocho imágenes finales; las capturas 1, 2, 3, 6, 7 y 8 son prioritarias.

## Capturas obtenidas

Se guardaron ocho capturas reales, generadas contra la base MariaDB aislada de demostración:

- `screenshots/01-login.png`
- `screenshots/02-dashboard.png`
- `screenshots/03-venta.png`
- `screenshots/04-inventario.png`
- `screenshots/05-traslado-guia.png`
- `screenshots/06-documentos-nota.png`
- `screenshots/07-auditoria.png`
- `screenshots/08-reportes.png`
