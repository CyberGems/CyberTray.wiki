[English](Installation-and-Setup) · **Español**

# Instalación y configuración

---

## Requisitos del sistema

| Requisito | Mínimo |
|---|---|
| **Sistema operativo** | Windows 10 u 11 de 64 bits |
| **Arquitectura** | x64 |
| **Procesador** | Doble núcleo a 1 GHz o equivalente |
| **Memoria** | 2 GB |
| **Espacio en disco** | ~100 MB |
| **Entorno de ejecución** | Ninguno (Electron incluye todas las dependencias) |
| **Privilegios** | Usuario estándar |
---

## Instalación

1. Descarga la [última versión](https://github.com/CyberGems/CyberTray/releases/latest)
2. Ejecuta el instalador (`CyberTray-Setup-x.x.x.exe`)
3. Sigue el asistente de instalación
4. CyberTray se abre automáticamente al terminar

### Edición portable

La misma versión incluye también `CyberTray-Portable-x.x.x.exe`, un único ejecutable que no necesita instalación:

- Guárdalo en cualquier carpeta; los ajustes y las copias se guardan en una carpeta `data` creada a su lado, así que la instalación entera puede viajar en un USB.
- El inicio automático registra el propio archivo portable, ya que el proceso en ejecución vive en una copia temporal.
- No hay actualización silenciosa: el actualizador te lleva a la página de versiones y Acerca de explica el proceso manual. Sustituye el ejecutable y conserva la carpeta `data` para actualizar.

### Windows SmartScreen

Windows puede mostrar una advertencia de SmartScreen la primera vez que ejecutes el instalador de CyberTray; es algo esperado hasta que Windows acumule reputación suficiente para el archivo.

Para continuar:

1. Haz clic en **Más información**.
2. Haz clic en **Ejecutar de todos modos**.

---

## Primer arranque

En una instalación nueva sin accesos guardados, CyberTray abre un diálogo de bienvenida de tres pasos:

1. **Bienvenida**: elige el idioma de la interfaz
2. **Trae tus accesos**: selecciona Escritorio, Menú Inicio y Apps de Microsoft Store que quieras explorar, o elige **EMPEZAR VACÍO**. Los accesos originales nunca se mueven ni se eliminan, y se omiten desinstaladores y enlaces auxiliares
3. **Tu atajo global**: define el atajo que muestra u oculta CyberTray, o límpialo para usar solo el icono de la bandeja. El paso también indica cuántos accesos se importaron.

Cierra el diálogo con el botón X para terminar antes con las opciones elegidas hasta ese momento. El asistente solo aparece automáticamente en un perfil nuevo; para volver a abrirlo, usa **Configuración → General → Ver introducción de nuevo → Abrir**. Los accesos importados se pueden revisar, volver a explorar o deshacer más adelante en Configuración, dentro de Gestión de datos.

---

## Atajos de teclado

| Tecla | Acción | Ámbito |
|---|---|---|
| `Alt+Shift+T` (predeterminado) | Mostrar u ocultar el estante de CyberTray | Global |
| `Escape` | Salir del modo de selección | Aplicación |
| `Ctrl+A` | Seleccionar todos los accesos | Modo de selección |

---

## Desarrollo

### Requisitos previos
- [Node.js](https://nodejs.org/) 22.22.2+ (CI usa la última 22.x y 24.x)
- npm

### Preparación

```bash
git clone https://github.com/CyberGems/CyberTray.git
cd CyberTray
npm install
npm run dev
```

### Compilar para producción

```bash
npm run build
npm run build:electron
```

El instalador se genera en el directorio `release/`.

---

## Arquitectura

| Componente | Tecnología |
|---|---|
| Framework | Electron 42 + React 19 + TypeScript |
| Empaquetador | Vite 6 |
| Estilos | Propiedades CSS personalizadas con glassmorphism |

### Arquitectura de ventanas

La app tiene una ventana principal de estante más ventanas transitorias de bandeja, vigilante y punta de fijación. No existe una barra activadora independiente.

| Ventana | Función | Comportamiento |
|---|---|---|
| **Estante** | Panel principal de accesos | Superposición de área de trabajo de tamaño fijo; redimensionamiento desactivado; siempre al frente solo cuando está activado |

La comunicación usa IPC de Electron mediante `contextBridge`. Un asistente nativo comprueba el escritorio de entrada antes de admitir un gesto de esquina. El sondeo empieza en 100 ms y baja a 250 ms lejos de una esquina.
