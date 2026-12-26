[English](System-Tray) · **Español**

# Bandeja del sistema

CyberTray es el lanzador de bandeja del suite, así que su propio icono controla el estante. Al hacer clic izquierdo en el icono (o al pulsar el atajo global, `Alt+Shift+T` por defecto) se muestra u oculta el estante; con el clic derecho se abre el menú de la app.

La información emergente del icono sigue el formato del suite: muestra `CyberTray · Alt+Shift+T` con el atajo global actual, o solo `CyberTray` cuando no hay atajo configurado. La versión aparece únicamente en la cabecera del menú, nunca en la información emergente.

---

## Tarjeta principal

| Elemento | Acción |
|---|---|
| **Cabecera** | Logo de CyberTray, nombre y versión. Al hacer clic se abre **Acerca de CyberTray**. |
| **Fila de estado** | `Panel visible` o `Panel oculto`. |
| **Mostrar CyberTray / Ocultar CyberTray** | Muestra u oculta el estante. Junto al elemento se muestra el atajo global. |
| **Nuevo acceso...** | Añade un acceso directo al estante. |
| **Ajustes...** | Abre el panel de configuración. |

---

## Accesos recientes

| Elemento | Acción |
|---|---|
| **Accesos recientes** | Una etiqueta de sección seguida de los cuatro accesos lanzados más recientemente. Al seleccionar uno se vuelve a lanzar. |
| **Ningún acceso reciente** | Se muestra cuando el historial está vacío. |
| **Ver todos los recientes (n)** | Aparece cuando hay más de cuatro. Abre un panel con hasta diez entradas, numeradas `1`–`9` y `0` como atajos, con la ruta o el destino completo en una información emergente. |

![Menú de la bandeja con el panel de accesos recientes abierto](images/wiki-tray-flyout-es.png)

*El menú de la bandeja con el panel de accesos recientes abierto: entradas numeradas del 1 al 6 con sus iconos, más el disparador «Ver todos los recientes».*

---

## Ayuda

El submenú Ayuda muestra las filas estándar del suite en este orden fijo:

| Elemento | Acción |
|---|---|
| **Atajos de teclado** | Abre la hoja de atajos de teclado. |
| **Documentación online** | Abre el wiki de CyberTray. |
| **Preguntas frecuentes** | Abre las FAQ del wiki. |
| **Registro de cambios** | Abre el registro de cambios del repositorio. |
| **Reportar un problema** | Abre el gestor de problemas del repositorio. |
| **Copiar info de diagnóstico** | Copia al portapapeles el bloque de diagnóstico (versión de la app, Electron, Chrome, Node, sistema operativo, indicador de portátil, idioma y ruta de configuración). |
| **Dar una estrella en GitHub** | Da una estrella al repositorio de CyberTray en GitHub. |
| **Sitio web oficial** | Abre cybergems.org. |
| **Donar** | Abre la sección de donaciones del repositorio. |
| **Mantener visible en la bandeja...** | Muestra el consejo para mantener CyberTray visible en la bandeja de Windows. |
| **Buscar actualizaciones...** | Abre el panel Acerca de y busca una versión nueva. |
| **Acerca de CyberTray...** | Abre el panel Acerca de. |

El submenú Ayuda del menú Más del estante usa el mismo orden y las mismas etiquetas y se abre como panel lateral. Ahí `Donar` es la primera fila del propio menú Más y no se repite dentro de Ayuda.

`Salir` cierra CyberTray y retira el icono de la bandeja.

---

## Comportamiento relacionado

- **Atajo global** (`Alt+Shift+T` por defecto) alterna el estante desde cualquier lugar. Consulta [Instalación y configuración](Installation-and-Setup-es).
- Las **esquinas activas** también pueden abrir el estante al dejar el cursor en una esquina de la pantalla. Consulta [Esquinas activas](Hotspots-es).
- **Seguir al cursor** o una pantalla fijada deciden en qué monitor se abre el estante. Consulta [Apariencia](Appearance-es).
- El menú sigue el idioma del estante, así que sus etiquetas coinciden con el resto de la app en los seis idiomas.
