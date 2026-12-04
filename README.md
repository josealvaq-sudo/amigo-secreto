# 🎁 Amigo Secreto PWA

Aplicación web progresiva (PWA) autocontenida en un único archivo `index.html`, diseñada para teléfonos móviles y tablets. Permite organizar intercambios de **Amigo Secreto** en la nube mediante **Firebase Realtime Database**, asegurando que cada participante vea de inmediato a quién le tocó regalar y su lista de deseos, mientras el administrador no puede ver las parejas de los demás hasta el día del evento.

## ✨ Características Principales

- **Revelación inmediata para jugadores:** Apenas se realiza el sorteo, cada participante toca su tarjeta de regalo en su teléfono para ver a quién le tocó y qué pidió en su lista de deseos.
- **Privacidad del administrador hasta la fecha del evento:** El resumen global de parejas en el Panel del Organizador permanece bloqueado (`🔒`) hasta las `00:00` del día programado para la actividad.
- **Sorteo 100% verificado:** Algoritmo Fisher-Yates + respaldo cíclico de *Sattolo* con verificación de integridad que garantiza que **nadie se saque a sí mismo** y **ningún participante quede sin amigo secreto asignado**.
- **Un solo enlace en tiempo real:** Los participantes se anotan en la sala desde su teléfono y aparecen automáticamente en la lista sin devolver códigos al organizador.
- **Barra de progreso en tiempo real + PIN con Hash:** Cuenta regresiva visual hacia la fecha de la actividad, PIN personal de 4 dígitos protegido con *hash* (`pinHash`), ícono PWA dinámico y respaldo JSON.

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

1. **Crear Sala:** El organizador define nombre, reglas, valor del regalo (`₡`, `$`, `€`, `MX$`) y fecha, y comparte el enlace único de la sala por WhatsApp.
2. **Unirse:** Cada amigo abre el enlace, escribe su **Nombre**, **qué quiere de regalo** y su **PIN secreto de 4 números**.
3. **Sortear:** Cuando todos están en la lista, el organizador toca **🎲 Realizar Sorteo**.
4. **Descubrir:** Cada participante abre el mismo enlace (o la app instalada) y toca la caja de regalo para saber a quién le tocó y su lista de deseos. El organizador solo podrá consultar el resumen completo el día del evento.

## 📲 Cómo Instalar en tu Teléfono

### Android (Google Chrome)
1. Abre la aplicación alojada en GitHub Pages desde **Chrome**.
2. Toca el menú (**⋮**) arriba a la derecha → **"Instalar aplicación"** o **"Agregar a pantalla de inicio"**.

### iPhone / iPad (Safari)
1. Abre la aplicación en **Safari** (no desde el navegador interno de WhatsApp).
2. Toca el botón **Compartir** abajo → **"Agregar a inicio"** → **"Agregar"**.

## 📋 Historial de Versiones (Changelog)

- **v2.2**: Los participantes ven de inmediato a su Amigo Secreto y lista de deseos al realizarse el sorteo; el resumen global de parejas para el administrador queda bloqueado hasta las `00:00` del día del evento. Algoritmo de sorteo reforzado con respaldo cíclico de *Sattolo* y verificación estricta (`verifyDrawIntegrity`) para garantizar que nadie se saque a sí mismo ni quede sin asignación.
- **v2.1**: Bloqueo estricto y almacenamiento de PIN mediante *hash* irreversible (`pinHash`).
- **v2.0**: Conexión directa a Firebase Realtime Database (vía REST API), enlace único por sala, sincronización automática cada 6 segundos, PIN personal y edición de deseos.
- **v1.0**: Versión inicial offline mediante códigos `INV:`, `REG:` y `SEC:`, barra de progreso en tiempo real, ícono PWA dinámico y respaldo JSON.
