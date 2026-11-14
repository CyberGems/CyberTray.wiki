[English](Data-Management) · **Español**

# Gestión de datos

---

## Copias automáticas

CyberTray guarda una copia de tu configuración de forma programada, para que un cambio equivocado nunca sea definitivo.

- **Frecuencia**: cada 6 horas, 12 horas, 24 horas o 7 días.
- **Copias a conservar**: 1, 3, 5 o 7. Al llegar al límite se borra la copia más antigua.
- **Destino**: la carpeta predeterminada dentro de tu perfil de usuario o cualquier carpeta que elijas. Si la carpeta elegida no está disponible, las copias vuelven a la predeterminada y el panel lo indica.
- **Copiar ahora**: crea una copia en cualquier momento, sin esperar a la programación.

Cada restauración guarda antes el estado actual, así que restaurar también se puede revertir.

---

## Copia y restauración (manual)

Exporta toda la configuración de CyberTray como un archivo JSON:

- Todos los accesos y categorías
- Iconos incrustados
- Ajustes y preferencias
- Configuración de la bóveda (el PIN se guarda con hash, nunca en texto plano)

Al importar se restaura todo desde el archivo de copia.

---

## Actualizaciones

CyberTray se actualiza desde el panel **Acerca de**, que consulta GitHub Releases mediante `electron-updater`:

1. **Buscar actualizaciones** compara tu versión con la última publicada.
2. Si hay una nueva, el panel muestra los cambios y ofrece **Descargar actualización**.
3. Al terminar la descarga, **Instalar y reiniciar** la aplica. Los ajustes se conservan.

Las **actualizaciones automáticas** solo te avisan cuando existe una versión nueva; la instalación siempre requiere tu confirmación. Pueden desactivarse en Acerca de.

---

## Almacenamiento de datos

CyberTray guarda todos los datos en local. No hay sincronización en la nube ni recopilación de datos.
