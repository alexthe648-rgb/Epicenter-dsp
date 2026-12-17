# Epicenter DSP 2.6122 — versión Android

Reproductor con el sintetizador de bajos **Epicenter**, ecualizador de 32 bandas, Concert Hall,
Surround, ampliador estéreo, limitador, pantalla digital y exportar (M4A/WAV). Kotlin + Jetpack Compose.

## Sacar el APK desde el celular (sin computadora)

1. Crea una cuenta en github.com (gratis) y un repositorio nuevo, por ejemplo `epicenter-android`.
2. Sube **todo el contenido de esta carpeta** al repositorio (botón *Add file → Upload files*).
   Importante: debe subirse también la carpeta oculta `.github` (ahí está el workflow que compila).
   Si el celular no deja subir carpetas ocultas, crea el archivo a mano: *Add file → Create new file*,
   nombre `.github/workflows/build-apk.yml` y pega el contenido del archivo del mismo nombre.
3. Ve a la pestaña **Actions**. Se ejecuta solo "Build APK" (o dale *Run workflow*). Tarda 5–10 min.
4. Al terminar, entra a esa ejecución y baja el artefacto **Epicenter-APK** (es un .zip con el `.apk`).
5. Descomprime, abre el `.apk` y acepta "instalar apps de orígenes desconocidos".

Si la compilación falla, abre el paso rojo, copia el error y mándaselo a Claude para que lo corrija.

## Notas
- La música se copia dentro de la app (botón + en MÚSICA). Formatos: mp3, m4a, aac, wav, flac, ogg, opus.
- Lo exportado se guarda en Música/Epicenter.
- No hay crossfade, ni velocidad/tono, ni delay (ya no estaban en la pantalla de iOS).
- Salida Bluetooth / cable / bocina: el perfil de sonido cambia solo.
