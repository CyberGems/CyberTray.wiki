[English](Backup) · **Español**

# Copias de seguridad

CyberTray guarda una copia de tu configuración según una programación y además exporta todo el ajuste bajo demanda, así que un cambio desafortunado nunca es definitivo. Ambas cosas están en **Configuración → Copia y datos**.

## Copias automáticas

- **Frecuencia**: cada 6 horas, 12 horas, 24 horas o 7 días.
- **Copias a conservar**: 1, 3, 5 o 7. Al alcanzar el límite se elimina la más antigua.
- **Destino**: la carpeta predeterminada dentro de tu perfil de usuario, o cualquier carpeta que elijas. Si la carpeta elegida no está disponible, las copias vuelven a la predeterminada y el panel lo indica.
- **Crear copia ahora**: crea una copia en cualquier momento, sin esperar a la programación.

Cada restauración guarda primero el estado actual, así que restaurar también es reversible.

## Copia y restauración (manual)

Exporta toda tu configuración de CyberTray como un archivo JSON:

- Todos los accesos directos y categorías
- Iconos incrustados
- Ajustes y preferencias
- La carpeta configurada de la caja fuerte

El PIN de la caja fuerte nunca se escribe en un archivo de copia: solo se guarda en el equipo como un hash con sal y se elimina de cualquier exportación. Importar restaura todo lo demás desde un archivo de copia.

## Edición portable

La edición portable guarda ajustes, copias y la caja fuerte en una carpeta `data` creada junto al ejecutable, así que todo el ajuste viaja con la carpeta.

## Relacionado

- [Gestión de datos](Data-Management-es) — actualizaciones, almacenamiento y el resto del panel de datos
- [Configuración](Settings-es) — la sección Copia y datos
- [Instalación y configuración](Installation-and-Setup-es) — edición portable y ubicación de los datos
