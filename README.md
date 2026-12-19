# OPTIK

**Cámara manual para Android enfocada en fotografía sin posprocesamiento algorítmico.**  
Interfaz industrial minimalista, captura 16-bit Bayer RAW (`.DNG`), perfiles fílmicos OpenGL ES en tiempo real y diseño modular adaptable 360°.

> **Gratuita · Sin anuncios · Sin rastreadores · Sin permiso de Internet.**

---

## Descarga Oficial

Descarga siempre la versión más reciente desde la pestaña **[Releases](https://github.com/di3goll/OPTIK/releases/latest)**:

1. Descarga `OPTIK-v1.0.0.apk` desde **Releases**.
2. *(Opcional recomendado)* Verifica su integridad comparando el hash **SHA-256** publicado en el archivo `.sha256` del mismo release.
3. Abre el APK en tu teléfono Android (si es la primera vez, permite *"Instalar apps desconocidas"* para tu navegador o gestor de archivos).

---

## Características Principales

- **Sin HDR agresivo ni sobreprocesamiento IA:** flujo Camera2 con reducción de ruido, nitidez artificial y curvas de tono reducidas al mínimo.
- **Captura 16-bit Bayer RAW (`.DNG`) + `PNG` / `JPG`:** incrusta metadatos completos de cámara, lente (`LensMake`, `LensModel`, `LensSpecification`), Copyright y mapa óptico `GainMap` para edición en **Adobe Lightroom** / Camera Raw.
- **Perfiles de color OpenGL ES 100% WYSIWYG** (desliza izquierda/derecha sobre el visor):
  - `NORMAL` · Óptica neutra natural
  - `NIHON` · Editorial japonés de día
  - `KYOTO` · Inspirado en película japonesa (*Classic Neg*)
  - `SHIBUYA` · Nocturno Tokio (cobalto y tungsteno)
  - `B&N` · Monocromo de alto contraste estilo Hasselblad con grano fino
  - `OFF` · Sensor puro sin procesado
- **6 relaciones de aspecto arrastrables:** `1:1`, `6:7`, `3:4`, `2:3`, `9:16` y `1:2` en vertical y horizontal.
- **Control manual completo:** `ISO`, `Velocidad`, `EV`, `Enfoque manual` por dioptrías, `Presets` (`OFF`, `FLASH`, `SLOW`, `FAST`) y selección directa de lentes físicos.
- **Interfaz modular 360°:** mantén presionado cualquier módulo (barra de sliders, herramientas `2×2`, foto, `EV` u obturador) para reorganizar la cámara a tu gusto.
- **Galería editorial integrada** con metadatos técnicos y ubicación opcional (`CIUDAD → ESTADO`).

---

## Privacidad y Seguridad

- OPTIK **NO solicita el permiso `android.permission.INTERNET`**. Es técnicamente imposible que envíe tus fotos, tu ubicación o cualquier dato a servidores externos.
- **Huella oficial del certificado de firma (SHA-256):**
  ```text
  88976828c2ca3e599824add7147bf26f477b5e84af4af479472225967ba56647
  ```
- **Permisos usados:**
  - `CAMERA` — control directo de sensores Camera2.
  - `READ_MEDIA_IMAGES` — leer tus capturas dentro de `DCIM/OPTIK`.
  - `ACCESS_COARSE_LOCATION` *(opcional)* — etiquetar ciudad/estado en tu galería.
  - `VIBRATE` — respuesta háptica táctil.

---

## Compatibilidad

| Nivel | Comportamiento |
|---|---|
| **Android 9+ con Camera2 `FULL` / `LEVEL_3`** | **Soporte completo** (RAW 16-bit DNG, manual ISO/SS/MF, filtros OpenGL). |
| **Android 9+ con Camera2 `LIMITED`** | Funciona con fallback automático a JPG/Auto si el fabricante no expone RAW o sensor manual. |
| **Android 8.1 o inferior / Camera2 `LEGACY`** | No compatible (`minSdk 28`). |

*Nota:* Algunos fabricantes (ciertos modelos de Samsung, Huawei, Oppo o Vivo) ocultan lentes secundarios a apps de terceros; en esos equipos OPTIK mostrará el lente principal y el frontal.

---

## ¿Encontraste un error en tu teléfono?

OPTIK incluye un diagnóstico local 100% anónimo (sin fotos ni GPS):

1. Mantén presionado el visor **3 segundos** para abrir **Configuración**.
2. Baja hasta **VERSIÓN** y toca **`DIAGNÓSTICO`**.
3. El reporte técnico se copia automáticamente al portapapeles.
4. Abre un **[Nuevo Issue](https://github.com/di3goll/OPTIK/issues/new/choose)** y pégalo ahí.

---

## Licencia

OPTIK se distribuye de forma **gratuita** bajo licencia **Freeware — Todos los derechos reservados** (ver [LICENSE](LICENSE)). El código fuente es propietario; se prohíbe la ingeniería inversa, redistribución modificada o venta.
