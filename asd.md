# GUI, Backend C/OpenMP y Granja Distribuida NFS

## 1. Objetivo de esta wiki

Esta documentación describe cómo se conectan los elementos gráficos de la interfaz con el backend de procesamiento de imágenes y con la granja distribuida.

El objetivo es mostrar la trazabilidad completa del sistema:

```text
Interacción del usuario en la GUI
        ↓
Validaciones y construcción de comandos
        ↓
Ejecución local o distribuida
        ↓
Backend C/OpenMP
        ↓
Transformaciones BMP
        ↓
Resultados finales en /shared/tc3003/results