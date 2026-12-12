# Cuentas por cobrar

App para la cobranza de clientes de ruta. Trabaja **por visita**, igual que la hoja de Excel: por cada cliente se captura monto, abono y devolución/ajuste, y calcula la deuda anterior y la actual; al final hace el corte (abonos + otros contra el efectivo entregado). También: antigüedad de saldos, hoja de cobro para imprimir, recordatorio por WhatsApp (enlace `wa.me`), unir clientes repetidos e **importar el Excel de rutas** (F9 → Importar Excel).

Dirección: https://redconsolucion-spec.github.io/cobranza/ · se instala como app con su propio ícono (botón **Instalar app** arriba, o el menú del navegador).

- Los datos se guardan solo en el navegador de cada equipo (clave `cxc_pdv`), separados de los de órdenes de compra. Respáldalos con **F9 Copiar CSV**.
- Teclas: Esc limpiar filtros · F1 buscar · F2 cliente nuevo · F3 visita de ruta · F4 abono o cargo suelto · F5 recordatorio · F6 rutas · F7 elegir ruta · F8 hoja de cobro · F9 visitas (historial, importar Excel, CSV) · F10 editar cliente.
- **Importar Excel:** cada hoja es una ruta y cada bloque con encabezado `CLIENTE · MONTO · DEUDA ANTERIOR · ABONO · DEUDA ACTUAL` es una visita. La deuda actual de la hoja manda; si no cuadra con monto y abono, la diferencia queda como ajuste. Los bloques sin fecha se fechan repartiéndolos entre los que sí la tienen (se marcan con ≈ y se pueden corregir). Se puede volver a importar: reemplaza solo lo importado antes.

| Archivo | Qué es |
|---|---|
| `index.html` | Toda la app de cobranza (HTML, estilos y código) |
| `manifest.webmanifest` | Nombre, ícono y colores al instalarla |
| `sw.js` | La guarda para usarla sin internet. Al cambiar `index.html`, sube `CACHE` (`cxc-v4` → `cxc-v5`) |
| `icons/` | Íconos de la app de cobranza |

## Instalar en el celular

- **Android (Chrome):** abre la página y toca **Instalar app** arriba (o menú ⋮ → **Agregar a la pantalla principal** → **Instalar**).
- **iPhone (Safari):** botón **Compartir** → **Agregar a pantalla de inicio**.

Esta app vive en su propio repo para tener su propia dirección: Chrome en Android no la dejaba instalar cuando estaba dentro de la carpeta de Órdenes de compra.
