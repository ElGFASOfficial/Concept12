<img width="376" height="190" alt="Concept12" src="https://github.com/user-attachments/assets/d7cbd024-814b-481b-bb42-e87e102f9e8d" />

# Concept12  — Prototipo Web Interactivo

Prototipo web interactivo de **Windows 12 Concept (`v1.0-2027` / Build `28000.1000`)** desarrollado con asistencia de IA en un único archivo HTML (`Concept12.html`). Simula la experiencia completa de un sistema operativo moderno con estética **Fluent Design / Glassmorphism** y **soporte Multi-Idioma en tiempo real** directamente en el navegador.

---

## ✨ Descripción General

Este concepto recrea el flujo real de encendido, configuración y uso de un sistema operativo, integrando **UEFI/BIOS interactiva**, asistente de configuración inicial (**OOBE**), pantalla de bloqueo, **Modo Escritorio** con ventanas flotantes, **Modo Gamer (Consola TV)** navegable por teclado y traducción dinámica de toda la interfaz en **4 idiomas**.

---

## 🚀 Qué se construyó y agregó

### 1. Secuencia de arranque y Firmware UEFI/BIOS
* **Pantalla POST simulada** con detección de hardware (`ConceptCore Quantum X9`, test de RAM de `32768 MB`, `NVMe M.2`, GPU y estado de TPM 2.0 / Secure Boot) y *beep* de encendido.
* **Menú UEFI BIOS Setup interactivo** (accesible con `DEL` / `F2` o haciendo clic durante el POST) con pestañas **Main, Boot, Security y Exit**.
* Opciones persistentes en `localStorage` para **Fast Boot**, **POST Audio Beep**, **Secure Boot** y **TPM 2.0** (`F10` guarda y reinicia, `ESC` descarta y arranca).
* **Boot Splash** animado de Windows 12 con transición hacia el OOBE o la pantalla de bloqueo.

### 2. Asistente de configuración inicial (OOBE) y `datos.txt`
* Flujo guiado de **8 pasos**: país/región, idioma, distribución de teclado, red Wi-Fi (opcional/omitible), tema (oscuro/claro), fondo de pantalla, creación de cuenta local (usuario obligatorio, contraseña opcional) y formato de escritorio (Escritorio o Gamer).
* **Exportación e importación de `datos.txt`**: al finalizar se descarga automáticamente la configuración y permite reimportarla después o restaurarla desde `localStorage`.
* Pantalla de animación **"Hola / Preparando tu escritorio"** antes de entrar al sistema.

### 3. Sistema operativo y dos modos de uso
* **Modo Escritorio**:
  * Iconos interactivos, menú contextual personalizado (clic derecho) y barra de tareas flotante tipo *dock* acrílico.
  * **Menú de Inicio** centrado con buscador en tiempo real, aplicaciones ancladas, lista alfabética **"Todas las aplicaciones (A–Z)"**, accesos recomendados y botones de **Bloquear, Reiniciar y Apagar**.
  * **Panel de Ajustes Rápidos** con toggles de Wi-Fi/Bluetooth/Tema, controles de brillo y volumen, e indicador de batería.
  * **Gestor de ventanas** con animaciones suaves de apertura, cierre, minimización, restauración, maximización y arrastre (soporte para mouse y pantalla táctil).
* **Modo Gamer (Consola TV)**:
  * Interfaz estilo consola sin barra de tareas, con tarjetas grandes navegables por teclado (`← → ↑ ↓`, `Enter`, `L` para bloquear, `R` para reiniciar, `Esc` para volver).
  * Ejecución de aplicaciones a pantalla completa dentro de la consola.

### 4. Aplicaciones integradas
* **Explorador**: navegación por carpetas virtuales (`Escritorio`, `Documentos`, `Descargas`, `Imágenes`).
* **Bloc de notas**: editor con guardado y limpieza persistentes en `localStorage` (muestra `datos.txt` por defecto si está configurado).
* **Terminal**: consola con comandos `help`, `clear`, `date`, `echo`, `ver`, `whoami` y `datos`.
* **Navegador (Edge Concept)**: barra de direcciones con historial (atrás/adelante/recargar/inicio), soporte para `iframe` externo con aviso si el sitio bloquea inserción y búsqueda en DuckDuckGo.
* **Configuración**: cambio en vivo de idioma, modo Escritorio/Gamer, tema claro/oscuro, fondos (`Aurora`, `Nebula`, `Océano`, `Bloom Claro`), paquetes de sonido, **Windows Update** simulado y gestión/reseteo de `datos.txt`.
* **Calculadora**: operaciones básicas con teclado en pantalla.
* **Guía de inicio**: recorrido interactivo de 5 pasos que permite anclar sitios web (`YouTube`, `Instagram`, `Facebook`, `Mercado Libre`, `Edge Concept`, `Outlook`) a la barra de tareas.
* **Acerca de**: ficha de versión oficial `v1.0-2027` adaptada al tema claro/oscuro.

### 5. Soporte Multi-Idioma (i18n), Audio sintetizado y BSOD
* **Sistema Multi-Idioma en tiempo real**: traducción completa y dinámica de todo el sistema operativo (OOBE, pantalla de bloqueo, escritorio, menú de inicio, aplicaciones, notificaciones toast, terminal, Modo Gamer y BSOD) sin necesidad de recargar la página.
  * **Idiomas soportados**:
    * 🇪🇸 **Español** *(por defecto)*
    * 🇺🇸 **English**
    * 🇧🇷 **Português**
    * 🇫🇷 **Français**
  * **Persistencia automática**: el idioma elegido se guarda en `datos.txt` y `localStorage`, y se puede cambiar en cualquier momento desde el asistente **OOBE** o en **Configuración > Idioma del sistema**.
* **Web Audio API** con 3 paquetes de sonido seleccionables (**Por Defecto, Retro y Vaporwave**) para bienvenida, inicio de sesión, bloqueo/apagado y BIOS.
* **BSOD (Pantalla Negra de la Muerte)** de broma con sonido distorsionado al eliminar **"Este equipo"** (vía menú contextual o tecla `Supr`/`Delete`), con contador de progreso y reinicio automático hacia la BIOS.

---

## 🛠️ Errores corregidos y mejoras de estabilidad

En esta versión (`v1.0-2027`) se reflejan varias correcciones de interfaz y lógica para evitar fallos en tiempo de ejecución:

* **Conflictos de animación en Menú de Inicio**: se envolvió el menú en un contenedor flex (`#start-menu-wrapper`) para centrarlo sin que la propiedad `transform` de las animaciones rompiera su posición.
* **Restricción de `fetch` en archivos locales (`file://`)**: se añadió respaldo automático en `localStorage` para detectar `datos.txt` si el navegador bloquea la lectura directa del archivo.
* **Bloqueo de audio y pantalla completa**: se incluyó `ctx.resume()` para contextos de audio suspendidos y la activación de pantalla completa en la primera interacción del usuario en caso de que el navegador la bloquee al cargar.
* **Aislamiento de la barra de tareas en Modo Gamer**: se agregaron reglas CSS específicas (`body.gamer-active`) para asegurar que el *dock*, el reloj y los paneles flotantes queden ocultos en modo consola.
* **Prevención de estados colgados en animaciones y paneles**: limpieza centralizada de temporizadores (`clearBootSequences()`), cancelación de timers de cierre/toast previos y banderas de control (`isAnimating`, `isClosing`, `isBsodActive`).
* **Respaldo en eventos del BSOD y apagado**: delegación de eventos de respaldo para la opción *Eliminar* en "Este equipo" y mensaje de aviso seguro si el navegador impide cerrar la pestaña automáticamente al apagar.
* **Validación en la Calculadora**: sanitización de expresiones antes de evaluarlas para evitar errores o ejecución de código no deseado.

---

## 🖥️ Tecnologías utilizadas

* **HTML5** & **JavaScript (Vanilla)**
* **Tailwind CSS** (CDN)
* **Lucide Icons** (SVG)
* **Google Fonts** (`Inter` y `JetBrains Mono`)
* **Web Audio API**, **i18n** propio y **localStorage**

---

## ▶️ Cómo usar

1. Abre `Concept12.html` en cualquier navegador moderno (Chrome, Edge, Firefox).
2. Durante el arranque **POST**, puedes presionar `DEL` o `F2` para entrar a la **UEFI BIOS Setup**.
3. Completa el asistente inicial **OOBE** (donde puedes elegir tu idioma preferido) o importa un `datos.txt` previo para acceder al escritorio o al Modo Gamer.

---

## 👀 Vista Previa

# Configuración Inicial
<img width="1920" height="1080" alt="Captura de pantalla 2026-12-18 001044" src="https://github.com/user-attachments/assets/ddc7c205-d9d7-4c5c-a7e8-0fdc0f35912a" />
<img width="1920" height="1080" alt="Captura de pantalla 2026-12-18 001105" src="https://github.com/user-attachments/assets/f8eea5d7-c09a-4dbd-a4d3-afe2298b9a0e" />
<img width="1920" height="1080" alt="Captura de pantalla 2026-12-18 001127" src="https://github.com/user-attachments/assets/6d9bb846-8597-4243-861f-24174805ac99" />
<img width="1920" height="1080" alt="Captura de pantalla 2026-12-18 001159" src="https://github.com/user-attachments/assets/a6a14796-a87b-41d3-9de2-da1dd447c725" />
<img width="1920" height="1079" alt="Captura de pantalla 2026-12-18 001224" src="https://github.com/user-attachments/assets/01efb4a5-85f4-4a5c-a915-30e54ade5526" />
<img width="1920" height="1080" alt="Captura de pantalla 2026-12-18 001240" src="https://github.com/user-attachments/assets/ace692a2-e146-44a7-a8c0-cac106355bb3" />
<img width="1920" height="1080" alt="Captura de pantalla 2026-12-18 001256" src="https://github.com/user-attachments/assets/74d7d542-1db8-4176-b68f-1f76d1d30eca" />
<img width="1920" height="1080" alt="Captura de pantalla 2026-12-18 001326" src="https://github.com/user-attachments/assets/ea86b12c-933f-4bc6-afad-e3f14b105400" />
<img width="1920" height="1080" alt="Captura de pantalla 2026-12-18 001351" src="https://github.com/user-attachments/assets/35ff6b67-c9c5-41e1-8690-b458ad862c2e" />
<img width="1920" height="1080" alt="Captura de pantalla 2026-12-18 001419" src="https://github.com/user-attachments/assets/1addce91-f2a4-424d-9176-4b70af00c637" />
<img width="1920" height="1080" alt="Captura de pantalla 2026-12-18 001435" src="https://github.com/user-attachments/assets/e5a5d354-9427-4a0d-b4e8-3772cb90ce47" />
<img width="1920" height="1080" alt="Captura de pantalla 2026-12-18 001454" src="https://github.com/user-attachments/assets/7284a362-399a-4497-96f4-2a8f1c0b5aab" />

# Interfaz de Escritorio
Modo Escritorio
<img width="1920" height="1080" alt="Captura de pantalla 2026-12-18 001657" src="https://github.com/user-attachments/assets/b1c13032-230d-44ad-8fc4-5ddfb196e0c8" />

Modo Gamer
<img width="1920" height="1080" alt="Captura de pantalla 2026-12-18 002751" src="https://github.com/user-attachments/assets/0f69fd22-1f1d-484f-8fe9-a9e166e84c01" />
