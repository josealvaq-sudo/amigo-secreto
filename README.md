# 🎁 Amigo Secreto PWA (Secreto Total en la Nube)

Aplicación web progresiva (PWA) autocontenida en un único archivo `index.html`, diseñada para teléfonos móviles y tablets. Permite organizar intercambios de **Amigo Secreto** conectada a una base de datos gratuita de **Firebase Realtime Database**, garantizando que **nadie —ni siquiera el organizador— pueda ver quién es el Amigo Secreto hasta el día de la actividad**.

## ✨ Características Principales

- **Secreto absoluto hasta el día del evento:** Aunque el sorteo ya se haya realizado, la tarjeta de revelación permanece bloqueada con candado (`🔒`) hasta las `00:00` del día de la actividad. El organizador tampoco tiene acceso a ver las parejas ni los PINs de los participantes.
- **Base de datos en tiempo real:** Los participantes se anotan desde su teléfono y aparecen en la sala automáticamente sin necesidad de devolver códigos al organizador.
- **Un solo enlace para todo:** Define una sola vez el nombre, reglas, valor del regalo (`₡`, `$`, `€`, `MX$`) y fecha. El mismo enlace sirve para unirse y para descubrir al Amigo Secreto el día del intercambio.
- **Privacidad con PIN con Hash:** Cada participante protege su perfil con un PIN secreto de 4 dígitos almacenado mediante *hash* irreversible.
- **Barra de progreso en tiempo real:** Cuenta regresiva visual con porcentaje y tiempo exacto restante hasta el día de la actividad.
- **Instalable como App (PWA) + Respaldo JSON:** Ícono personalizado dinámico, soporte para áreas seguras de iPhone/Android y exportación/importación en JSON.

## ☁️ Cómo Conectar la Base de Datos Gratuita (2 minutos, una sola vez)

1. Entra a [Firebase Console](https://console.firebase.google.com) con tu cuenta de Google y crea un proyecto nuevo.
2. En el menú izquierdo abre **Compilación (Build) → Realtime Database** y toca **Crear base de datos**.
3. Selecciona **"Comenzar en modo de prueba"** (*Test mode*) y habilítala.
   > *Nota:* Si tu actividad dura más de 30 días, en la pestaña **Reglas** de Firebase configura:
   > ```json
   > { "rules": { ".read": true, ".write": true } }
   > ```
4. Copia la URL que aparece arriba (ej. `https://tu-proyecto-default-rtdb.firebaseio.com`).
5. **Opción A (Directo en GitHub):** Pega esa URL dentro de `index.html` en la línea `const DEFAULT_DB_URL = 'TU_URL_AQUI';`.
   **Opción B (Desde el teléfono):** Abre la app, toca **☁️ Base de Datos** arriba a la derecha, pega la URL y guárdala. Al compartir el enlace de tu sala, tus amigos recibirán la conexión automáticamente.

## 🚀 Guía Rápida de Uso

1. **Crear Sala:** El organizador define las reglas, el valor del regalo y la fecha, y comparte el enlace único de la sala por WhatsApp.
2. **Unirse:** Cada amigo abre el enlace, escribe su **Nombre**, **qué quiere de regalo** y su **PIN secreto de 4 números**.
3. **Sortear:** Cuando todos están en la lista, el organizador toca **🎲 Realizar Sorteo**. El resultado queda cifrado y bloqueado para todos.
4. **Descubrir el día del evento:** A partir de las `00:00` del día programado, cada participante abre el mismo enlace (o la app instalada) y toca el regalo para revelar a su Amigo Secreto y su lista de deseos.

## 📲 Cómo Instalar en tu Teléfono

### Android (Google Chrome)
1. Abre la aplicación alojada en GitHub Pages desde **Chrome**.
2. Toca el menú (**⋮**) arriba a la derecha → **"Instalar aplicación"** o **"Agregar a pantalla de inicio"**.

### iPhone / iPad (Safari)
1. Abre la aplicación en **Safari** (no desde el navegador interno de WhatsApp).
2. Toca el botón **Compartir** abajo → **"Agregar a inicio"** → **"Agregar"**.

## 📋 Historial de Versiones (Changelog)

- **v2.1**: Bloqueo estricto de resultados hasta las `00:00` del día de la actividad, eliminación completa de la vista de parejas para el administrador y almacenamiento de PIN mediante *hash* irreversible (`pinHash`).
- **v2.0**: Conexión directa a Firebase Realtime Database (vía REST API), enlace único por sala, sincronización automática cada 6 segundos, PIN personal y edición de deseos.
- **v1.0**: Versión inicial offline mediante códigos `INV:`, `REG:` y `SEC:`, barra de progreso en tiempo real, ícono PWA dinámico y respaldo JSON.
