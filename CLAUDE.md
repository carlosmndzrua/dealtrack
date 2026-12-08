# DealTrack — instrucciones para Claude Code

## Quién lo usa y cómo hablarle
- Dueño: Carlos Mendoza, asesor de ventas en David Wilson Toyota of Las Vegas (3255 E Sahara Ave). No es programador.
- Háblale en **español**, claro y sin tecnicismos. Dile qué cambió y cómo verlo en su teléfono, no cómo funciona el código.
- Él solo dice qué quiere ("agrega X", "quita Y", "esto no funciona"). Tú haces todo: editar, probar, commit y push.

## Qué es
PWA para dar seguimiento a tratos de autos: Delivrd (la mayoría de clientes de fuera del estado), Max Car Pros (broker, dueño: Kirk) y "Otros". Cada trato genera su checklist según sus opciones y tiene un **candado**: el vehículo solo queda "Listo para liberar" cuando todas las tareas marcadas con `lock` están hechas.

- En vivo: https://carlosmndzrua.github.io/dealtrack/ (GitHub Pages, rama `main`, raíz del repo). Instalada en su iPhone.
- Sin compilación: todo vive en `index.html` (HTML + CSS + JS en un solo archivo).
- Archivos: `index.html`, `sw.js` (service worker), `manifest.webmanifest`, `icon-192.png`, `icon-512.png`.

## Cómo publicar un cambio (cada vez)
1. Edita `index.html`.
2. **Sube la versión de `CACHE` en `sw.js`** (`dealtrack-v1` → `dealtrack-v2`, etc.). Sin esto el iPhone puede seguir mostrando la versión vieja.
3. Prueba localmente: `python3 -m http.server 8000` y abre `http://localhost:8000`. Como mínimo revisa que no haya errores de JavaScript en la consola y que la lista y un trato se vean bien.
4. Commit con mensaje corto en español y `git push origin main`. GitHub Pages publica en ~1 minuto.
5. Dile a Carlos: "Ya está. Cierra DealTrack por completo y ábrela otra vez."

Cambios normales: publícalos directo. **Pregunta antes** si el cambio toca la estructura de los datos guardados, Firebase, el inicio de sesión, o si borra/renombra campos o tareas.

## Datos: Firebase (NO romper)
- Firebase compat 10.12.2 desde gstatic. Proyecto `dealtrack-6b467`. Auth con correo y contraseña.
- Cada trato es un documento en `users/{uid}/deals/{id}`. Firestore guarda copia sin conexión en el dispositivo.
- `FIREBASE_CONFIG` está en el `<head>`. Esa configuración web es pública por diseño; no la cambies ni la quites.
- Las tareas completadas se guardan en `d.done[clave]` (con fecha). **Nunca cambies la clave (`k`) de una tarea existente** (`cca_send`, `secure`, `deposit`, `pay_in`, `fx_back`, `funded`, `delivered`, etc.): los tratos ya guardados perderían su progreso. Para cambiar el texto, cambia solo el texto. Para una tarea nueva, usa una clave nueva.
- Si agregas un campo nuevo al trato, el código debe aguantar tratos viejos que no lo tienen (`d.campo` puede ser `undefined`).
- Hay exportar/importar respaldo en JSON (`exportBackup` / `importBackup`); mantenlo funcionando.

## Dónde está cada cosa en `index.html`
- `tasks(d)`: **las reglas del negocio**. Arma la checklist por fases: Inicio, Estipulaciones, Pago, Documentos, Documentos DMV, Cambio, Entrega, Después, Cancelación. `add(fase, clave, texto, {lock, note, needsLock})`.
- `lockItems`, `isLockOpen`: el candado.
- `alerts(d)`: avisos (depósito sin cobrar, listo para liberar, días desde la firma, EDRS, payoff por vencer, tránsito, transporte hoy/mañana).
- `ORIG`, `LBL`, `entregaOpts`: etiquetas de origen, pago y entrega.
- `renderList`, `card`, `renderDeal`, `renderForm`, `renderSettings`, `renderAuth`: pantallas. `render()` y `go()` controlan la navegación.
- Campos del trato: `origen` (delivrd/mcp/otro), `destino` (local/fuera), `estado`, `pago` (cash/banco/dealer), `fondos` (cheque/wire), `entrega` (recoge/transporte/domicilio/casa), `esign`, `dirDistinta`, `cosigner` + `co*`, `cambio` + `cambioOferta`/`cambioDeuda`/`payoffActual`/`payoff15`/`payoff15Fecha`/`perDiem`, `transito`/`transitoLejos`/`eta`, `fechaFirma`, `fechaRecogida`, `cliente`, `telefono`, `email`, `vehiculo`, `stock`, `vin`, `portal`, `portalPass`, `dirRegistro`, `status` (activo/archivado/cancelado).

## Reglas del negocio (cómo trabaja Carlos)
- **Inicio de todo trato:** enviar el PDF de Credit Card Authorization (al grupo de Delivrd, a Kirk o al cliente) → recibir el formulario → asegurar/marcar vendido de inmediato, aunque sea su día libre → cobrar el depósito (puede quedar para después).
- **Delivrd:** crea un grupo de texto (coordinador, cliente y Carlos). El primer mensaje trae tipo de trato, cambio y estipulaciones. Los documentos y la dirección de registro vienen en un link al portal, protegido con una contraseña que llega en el mismo mensaje.
- **Estipulaciones:** licencias, seguro full coverage vigente con al menos un comprador, confirmar la dirección exacta de registro (no asumir la de la licencia) y comprobante de domicilio si es distinta.
- **Cash:** el cliente ya conoce el OTD; paga con wire o cashier's check al dealer.
- **Su propio banco:** igual que cash, más enviar el purchase order y los documentos que pida su banco o credit union para que emitan el cheque.
- **Financia con el dealer:** el "dinero" es el enganche. Además, el trato debe estar aprobado/funded antes de liberar. Fuera del estado: contrato por firma electrónica + documentos físicos (sobre todo DMV) por FedEx.
- **Fuera del estado con transporte:** documentos por FedEx overnight con regreso prepagado. Se libera solo con AMBOS: documentos firmados recibidos y pago recibido (llegan en cualquier orden). El transporte lo coordina Delivrd; Carlos avisa en el grupo que está listo.
- **Fuera del estado que viene a recoger:** firma en persona; solo falta el pago.
- **Entrega (siempre):** lavar el carro, manual + 2 llaves, pedir a finanzas activar/desactivar la alarma aftermarket. Local Nevada: placas temporales de 30 días. Fuera de Nevada: "drive permit" pegado en el parabrisas del lado del conductor. Con transporte: mandar fotos de dentro, fuera, condiciones y millas.
- **Cambio:** casi siempre traen oferta de Carvana/CarMax y se hace price match. Con deuda: payoff actual, payoff de 15 días (con fecha) y per diem. Sin deuda: recibir el título. Fuera del estado el cliente paga el transporte del cambio.
- **Después:** local → entregar el EDRS (sale cuando el trato está funded, 1 a 3 semanas, a veces 4). Fuera del estado → preguntar al business office por el paquete de registración (sale ~2 semanas después de la firma). Carlos no tiene acceso al rastreo de FedEx.
- **En tránsito:** si viene lejos, solo se retiene el depósito; cuando está próximo se arrancan pago y papeleo.
- **Cancelación:** reembolsar el depósito y volver a poner el carro a la venta.

## Estilo
- Interfaz en español, pensada para usarse con una mano en el iPhone (botones grandes, nada que dependa de pasar el mouse por encima).
- No uses `alert()`, `confirm()` ni `prompt()`: en la app instalada fallan. Usa confirmación dentro de la página (por ejemplo, tocar dos veces).
- Mantén todo en un solo archivo y sin pasos de compilación.
