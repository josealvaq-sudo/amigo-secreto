# 🎁 Amigo Secreto PWA (Con Base de Datos en la Nube)

Aplicación web progresiva (PWA) autocontenida en un único archivo `index.html`, diseñada para teléfonos móviles y tablets. Permite organizar intercambios de **Amigo Secreto** conectada a una base de datos gratuita de **Firebase Realtime Database**, logrando un flujo súper sencillo en el que nadie tiene que enviar códigos de respuesta de vuelta.

## ✨ Características Principales

- **Base de datos en tiempo real (sin servidor propio):** Los participantes se anotan en su teléfono y aparecen automáticamente en la lista del organizador.
- **Un solo enlace para todo el evento:** Define una sola vez el nombre, reglas, valor del regalo (`₡`, `$`, `€`, `MX$`) y fecha. El mismo enlace sirve para unirse y luego para descubrir al Amigo Secreto.
- **Privacidad con PIN de 4 dígitos:** Cada persona protege su resultado con un PIN secreto (su teléfono lo recuerda automáticamente, y protege su tarjeta frente a otros usuarios).
- **Barra de progreso en tiempo real:** Cuenta regresiva visual con porcentaje y tiempo exacto restante hasta el día del intercambio.
- **Instalable como App (PWA) + Respaldo JSON:** Ícono personalizado dinámico, áreas seguras para iPhone/Android y exportación/importación en JSON.

## ☁️ Cómo Conectar la Base de Datos Gratuita (2 minutos, una sola vez)

1. Entra a [Firebase Console](https://console.firebase.google.com) con tu cuenta de Google y crea un proyecto nuevo.
2. En el menú izquierdo abre **Compilación (Build) → Realtime Database** y toca **Crear base de datos**.
3. Selecciona **"Comenzar en modo de prueba"** (*Test mode*) y habilítala.
   > *Nota:* Si tu actividad dura más de 30 días, en la pestaña **Reglas** de Firebase cambia las reglas a:
   > ```json
   > { "rules": { ".read": true, ".write": true } }
   > ```
4. Copia la URL que aparece arriba (ej. `https://tu-proyecto-default-rtdb.firebaseio.com`).
5. **Opción A (Directo en GitHub):** Pega esa URL dentro de `index.html` en la línea `const DEFAULT_DB_URL = 'TU_URL_AQUI';`.
   **Opción B (Desde el teléfono):** Abre la app, toca **☁️ Base de Datos** arriba a la derecha, pega la URL y guárdala. Al compartir el enlace de tu sala, tus amigos recibirán la conexión automáticamente sin configurar nada.

## 🚀 Guía Rápida de Uso

1. **Crear Sala:** El organizador crea la actividad (reglas, valor del regalo, fecha) y envía el enlace de la sala por WhatsApp.
2. **Unirse:** Cada amigo abre el enlace, escribe su **Nombre**, **qué quiere de regalo** y un **PIN de 4 números**, y toca **Unirme**. ¡No debe devolver nada!
3. **Sortear:** Cuando todos aparecen en la lista del organizador, este toca **🎲 Realizar Sorteo** y avisa al grupo.
4. **Descubrir:** Cada participante abre el mismo enlace (o la app instalada) y toca la caja de regalo para ver su Amigo Secreto y su lista de deseos.

## 📲 Cómo Instalar en tu Teléfono

### Android (Google Chrome)
1. Abre la aplicación alojada en GitHub Pages desde **Chrome**.
2. Toca el menú (**⋮**) arriba a la derecha → **"Instalar aplicación"** o **"Agregar a pantalla de inicio"**.

### iPhone / iPad (Safari)
1. Abre la aplicación en **Safari** (no desde el navegador interno de WhatsApp).
2. Toca el botón **Compartir** abajo → **"Agregar a inicio"** → **"Agregar"**.

## 📋 Historial de Versiones (Changelog)

- **v2.0**: Simplificación total del flujo mediante conexión directa a Firebase Realtime Database (vía REST API sin SDK externo). Un único enlace/código de sala de 6 caracteres, sincronización automática cada 6 segundos, PIN personal de 4 dígitos, edición de deseos y panel unificado de sala.
- **v1.0**: Versión inicial offline mediante códigos `INV:`, `REG:` y `SEC:`, barra de progreso en tiempo real, ícono PWA dinámico y respaldo JSON.
