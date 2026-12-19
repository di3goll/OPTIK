<div align="center">

<img src="assets/icon.png" width="76" height="76" alt="OPTIK" style="border-radius: 18px;" />

# OPTIK

**Fotografía pura en Android.**  
Sin HDR agresivo, sin IA y sin posprocesamiento.

<br />

<a href="https://github.com/di3goll/OPTIK/releases/latest">
  <img src="assets/btn-download-android.svg" height="46" alt="Descargar APK para Android" />
</a>
&nbsp;
<a href="https://github.com/di3goll/OPTIK/issues/new/choose">
  <img src="assets/btn-report-bug.svg" height="46" alt="Reportar error" />
</a>

<br />
<br />

<sub><b>Android 9+</b> &nbsp;·&nbsp; <b>16-bit RAW (.DNG)</b> &nbsp;·&nbsp; <b>Gratis</b> &nbsp;·&nbsp; <b>Sin anuncios</b> &nbsp;·&nbsp; <b>Sin telemetría</b></sub>

<br />
<br />

<img src="assets/mockup.png" width="680" alt="OPTIK interfaz en Android" />

</div>

---

### Cómo se usa

- **Enfoque y filtros:** toca el visor para enfocar; desliza horizontalmente sobre el visor para cambiar de perfil (`NORMAL`, `NIHON`, `KYOTO`, `SHIBUYA`, `B&N` estilo Hasselblad, `OFF`).
- **Formatos y Galería:** arrastra la barra blanca del visor para elegir entre `1:1`, `6:7`, `3:4`, `2:3`, `9:16` y `1:2`. Arrástrala hasta arriba (o toca la miniatura B&N) para abrir la **Galería**.
- **Configuración:** mantén presionado el visor **3 segundos** para elegir formato (`RAW + PNG`, `RAW`, `JPG`), copyright, cuadrícula y color de interfaz.
- **Controles manuales:** toca `Lentes`, `Modo`, `Enfoque` o `Preset` en 1 toque; desliza `ISO`, `Vel` o `EV` (doble toque vuelve a `Auto`).
- **Diseño modular:** mantén presionado cualquier bloque —incluidos los deslizadores y el obturador— y arrástralo para reordenar tu cámara. Funciona en **360°** (vertical y horizontal).

---

### Instalación rápida

1. Entra a **[Descargar V1.0](https://github.com/di3goll/OPTIK/releases/latest)** y descarga `OPTIK-v1.0.apk`.
2. Abre el archivo en tu Android *(si es tu primera vez instalando un APK, permite "Instalar apps desconocidas")*.
3. Listo. La primera vez verás un tutorial interactivo breve que puedes saltar en cualquier momento.

---

<details>
<summary><b>Especificaciones técnicas y compatibilidad</b></summary>

<br />

- **Motor:** Android Camera2 nativo + OpenGL ES en tiempo real (100% WYSIWYG entre visor y exportación).
- **Captura:** 16-bit Bayer RAW (`.DNG` con `GainMap` óptico) y `PNG` / `JPG` con metadatos completos de cámara y lente (`Make`, `Model`, `LensMake`, `LensModel`, `LensSpecification`, `ApertureValue`, `ExposureBiasValue`) listos para **Adobe Lightroom**.
- **Requisitos:** Android 9.0 (API 28) o superior.

| Dispositivo | Soporte |
|---|---|
| **Android 9+ con Camera2 `FULL` / `LEVEL_3`** | Completo (RAW 16-bit `.DNG`, ISO/Vel/Enfoque manual, filtros OpenGL). |
| **Android 9+ con Camera2 `LIMITED`** | Compatible con fallback automático a JPG/Auto si el sensor no expone RAW o manual. |
| **Android 8.1 o inferior / Camera2 `LEGACY`** | No compatible. |

*Nota:* Algunos fabricantes restringen lentes secundarios (gran angular/macro/tele) a apps de terceros; en esos equipos OPTIK mostrará el lente principal y el frontal.

</details>

<details>
<summary><b>Privacidad, permisos y verificación de seguridad (SHA-256)</b></summary>

<br />

- **Privacidad total:** cero anuncios y cero rastreadores. El permiso `INTERNET` se usa **únicamente** para consultar y descargar actualizaciones oficiales desde **GitHub Releases** — ninguna foto, ubicación ni dato personal sale de tu teléfono.
- **Permisos:** `CAMERA` (sensores), `READ_MEDIA_IMAGES` (leer tu carpeta `DCIM/OPTIK`), `ACCESS_COARSE_LOCATION` *(opcional, ciudad/estado en galería)*, `POST_NOTIFICATIONS` *(opcional, aviso cuando sale una nueva versión)*, `INTERNET` y `REQUEST_INSTALL_PACKAGES` *(actualizador integrado desde GitHub Releases)*, y `VIBRATE` (háptica).
- **Huella oficial del certificado de firma (SHA-256):**
  ```text
  88976828c2ca3e599824add7147bf26f477b5e84af4af479472225967ba56647
  ```
- Cada release incluye su archivo `.sha256` para verificar la integridad del APK antes de instalar.

</details>

<details>
<summary><b>¿Encontraste un error en tu teléfono? (Diagnóstico en 1 toque)</b></summary>

<br />

1. En OPTIK mantén presionado el visor **3 segundos** para abrir **Configuración**.
2. Baja a **VERSIÓN** y toca **`DIAGNÓSTICO`** (copia un reporte técnico 100% anónimo, sin fotos ni GPS).
3. Abre un **[Nuevo Issue](https://github.com/di3goll/OPTIK/issues/new/choose)** y pégalo ahí.

</details>

---

<div align="center">
<sub>OPTIK v1.0 &nbsp;·&nbsp; <a href="CHANGELOG.md">Changelog</a> &nbsp;·&nbsp; <a href="LICENSE">Licencia Freeware (Código cerrado)</a></sub>
</div>
