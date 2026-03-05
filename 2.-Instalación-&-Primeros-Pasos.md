# ⚙️ Configuración y Preferencias

Para que **YourDownload** pueda hacer su magia y descargar los vídeos correctamente, necesitamos configurarla la primera vez. ¡Tranquilo, solo te llevará un minuto!

En esta sección aprenderás a decirle a la aplicación dónde quieres que guarde los archivos temporales y cómo conectar el "motor" interno de descargas.

---

## 🛠️ Pasos para configurar la aplicación

Dirígete al menú superior y selecciona la opción de configuración (suele estar en `Edit > Preferences`). Verás una pantalla con varias opciones. Sigue estos tres sencillos pasos marcados en la imagen:

<img width="1003" height="321" alt="Image" src="https://github.com/user-attachments/assets/d67fa3bc-0df9-4522-b8e2-7525555c5e04" />


### 1️⃣ Elegir la carpeta de archivos temporales (Temporary files path)
La aplicación necesita un lugar donde procesar los vídeos antes de guardarlos en tu biblioteca.
* Haz clic en el botón azul **Choose**.
* Se abrirá el explorador de archivos. Selecciona una carpeta en tu disco duro (por ejemplo, una carpeta llamada "Descargas_YourDownload" en tu escritorio).

### 2️⃣ Configurar el motor de descarga (Binaries path)
*Nota: YourDownload utiliza una herramienta interna muy potente llamada `yt-dlp` para procesar los vídeos. Necesitamos indicarle dónde está ese archivo.*

* 📥 **¿No lo tienes?** Descarga el ejecutable de forma gratuita y segura desde su [página oficial de GitHub (yt-dlp.exe)](https://github.com/yt-dlp/yt-dlp/releases/latest/download/yt-dlp.exe).
Solo tienes que guardarlo en una carpeta de tu ordenador (no requiere instalación).
* Haz clic en el botón **Change Binaries Path** en la aplicación.
* Busca en tu ordenador el archivo `yt-dlp.exe` que acabas de descargar y selecciónalo.

### 3️⃣ Guardar y volver
* Una vez configuradas ambas rutas, simplemente haz clic en la **flecha hacia la izquierda** (botón de retroceso) en la esquina inferior izquierda para guardar los cambios y volver a la pantalla principal.

---

## 🚀 Próximamente (Funciones en desarrollo)

Si te fijas en la pantalla de Preferencias, verás un par de ajustes adicionales. Estas opciones están actualmente en fase de desarrollo y se activarán en las próximas actualizaciones de la aplicación para darte aún más control:

* **Create m3u file for Playlists (Descarga por lotes):** En el futuro, esta opción te permitirá descargar listas de reproducción enteras de forma automática. Te ahorrará la molestia de pegar enlaces uno por uno, generando un archivo `.m3u` para reproducir todo del tirón.

* **Limit download speed (Limitar velocidad):** Muy pronto podrás controlar cuánto "internet" consume la aplicación. Así podrás limitar el ancho de banda para seguir viendo Netflix o jugando online sin interrupciones mientras tus vídeos se descargan en segundo plano.
