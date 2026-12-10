# Trivia Coquimbo — paquete para Android

Este paquete contiene el proyecto completo de la app para Android, listo para compilarse.
No necesitas instalar programas: GitHub compila la app gratis en sus servidores.

## Qué hay en cada carpeta

| Carpeta o archivo | Para qué sirve |
|---|---|
| `www/` | La trivia (preguntas, sonidos, diseño). Funciona sin internet. |
| `android/` | El proyecto Android que envuelve la trivia. |
| `.github/workflows/android.yml` | Las instrucciones para que GitHub compile la app. |
| `COPIAR-workflow-android.yml` | Copia visible del archivo anterior (las carpetas que empiezan con punto quedan ocultas en Mac y Windows). |
| `docs/` | Versión web pública del juego y la página de política de privacidad que exige Google Play. |
| `tienda/` | Ícono de 512 px, gráfico destacado de 1024 × 500 y capturas para la ficha de Google Play. |
| `assets/` | Imágenes originales del ícono y de la pantalla de inicio. |

Datos de la app: nombre **Trivia Coquimbo**, identificador `cl.fab.triviacoquimbo`.
El identificador no se puede cambiar después de publicar.

---

## Paso 1. Crear una cuenta en GitHub y un repositorio

1. Entra a github.com y crea una cuenta gratuita.
2. Arriba a la derecha toca **+** y luego **New repository**.
3. Nombre: `trivia-coquimbo`. Déjalo como **Public** (así la versión web y la política de privacidad quedan gratis en internet).
4. Toca **Create repository**.

## Paso 2. Subir los archivos

1. En el repositorio nuevo, toca **uploading an existing file**.
2. Descomprime este paquete en tu computador y arrastra **todo su contenido** (no la carpeta exterior) a la página.
3. Abajo, toca **Commit changes**.

## Paso 3. Crear el archivo de compilación

Como la carpeta `.github` suele quedar oculta, créala a mano:

1. En el repositorio toca **Add file** → **Create new file**.
2. En el nombre escribe exactamente: `.github/workflows/android.yml`
3. Abre `COPIAR-workflow-android.yml`, copia todo su texto y pégalo.
4. Toca **Commit changes**.

## Paso 4. Descargar la app de prueba e instalarla en tu celular

1. Ve a la pestaña **Actions**. Verás «Compilar app Android» en marcha (tarda unos 5 a 10 minutos).
2. Cuando aparezca el visto verde, entra y baja hasta **Artifacts**.
3. Descarga **trivia-coquimbo-prueba-apk** (viene en un .zip con el archivo `app-debug.apk`).
4. Pasa el `.apk` a tu celular Android (por correo, WhatsApp o Drive) y ábrelo.
   El teléfono pedirá permitir «instalar apps de origen desconocido»: acéptalo solo para esta instalación.

Cada vez que cambies algo en el repositorio, GitHub vuelve a compilar la app automáticamente.

## Paso 5. Preparar la versión firmada para Google Play

La llave de firma viene **aparte** de este paquete (archivos `trivia-coquimbo-llave.jks` y `llave-datos-PRIVADO.txt`).
Nunca la subas al repositorio.

1. En el repositorio, ve a **Settings** → **Secrets and variables** → **Actions** → **New repository secret**.
2. Crea estos cuatro secrets, copiando los valores desde `llave-datos-PRIVADO.txt`:

| Nombre del secret | Valor |
|---|---|
| `ANDROID_KEYSTORE_BASE64` | La línea larga del final del archivo |
| `ANDROID_KEYSTORE_PASSWORD` | La contraseña |
| `ANDROID_KEY_PASSWORD` | La misma contraseña |
| `ANDROID_KEY_ALIAS` | `trivia` |

3. Ve a **Actions** → **Compilar app Android** → **Run workflow**.
4. Al terminar aparecerá un segundo archivo: **trivia-coquimbo-google-play-aab**. Ese `.aab` es el que se sube a Google Play.

## Paso 6. Activar la versión web y la política de privacidad

1. En **Settings** → **Pages**, en «Branch» elige `main` y la carpeta `/docs`, y toca **Save**.
2. En unos minutos quedarán publicadas:
   - El juego: `https://TU-USUARIO.github.io/trivia-coquimbo/`
   - La política de privacidad: `https://TU-USUARIO.github.io/trivia-coquimbo/privacidad.html`
3. Antes de publicar, edita `docs/privacidad.html` y escribe tu correo de contacto donde dice «correo de contacto por completar».

## Paso 7. Publicar en Google Play

1. Crea tu cuenta en play.google.com/console (pago único de 25 USD y verificación de identidad).
2. **Crear app** → nombre «Trivia Coquimbo», idioma español (Latinoamérica), tipo «Juego», gratis.
3. Completa la ficha con los archivos de la carpeta `tienda/`:
   - Ícono: `icono-512.png`
   - Gráfico destacado: `grafico-destacado-1024x500.png`
   - Capturas de teléfono: `captura-1` a `captura-4`
   - Categoría sugerida: Juegos → Preguntas y respuestas (Trivia).
4. En «Contenido de la app» declara: sin anuncios, sin recolección de datos, y pega la URL de la política de privacidad.
5. Las cuentas personales nuevas deben hacer primero una **prueba cerrada** con un grupo de testers durante unos 14 días.
   Invita a estudiantes o colegas con sus correos de Gmail.
6. Sube el `.aab` en la prueba cerrada y, al terminar el período, solicita el acceso a **Producción**.

## Cómo actualizar la app

- Para agregar o corregir preguntas, edita el arreglo `Q` dentro de `www/index.html` (y la copia en `docs/index.html` si quieres actualizar la versión web).
- Cada formato de pregunta es: `[número de tema, "pregunta", "respuesta correcta", ["distractor 1","distractor 2","distractor 3"], "explicación"]`.
- Al guardar el cambio en GitHub, se compila sola una nueva versión con número de versión mayor, lista para subir a Google Play.

## Alternativa: compilar en tu computador

Si prefieres Android Studio: instala Node.js 24 y Android Studio, abre una terminal en esta carpeta y ejecuta
`npm install` y luego `npx cap sync android`. Después abre la carpeta `android/` en Android Studio y usa
**Build → Generate Signed App Bundle** con la llave de firma.
