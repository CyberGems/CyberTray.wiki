[English](Shortcut-Launcher) · **Español**

# Lanzador de accesos

El **Lanzador de accesos** es el corazón de CyberTray: un estante animado que se desliza desde el borde de la pantalla y te da acceso instantáneo a aplicaciones, archivos y URLs organizados.

---

## Añadir accesos

### Arrastrar y soltar
Arrastra archivos `.exe`, `.lnk` o cualquier otro archivo directamente al estante para registrarlo como acceso.

### Registro manual
Usa el botón **Añadir acceso** para buscar una aplicación o introducir una URL manualmente.

---

## Barra de herramientas del estante

La barra superior del estante deja los controles de diario a un clic:

- El deslizador de **tamaño de iconos** ajusta la cuadrícula.
- El **selector de vista** alterna entre cuadrícula y lista sin salir de la barra.
- El **botón del vigilante** activa o desactiva la vigilancia de novedades (brilla en verde mientras está activo); los controles completos siguen en Configuración.
- El **botón de importación** abre directamente Importación y sincronización de Windows.

### Búsqueda y filtro por tipo

El campo de búsqueda está en la cabecera del contenido, en la misma fila que la ruta de carpeta que filtra, y se enfoca con un subrayado animado. A su lado, el **filtro por tipo** reduce la cuadrícula a una sola clase de destino:

- Programas, apps de Microsoft Store, juegos de Steam, enlaces, scripts y archivos o carpetas.
- Cada opción indica cuántos accesos de ese tipo hay dentro de la carpeta y la búsqueda abiertas, no en toda la biblioteca.
- El tipo se deduce del destino y nunca se almacena, así que una biblioteca ya existente se clasifica sola sin necesidad de migración.

---

## Importación y sincronización de Windows

CyberTray puede leer los accesos directos que Windows ya tiene e incorporarlos al estante:

- **Orígenes**: escritorio, menú Inicio, cualquier carpeta personalizada y apps de Microsoft Store.
- **Revisión antes de importar**: elige el origen, la carpeta de destino y qué elementos conservar. Nada entra en la biblioteca hasta que lo confirmes.
- **Las sincronizaciones posteriores son aditivas**: se añaden los elementos nuevos y se actualizan los destinos cambiados, mientras tus carpetas, nombres, iconos, atajos, favoritos y estadísticas de uso quedan exactamente como los dejaste.
- **Nada se borra por ti**: los accesos que desaparecen del disco se informan, nunca se eliminan automáticamente.
- **Deshacer**: la última importación se revierte con un clic, tanto desde el panel de importación como desde el aviso de confirmación que aparece al aplicar.

### Iconos y juegos de Steam

- Los accesos importados muestran el **logo real de la aplicación a resolución completa** (hasta 256 px), sin la flecha de acceso directo. Las apps de Microsoft Store toman el logo del manifiesto de la app, así que los mosaicos se ven nítidos a cualquier tamaño.
- Los accesos que realmente no tienen icono dibujan un **glifo vectorial** en lugar del marcador genérico de Windows.
- **Los accesos de Steam se resuelven al ejecutable real del juego**: el subtítulo muestra la ruta del juego en vez de una cadena opaca `steam://`, y puedes abrir la carpeta del juego desde el acceso. También se encuentran los lanzadores guardados en subcarpetas. Los juegos que no están instalados conservan la entrada original de Steam y siguen abriéndose a través de Steam.
- **Los accesos de escritorio a apps de la Store se resuelven al id de la app**: un `.lnk` que apunta a `C:\Program Files\WindowsApps` lleva la identidad del paquete dentro del archivo, así que CyberTray la lee y guarda el id de la app. Esas entradas siguen funcionando después de borrar el archivo del escritorio, y la línea bajo el nombre muestra una etiqueta breve de origen en lugar del identificador en bruto.
- **Actualizar icono** en el menú contextual del acceso descarta la extracción en caché y vuelve a resolverla: relee el manifiesto de paquete de una app de la Store o repite la extracción a 256 px de un archivo. Muy útil después de que una app se actualice y cambie de logo.

---

## Vigilante de novedades

El vigilante se ofrece a añadir accesos a medida que aparecen, sin que tengas que abrir el estante:

- Vigila el **escritorio**, el **menú Inicio** y las **apps de Microsoft Store** (cada uno con su propio interruptor).
- El aviso aparece abajo a la derecha en el monitor donde está el cursor y nunca roba el foco.
- La **duración del aviso** controla cuánto espera antes de cerrarse solo.
- Lo que dejes sin decidir espera en el **centro de notificaciones** (la campana arriba a la derecha), donde puedes añadir, descartar o borrarlo todo de una vez.
- Los avisos se **deduplican por destino de apertura**: un instalador que deja el mismo acceso en el escritorio y en el menú Inicio avisa una sola vez, no dos. Los ejecutables o argumentos distintos sí se anuncian por separado.
- Está **desactivado por defecto**. Actívalo en Configuración, pestaña General, o con el botón del vigilante en la barra del estante.

---

## Organizar los accesos

### Categorías y carpetas
- Crea **categorías** para agrupar accesos relacionados
- Anida carpetas dentro de categorías para una organización más profunda
- Navega con el árbol de carpetas de la barra lateral

![Contenido de la carpeta abierto desde el árbol de la barra lateral](images/wiki-shelf-folders-es.png)

*El estante con la carpeta Desarrollo abierta: la ruta de navegación muestra TODOS / DESARROLLO y la barra lateral resalta la carpeta activa.*

### Favoritos
Marca los accesos más usados como **favoritos** para tenerlos a mano en lo alto del estante.

### Opciones de orden
- **Alfabético** — de la A a la Z
- **Más usados** — por frecuencia de apertura
- **Añadidos recientemente** — los más nuevos primero

---

## Apertura

- **Un solo clic** — abre un acceso
- **Apertura de grupo** — abre a la vez todos los accesos de una categoría
- **Búsqueda en tiempo real** — escribe para filtrar los accesos al instante
- **Teclado** — las flechas recorren la cuadrícula y `Enter` abre el acceso enfocado
- **Atajos por acceso** — asigna a cada acceso su propio atajo global desde su formulario de edición
- **Tira de recientes** — los últimos accesos abiertos, a un clic
- **Directorio de trabajo** — elige en qué carpeta se inicia un acceso

---

## Modo de selección múltiple

| Tecla | Acción |
|---|---|
| `Ctrl+A` | Seleccionar todos los accesos |
| `Escape` | Salir del modo de selección |

En el modo de selección puedes borrar accesos en bloque.

---

## Accesos sin carpeta

Los accesos que no pertenecen a ninguna carpeta se listan en **Todos**. No hay una categoría comodín en el árbol, y el contenedor oculto que los agrupa nunca aparece en el selector de carpetas ni como destino de arrastre.

---

## Importar y exportar (configuración)

Exporta toda tu configuración de accesos (con los iconos incrustados) como un archivo JSON de copia de seguridad. Al importarlo se restauran todos los accesos, categorías y ajustes. Esto es independiente de **Importación y sincronización de Windows**, que lee los accesos ya instalados en el sistema.
