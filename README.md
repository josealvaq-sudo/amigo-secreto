# 🎁 Amigo Secreto PWA

Aplicación web progresiva (PWA) autocontenida en un único archivo `index.html`, diseñada especialmente para teléfonos móviles y tablets. Permite organizar intercambios de **Amigo Secreto** entre varios dispositivos mediante enlaces compartibles y códigos seguros, sin necesidad de servidores ni cuentas.

## ✨ Características Principales

- **Definición completa de la actividad:** Configura una sola vez el nombre del evento, valor del regalo (en `₡`, `$`, `€` o `MX$`), reglas y fecha/hora de entrega.
- **Registro multi-teléfono mediante enlaces:** Genera un enlace/código de invitación (`INV:`) para que cada participante anote su **nombre** y su **lista de deseos** desde su propio teléfono y envíe su respuesta (`REG:`) al organizador por WhatsApp.
- **Sorteo inteligente y privado:** Algoritmo que garantiza que nadie se saque a sí mismo y genera enlaces individuales (`SEC:`) para cada persona con el nombre y la lista de deseos de su Amigo Secreto ocultos tras una tarjeta interactiva.
- **Barra de progreso en tiempo real:** Muestra el porcentaje de tiempo transcurrido y cuánto falta exactamente (días, horas y minutos) para la fecha de la actividad tanto en la invitación como en la tarjeta del participante.
- **100% Instalable (PWA) y Respaldo JSON:** Funciona sin conexión tras instalarse e incluye exportación/importación de respaldo en JSON.

## 🚀 Guía Rápida de Uso

1. **Crear actividad:** El organizador abre la pestaña **Crear**, define nombre, valor del regalo, fecha/hora y reglas, y presiona **Crear Actividad**.
2. **Invitar participantes:** En el panel de la actividad, comparte el enlace por **WhatsApp** o copia el código `INV:...`.
3. **Anotar deseos:** Cada participante abre el enlace en su teléfono, escribe su nombre y qué quiere recibir, y toca **Enviar WhatsApp** para devolver su enlace/código `REG:...` al organizador.
4. **Sortear y repartir:** Al tocar los enlaces `REG:...` recibidos, el organizador suma automáticamente a cada persona. Cuando estén todos listos, presiona **Realizar Sorteo** y envía a cada participante su enlace privado (`SEC:...`).
5. **Descubrir:** Cada persona abre su enlace y toca el regalo para revelar a su Amigo Secreto y su lista de deseos junto con la barra de cuenta regresiva.

## 📲 Cómo Instalar en tu Teléfono

### Android (Google Chrome)
1. Abre la aplicación alojada en GitHub Pages desde **Chrome**.
2. Toca el menú de los tres puntos (**⋮**) en la esquina superior derecha.
3. Selecciona **"Instalar aplicación"** o **"Agregar a pantalla de inicio"**.
4. Confirma tocando **Instalar**.

### iPhone / iPad (Safari)
1. Abre la aplicación en **Safari** (importante: usar Safari, no el navegador interno de WhatsApp).
2. Toca el botón **Compartir** (el cuadrado con la flecha hacia arriba en la barra inferior).
3. Desliza hacia abajo y selecciona **"Agregar a inicio"**.
4. Toca **"Agregar"** en la esquina superior derecha.

## 📋 Historial de Versiones (Changelog)

- **v1.0**: Versión inicial completa. Creación única de actividad (reglas, presupuesto, fecha), enlaces de invitación y registro multi-teléfono, sorteo automático con tarjetas revelables, barra de progreso con cuenta regresiva en tiempo real, ícono PWA dinámico y respaldo JSON.
