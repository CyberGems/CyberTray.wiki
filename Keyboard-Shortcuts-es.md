[English](Keyboard-Shortcuts) · **Español**

# Atajos de teclado

CyberTray tiene un atajo global de fábrica y atajos que tú grabas para accesos concretos. La bandeja, la cuadrícula y el menú flotante también responden a teclas de navegación fijas, y los diálogos comparten el comportamiento habitual de **Esc** y **Tab**. Consulta [Configuración](Settings-es) para cambiar el atajo de la bandeja y [Lanzador de accesos](Shortcut-Launcher-es) para asignar atajos por acceso.

Pulsa **Ctrl+/** o elige **Ayuda > Atajos de teclado** en el menú Más, o en el menú de la bandeja, para abrir la hoja de referencia integrada. Muestra las combinaciones fijas y tus atajos globales actuales, con buscador y los controles habituales de cierre de los modales.

![Hoja de atajos de teclado con grupos de atajos y buscador](images/wiki-shortcuts-modal-es.png)

**Los atajos de ventana usan un modificador más una tecla.** **Mayús+Tab** retrocede el foco en los diálogos, como en cualquier aplicación de Windows; el atajo de la bandeja funciona desde cualquier aplicación, así que es el que puede usar dos modificadores.

## Atajos globales

| Atajo | Acción |
| --- | --- |
| **Alt+Mayús+T** | Valor de fábrica: mostrar u ocultar la bandeja. Configurable; al borrarlo se desactiva el atajo y quedan los controles de la bandeja. |
| **Atajo por acceso** | Sin valor de fábrica. Lanza un acceso concreto desde cualquier lugar tras grabar su combinación en [Lanzador de accesos](Shortcut-Launcher-es). |

- El grabador del atajo de bandeja exige al menos un modificador; el grabador por acceso acepta cualquier combinación que pulses.
- Electron normaliza `Meta` a Super y `Ctrl` a CommandOrControl al registrar un atajo global.

## Cuadrícula y carpetas

| Atajo | Acción |
| --- | --- |
| **Teclas de flecha** | Mover el foco un elemento, o una fila con Arriba/Abajo en la cuadrícula. |
| **Inicio** / **Fin** | Saltar al primer / último elemento. |
| **Entrar** / **Espacio** | Lanzar el acceso enfocado o abrir la carpeta enfocada. |
| **Supr** / **Retroceso** | Eliminar el acceso enfocado tras confirmarlo. |
| **Letras** | Salto por prefijo: va al acceso cuyo nombre empieza por lo tecleado. |
| **Esc** / **Abajo** desde el buscador | Llevar el foco a la cuadrícula. |

- El salto por prefijo usa un búfer de 800 ms y se aplica solo a la cuadrícula, no al buscador.

## Selección y bandeja

| Atajo | Acción |
| --- | --- |
| **Ctrl+A** / **Cmd+A** | Seleccionar todos los accesos visibles. |
| **Esc** | Salir del modo de selección. |
| **Supr** / **Retroceso** | Eliminar todos los accesos seleccionados. |
| **1**–**9**, **0** | Lanzar el acceso reciente correspondiente mientras está abierto el menú «Ver todos los recientes». |
| **Arriba** / **Abajo** | Mover el foco entre botones del menú flotante. |
| **Izquierda** / **Derecha** | Abrir o cerrar el menú flotante lateral. |
| **Entrar** / **Espacio** | Activar el botón enfocado del menú flotante. |
| **Esc** | Cerrar el menú flotante; si no hay ninguno abierto, ocultar la tarjeta de la bandeja. |

- Las teclas numéricas de recientes son controladores locales del menú abierto, no aceleradores globales.

## Diálogos y paneles

| Atajo | Acción |
| --- | --- |
| **Esc** | Cerrar diálogos, menús y paneles. |
| **Tab** / **Mayús+Tab** | Mover el foco dentro de los diálogos. |
| **Ctrl+/** | Abrir la hoja de atajos de teclado. |
| **Ctrl+F** | Enfocar el buscador de Configuración. |

- Las esquinas activas son gestos de permanencia del cursor, no teclas, y la Matriz de procesos solo usa controles de puntero. Consulta [Esquinas activas](Hotspots-es).
