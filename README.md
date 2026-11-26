# Soda A Lo Tico — demo del sistema de pedidos

Demo navegable (una sola página, sin backend) del **sistema de pedidos de una soda de
comida típica costarricense en Escazú, San José**. Muestra cómo se toman los pedidos que
hoy se pierden entre las apps de entrega y el chat, y cuánta comisión se evita al atenderlos
directo.

## Qué muestra

- **Entrada**: botón «Entrar al sistema» y «Ver el recorrido guiado».
- **Panel del día**: pedidos nuevos sin confirmar, en preparación, listos, entregados hoy,
  mesas ocupadas y cobros por verificar (SINPE/efectivo/tarjeta), con el desglose de pedidos
  por origen y lo que hay que resolver ahora.
- **Bandeja de pedidos** (pantalla clave): tablero por estado —**nuevo → confirmado → en
  preparación → listo → entregado / cancelado**— con los pedidos que entran por **WhatsApp,
  en mesa y para llevar** (y por app de entrega). Cada tarjeta muestra origen, cliente,
  platos con cantidad, total en colones, hora y acciones para avanzar el estado. Al abrir un
  pedido: detalle, historial con horas y botón **«avisar al cliente por WhatsApp»** con la
  maqueta del mensaje (desde el número de la soda).
- **Mesas**: mapa simple del salón (libre / ocupada / por limpiar), cuenta abierta por mesa
  con sus platos y **cierre de cuenta con desglose**; la mesa queda por limpiar.
- **Cocina (comandas)**: los pedidos en preparación ordenados por hora de entrada, con el
  tiempo de espera y la nota del cliente; botón «listo».
- **Carta e inventario**: platos por sección con **precio editable** y **stock/agotado**, más
  el aviso cuando un insumo de bodega baja del mínimo y los platos más pedidos del día.
- **Clientes**: ficha con contacto, zona, historial de pedidos, ticket promedio y notas.
- **Caja del día**: ventas por método (**SINPE Móvil, efectivo, tarjeta, app de entrega**),
  cobros por verificar y **la pantalla que vende: la comisión evitada** — el mismo pedido por
  una app de entrega (con su comisión de ejemplo del 25 %) contra el mismo pedido directo por
  WhatsApp o para llevar, con el **acumulado del mes** y el detalle pedido por pedido.
- **Informes**: gráficos propios en SVG/CSS de ventas por día de la semana, hora punta
  (desayuno vs almuerzo), platos más vendidos del mes y ticket promedio por día.
- **Recorrido guiado**: tour de **8 pasos** sobre la interfaz, con Atrás / Siguiente / Salir,
  contador «Paso N de 8», teclado (← → Esc) y modo automático.

## Datos

Todos los datos son **de ejemplo** y se generan en el navegador con una semilla fija relativa
a la fecha de hoy, así que la jornada nunca aparece vacía. No hay backend ni base de datos.
**No se envía ni se guarda nada**: el aviso por WhatsApp y el alta de pedidos son maquetas.

Datos reales del negocio usados en la demo: nombre **Soda A Lo Tico**, dirección **Calle 130,
Escazú, San José** y WhatsApp **+506 8512 0196**. Los precios, clientes y montos son ficticios.

## Cómo verla

Abrir `index.html` en cualquier navegador, o publicar el `Dockerfile` (nginx) en un hosting
estático. No requiere build.

---

Demo de referencia hecho por Nocodeveloper. Los datos son de ejemplo.
