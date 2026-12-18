<img width="376" height="190" alt="Concept12" src="https://github.com/user-attachments/assets/d7cbd024-814b-481b-bb42-e87e102f9e8d" />

# Concept12

Prototipo web interactivo de **Windows 12 Concept (`v1.0-2027` / Build `28000.1000`)** desarrollado con asistencia de IA en un único archivo HTML (`windows_12_concept_dev5.html`)[cite: 1]. Simula la experiencia completa de un sistema operativo moderno con estética **Fluent Design / Glassmorphism** directamente en el navegador[cite: 1].

---

## ✨ Descripción General

Este concepto recrea el flujo real de encendido, configuración y uso de un sistema operativo, integrando **UEFI/BIOS interactiva**, asistente de configuración inicial (**OOBE**), pantalla de bloqueo, **Modo Escritorio** con ventanas flotantes y **Modo Gamer (Consola TV)** navegable por teclado[cite: 1].

---

## 🚀 Qué se construyó y agregó

### 1. Secuencia de arranque y Firmware UEFI/BIOS
* **Pantalla POST simulada** con detección de hardware (`ConceptCore Quantum X9`, test de RAM de `32768 MB`, `NVMe M.2`, GPU y estado de TPM 2.0 / Secure Boot) y *beep* de encendido[cite: 1].
* **Menú UEFI BIOS Setup interactivo** (accesible con `DEL` / `F2` o haciendo clic durante el POST) con pestañas **Main, Boot, Security y Exit**[cite: 1].
* Opciones persistentes en `localStorage` para **Fast Boot**, **POST Audio Beep**, **Secure Boot** y **TPM 2.0** (`F10` guarda y reinicia, `ESC` descarta y arranca)[cite: 1].
* **Boot Splash** animado de Windows 12 con transición hacia el OOBE o la pantalla de bloqueo[cite: 1].

### 2. Asistente de configuración inicial (OOBE) y `datos.txt`
* Flujo guiado de **8 pasos**: país/región, idioma, distribución de teclado, red Wi-Fi (opcional/omitible), tema (oscuro/claro), fondo de pantalla, creación de cuenta local (usuario obligatorio, contraseña opcional) y formato de escritorio (Escritorio o Gamer)[cite: 1].
* **Exportación e importación de `datos.txt`**: al finalizar se descarga automáticamente la configuración y permite reimportarla después o restaurarla desde `localStorage`[cite: 1].
* Pantalla de animación **"Hola / Preparando tu escritorio"** antes de entrar al sistema[cite: 1].

### 3. Sistema operativo y dos modos de uso
* **Modo Escritorio**:
  * Iconos interactivos, menú contextual personalizado (clic derecho) y barra de tareas flotante tipo *dock* acrílico[cite: 1].
  * **Menú de Inicio** centrado con buscador en tiempo real, aplicaciones ancladas, lista alfabética **"Todas las aplicaciones (A–Z)"**, accesos recomendados y botones de **Bloquear, Reiniciar y Apagar**[cite: 1].
  * **Panel de Ajustes Rápidos** con toggles de Wi-Fi/Bluetooth/Tema, controles de brillo y volumen, e indicador de batería[cite: 1].
  * **Gestor de ventanas** con animaciones suaves de apertura, cierre, minimización, restauración, maximización y arrastre (soporte para mouse y pantalla táctil)[cite: 1].
* **Modo Gamer (Consola TV)**:
  * Interfaz estilo consola sin barra de tareas, con tarjetas grandes navegables por teclado (`← → ↑ ↓`, `Enter`, `L` para bloquear, `R` para reiniciar, `Esc` para volver)[cite: 1].
  * Ejecución de aplicaciones a pantalla completa dentro de la consola[cite: 1].

### 4. Aplicaciones integradas
* **Explorador**: navegación por carpetas virtuales (`Escritorio`, `Documentos`, `Descargas`, `Imágenes`)[cite: 1].
* **Bloc de notas**: editor con guardado y limpieza persistentes en `localStorage` (muestra `datos.txt` por defecto si está configurado)[cite: 1].
* **Terminal**: consola con comandos `help`, `clear`, `date`, `echo`, `ver`, `whoami` y `datos`[cite: 1].
* **Navegador (Edge Concept)**: barra de direcciones con historial (atrás/adelante/recargar/inicio), soporte para `iframe` externo con aviso si el sitio bloquea inserción y búsqueda en DuckDuckGo[cite: 1].
* **Configuración**: cambio en vivo de idioma, modo Escritorio/Gamer, tema claro/oscuro, fondos (`Aurora`, `Nebula`, `Océano`, `Bloom Claro`), paquetes de sonido, **Windows Update** simulado y gestión/reseteo de `datos.txt`[cite: 1].
* **Calculadora**: operaciones básicas con teclado en pantalla[cite: 1].
* **Guía de inicio**: recorrido interactivo de 5 pasos que permite anclar sitios web (`YouTube`, `Instagram`, `Facebook`, `Mercado Libre`, `Edge Concept`, `Outlook`) a la barra de tareas[cite: 1].
* **Acerca de**: ficha de versión oficial `v1.0-2027` adaptada al tema claro/oscuro[cite: 1].

### 5. Audio sintetizado, Idiomas y BSOD
* **Internacionalización (i18n)** en tiempo real para **Español, English, Português y Français**[cite: 1].
* **Web Audio API** con 3 paquetes de sonido seleccionables (**Por Defecto, Retro y Vaporwave**) para bienvenida, inicio de sesión, bloqueo/apagado y BIOS[cite: 1].
* **BSOD (Pantalla Negra de la Muerte)** de broma con sonido distorsionado al eliminar **"Este equipo"** (vía menú contextual o tecla `Supr`/`Delete`), con contador de progreso y reinicio automático hacia la BIOS[cite: 1].

---

## 🛠️ Errores corregidos y mejoras de estabilidad

En esta versión (`dev5`) se reflejan varias correcciones de interfaz y lógica para evitar fallos en tiempo de ejecución:

* **Conflictos de animación en Menú de Inicio**: se envolvió el menú en un contenedor flex (`#start-menu-wrapper`) para centrarlo sin que la propiedad `transform` de las animaciones rompiera su posición[cite: 1].
* **Restricción de `fetch` en archivos locales (`file://`)**: se añadió respaldo automático en `localStorage` para detectar `datos.txt` si el navegador bloquea la lectura directa del archivo[cite: 1].
* **Bloqueo de audio y pantalla completa**: se incluyó `ctx.resume()` para contextos de audio suspendidos y la activación de pantalla completa en la primera interacción del usuario en caso de que el navegador la bloquee al cargar[cite: 1].
* **Aislamiento de la barra de tareas en Modo Gamer**: se agregaron reglas CSS específicas (`body.gamer-active`) para asegurar que el *dock*, el reloj y los paneles flotantes queden ocultos en modo consola[cite: 1].
* **Prevención de estados colgados en animaciones y paneles**: limpieza centralizada de temporizadores (`clearBootSequences()`), cancelación de timers de cierre/toast previos y banderas de control (`isAnimating`, `isClosing`, `isBsodActive`)[cite: 1].
* **Respaldo en eventos del BSOD y apagado**: delegación de eventos de respaldo para la opción *Eliminar* en "Este equipo" y mensaje de aviso seguro si el navegador impide cerrar la pestaña automáticamente al apagar[cite: 1].
* **Validación en la Calculadora**: sanitización de expresiones antes de evaluarlas para evitar errores o ejecución de código no deseado[cite: 1].

---

## 🖥️ Tecnologías utilizadas

* **HTML5** & **JavaScript (Vanilla)**[cite: 1]
* **Tailwind CSS** (CDN)[cite: 1]
* **Lucide Icons** (SVG)[cite: 1]
* **Google Fonts** (`Inter` y `JetBrains Mono`)[cite: 1]
* **Web Audio API** y **localStorage**[cite: 1]

---

## ▶️ Cómo usar

1. Abre `windows_12_concept_dev5.html` en cualquier navegador moderno (Chrome, Edge, Firefox)[cite: 1].
2. Durante el arranque **POST**, puedes presionar `DEL` o `F2` para entrar a la **UEFI BIOS Setup**[cite: 1].
3. Completa el asistente inicial **OOBE** (o importa un `datos.txt` previo) para acceder al escritorio o al Modo Gamer[cite: 1].
