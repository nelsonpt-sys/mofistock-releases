# MofiStock

**Sistema de caja e inventario para almacenes y negocios familiares, 100 % local y sin internet.**

MofiStock está pensado para el día a día de un almacén: cobrar rápido en la caja (o desde el celular conectado al computador de la caja), evitar pérdidas por productos que se vencen mediante lotes con fecha y alertas con ofertas sugeridas, llevar el cuaderno de fiados, las cuentas de dinero, el cierre del día, Caja Vecina y los pedidos a proveedores por WhatsApp.

Funciona **sin servidor en la nube, sin cuentas de correo y sin mensualidades ($0)**. Todos los datos viven en tu propio equipo con respaldos automáticos diarios.

---

## ¿Para quién es?

- **Almacenes de barrio, minimarkets, botillerías y negocios familiares** que trabajan con una o varias cajas y celulares dentro de la misma red WiFi local.
- **Personas mayores o con poca costumbre con programas complejos:** textos claros en español de Chile (`$1.200`, coma decimal), botones grandes, una acción principal por pantalla y una sección **Aprender** con tutoriales paso a paso en **Modo práctica** (donde puedes practicar todo sin tocar los datos reales del negocio).
- **Quienes vienen de Eleventa MultiCaja:** incluye importación de productos e historial de ventas desde Eleventa y desde planillas Excel o CSV.

---

## Funciones principales

- **Caja rápida con teclado o lector de códigos:** cobro en efectivo (con redondeo legal a la decena en Chile, Ley 20.956), tarjeta, transferencia, fiado y pagos mixtos; presentaciones (packs), granel, combos, precios por mayor, promociones por cantidad («3 por $1.000»), ofertas por lote próximo a vencer, descuento general, verificador de precio, ventas dejadas pendientes, devoluciones parciales y anulación.
- **Control de vencimientos y lotes (FEFO):** cada ingreso de mercadería registra su fecha de vencimiento (con escaneo continuo por cámara en Android, pitido y vibración sin salir de la cámara); la caja descuenta primero lo que vence antes y la pantalla de **Alertas** (lista y calendario) sugiere poner en oferta suave o fuerte los lotes próximos a vencer antes de que se pierdan.
- **Impresora térmica ESC/POS, cajón de dinero y lector de códigos:** asistente paso a paso para impresoras de 58 mm y 80 mm en Windows y Linux, prueba de tildes y `ñ`, apertura automática del cajón solo cuando hay efectivo y cola de comprobantes pendientes si la impresora se queda sin papel (nunca se pierde ni se traba una venta).
- **Boletas:** botón para copiar el monto al portapapeles y abrir al mismo tiempo la página del SII, otra página web o una aplicación instalada en el celular, y registro del número de boleta emitida.
- **Dinero, fiados, Caja Vecina y pérdidas:** tres cuentas (Caja, Efectivo guardado y Banco), apertura y cierre del día con arqueo de efectivo, cuaderno de clientes con abonos, préstamos al negocio, registro de Caja Vecina y registro de mermas o consumo interno.
- **Proveedores y pedidos:** sugerencia de cantidades según la velocidad de venta, armado del pedido, envío por WhatsApp y recepción de mercadería con pago al contado o a plazo.
- **Trabajo en equipo por WiFi local:** un computador principal y los demás equipos (otras cajas o celulares) se emparejan escaneando un código QR con conexión cifrada, sincronizan cambios aunque se corte la luz o el WiFi, permiten cobrar desde el celular imprimiendo el ticket en la caja elegida y protegen las acciones delicadas con rol de **Administrador**.
- **Tutoriales interactivos («Aprender»):** 14 capítulos integrados dentro de la app con base de datos de práctica aislada.

---

## Requisitos

| Plataforma | Requisitos mínimos |
|---|---|
| **Windows** | Windows 10 o Windows 11 de 64 bits (x64). No requiere instalar librerías adicionales. |
| **Linux** | Ubuntu 22.04+, Debian 12+, Mint o distribución equivalente de 64 bits (`x86_64`). Para usar el archivo `.AppImage` puede requerirse `libfuse2`. |
| **Android** | Android 8.0 (API 26) o superior. Cámara opcional para escanear códigos de barras y códigos QR. |

---

## Descargar e instalar

Ve a la sección **[Releases](../../releases/latest)** de este repositorio y descarga el instalador que corresponda a tu equipo:

### 1. Windows (`MofiStock-X.Y.Z-Windows-Setup.exe`)

1. Descarga `MofiStock-X.Y.Z-Windows-Setup.exe` desde la última versión publicada en **[Releases](../../releases/latest)**.
2. Haz doble clic sobre el archivo descargado.
3. **Aviso «Windows protegió su PC» (SmartScreen):**
   Como MofiStock es un proyecto gratuito e independiente y no paga una suscripción anual a una autoridad comercial de certificados de Microsoft, Windows muestra la primera vez una ventana azul que dice **«Windows protegió su PC»**.
   - Haz clic en el texto subrayado **«Más información»**.
   - Verás que el editor aparece como desconocido; haz clic en el botón **«Ejecutar de todas formas»**.
4. Sigue el asistente en español (no pide contraseña de administrador) y al terminar se abrirá MofiStock y quedará su ícono en el Escritorio y en el menú Inicio.

### 2. Linux (`MofiStock-X.Y.Z-Linux-x86_64.AppImage`)

1. Descarga `MofiStock-X.Y.Z-Linux-x86_64.AppImage` desde **[Releases](../../releases/latest)**.
2. Dale permiso de ejecución (clic derecho → **Propiedades** → **Permisos** → marcar **Permitir ejecutar el archivo como un programa**, o en una terminal):
   ```bash
   chmod +x MofiStock-*-Linux-x86_64.AppImage
   ```
3. Ábrelo con doble clic o ejecutándolo desde la terminal.
4. Si usas una impresora térmica por USB en Linux, agrega tu usuario al grupo `lp` una sola vez (`sudo usermod -aG lp $USER`) y vuelve a iniciar sesión.

### 3. Android (`MofiStock-X.Y.Z-Android.apk`)

1. Descarga `MofiStock-X.Y.Z-Android.apk` en tu celular desde **[Releases](../../releases/latest)**.
2. Al abrir el archivo `.apk`, si Android te avisa que el navegador no tiene permiso para instalar aplicaciones desconocidas, toca **Configuración**, activa **Confiar en esta fuente** y confirma **Instalar**.
3. Si Google Play Protect muestra el aviso de aplicación nueva sin registro en Play Store, toca **Más detalles** → **Instalar de todas formas**.

---

## Cómo actualizar sin perder tus datos

Tus productos, lotes, ventas, clientes, dinero y configuración se guardan en una carpeta privada de datos separada del programa (y además en tu carpeta de **Respaldos** diarios).

- **En Windows:** descarga el nuevo `MofiStock-X.Y.Z-Windows-Setup.exe` y ejecútalo encima del anterior. Reemplazará solo el programa y conservará intactos todos tus datos.
- **En Linux:** descarga el nuevo `.AppImage` y úsalo en lugar del anterior. Tus datos siguen en `~/.local/share/io.github.nelsonpt_sys.mofistock/`.
- **En Android:** descarga el nuevo `.apk` e instálalo encima (sin desinstalar la versión anterior). Como todas las versiones oficiales se firman con la misma clave, Android actualizará la app conservando tus datos.

> **Consejo:** antes de actualizar o cambiar de computador, puedes entrar a **Configuración → Datos y respaldo**, tocar **Hacer respaldo ahora** y guardar una copia adicional en un pendrive o en una carpeta en la nube.

---

## Manual de uso completo

- Consulta el **[Manual de uso completo (MANUAL.md)](MANUAL.md)**, generado directamente desde los 14 capítulos de tutoriales interactivos de la aplicación (incluye la **Sección para administradores** al final).
- En cada versión publicada en **[Releases](../../releases)** encontrarás también el archivo `SHA256SUMS.txt` para verificar la integridad de los instaladores descargados.
