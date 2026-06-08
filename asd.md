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
```

La página explica qué ocurre cuando el usuario presiona botones, ajusta sliders, selecciona transformaciones, ejecuta el procesamiento local o lanza la granja distribuida desde la interfaz.

También documenta cómo se conectan estos componentes principales:

```text
main.py
assign_balanced_50.py
cluster_worker_nfs_fast.sh
image_processor/image_pipeline
image_processor/main.c
image_processor/image_transform.c
image_processor/bmp_image.c
/shared/tc3003/images
/shared/tc3003/assignments
/shared/tc3003/results
/shared/tc3003/logs
```

---

## 2. Alcance técnico

Esta wiki cubre las siguientes capas:

### 2.1 GUI en Python/Tkinter

Incluye:

- Construcción de la ventana principal.
- Pestañas de procesamiento, progreso, métricas, costos, cluster y consola.
- Selectores de carpetas.
- Drag & drop de imágenes BMP.
- Sliders de threads, kernel, máximo de imágenes, nodos y watts.
- Checkboxes de transformaciones.
- Botones de validación, compilación, procesamiento local y ejecución distribuida.
- Captura de salida estándar.
- Parseo de métricas.
- Exportación de reportes.

### 2.2 Integración Python con backend local

Incluye:

- Validación de estructura del proyecto.
- Construcción de comando CLI.
- Ejecución de `make`.
- Ejecución de `image_pipeline`.
- Lectura de `stdout`.
- Actualización de progreso.
- Parseo de métricas.
- Reporte final.

### 2.3 Integración Python con la granja distribuida

Incluye:

- Validación de NFS.
- Verificación de imágenes originales compartidas.
- Generación de asignación balanceada.
- Creación de symlinks por nodo.
- Precalentamiento opcional de caché.
- Ejecución de `mpirun`.
- Lanzamiento de un worker por computadora.
- Verificación de resultados finales.

### 2.4 Backend C/OpenMP

Incluye:

- Parseo de argumentos.
- Lectura de imágenes BMP.
- Aplicación de transformaciones.
- Uso de OpenMP.
- Escritura de resultados.
- Cálculo de métricas.
- Impresión de resultados por stdout.

### 2.5 Sistema distribuido

Incluye:

- OpenMPI.
- SSH.
- Hostfile.
- NFS.
- Symlinks relativos.
- Tres equipos conectados en red local.
- Resultados compartidos visibles por todos los nodos.

---

## 3. Arquitectura general

El sistema está dividido en tres capas principales:

```text
┌──────────────────────────────────────────────────────────┐
│                    GUI Python/Tkinter                    │
│                         main.py                          │
│                                                          │
│  - Configura parámetros                                  │
│  - Ejecuta modo local                                    │
│  - Ejecuta modo granja                                   │
│  - Muestra progreso                                      │
│  - Muestra métricas                                      │
│  - Muestra consola                                       │
│  - Calcula costos                                        │
└──────────────────────────────────────────────────────────┘
                            │
                            │ subprocess / mpirun
                            ▼
┌──────────────────────────────────────────────────────────┐
│                  Capa de integración                     │
│                                                          │
│  assign_balanced_50.py                                   │
│  cluster_worker_nfs_fast.sh                              │
│  /opt/tc3003/hosts.openmpi                               │
│                                                          │
│  - Genera asignación balanceada                          │
│  - Lanza procesos en los nodos                           │
│  - Decide qué carpeta procesa cada equipo                │
│  - Conecta NFS con el backend C                          │
└──────────────────────────────────────────────────────────┘
                            │
                            │ CLI
                            ▼
┌──────────────────────────────────────────────────────────┐
│                    Backend C/OpenMP                      │
│                                                          │
│  image_processor/image_pipeline                          │
│  image_processor/main.c                                  │
│  image_processor/image_transform.c                       │
│  image_processor/bmp_image.c                             │
│                                                          │
│  - Lee BMP                                               │
│  - Procesa píxeles                                       │
│  - Usa OpenMP                                            │
│  - Escribe BMP finales                                   │
│  - Imprime métricas                                      │
└──────────────────────────────────────────────────────────┘
                            │
                            ▼
┌──────────────────────────────────────────────────────────┐
│                       NFS compartido                     │
│                     /shared/tc3003                       │
│                                                          │
│  images/       -> 150 imágenes originales                │
│  assignments/  -> 50 symlinks por nodo                   │
│  results/      -> 900 resultados finales                 │
│  logs/         -> logs de ejecución                      │
└──────────────────────────────────────────────────────────┘
```

---

## 4. Inventario de componentes por capa

| Capa | Componente | Archivo / ruta | Responsabilidad principal |
|---|---|---|---|
| GUI | Aplicación principal | `main.py` | Construye la interfaz gráfica y controla la ejecución |
| GUI | Clase principal | `ModernImageProcessorGUI` | Administra estado, eventos, validaciones y procesos |
| GUI | Header | `_build_layout()` | Crea título, botones principales y logo |
| GUI | Pestaña Procesamiento | `_build_processing_tab()` | Entrada, salida, sliders y transformaciones |
| GUI | Pestaña Progreso | `_build_progress_tab()` | Barra de progreso, ETA y estado |
| GUI | Pestaña Métricas | `_build_metrics_tab()` | Tarjetas con métricas del backend |
| GUI | Pestaña Costos | `_build_costs_tab()` | Cálculo anual local vs AWS |
| GUI | Pestaña Cluster | `_build_cluster_tab()` | Plan y ejecución de granja |
| GUI | Pestaña Consola | `_build_console_tab()` | Salida completa de procesos |
| GUI | Drag & drop | `_handle_drop_event()` | Recibe archivos BMP arrastrados |
| GUI | Selección BMP | `choose_dropped_files()` | Agrega imágenes individuales |
| GUI | Selección carpeta entrada | `choose_input_dir()` | Define carpeta local de entrada |
| GUI | Selección carpeta salida | `choose_output_dir()` | Define carpeta local de salida |
| GUI | Validación local | `validate_structure()` | Revisa carpetas, backend y parámetros |
| GUI | Compilación | `compile_async()` / `_compile_worker()` | Ejecuta `make` sobre `image_processor` |
| GUI | Ejecución local | `run_processing()` / `_run_worker()` | Lanza `image_pipeline` local |
| GUI | Parseo de stdout | `parse_program_line()` | Extrae progreso y métricas |
| GUI | Reporte | `save_metrics_report()` | Guarda métricas en TXT/JSON |
| GUI / Cluster | Validación NFS | `validate_nfs_cluster()` | Revisa imágenes y rutas compartidas |
| GUI / Cluster | Asignación | `generate_balanced_assignments()` | Ejecuta `assign_balanced_50.py` |
| GUI / Cluster | Caché | `warm_nfs_cache()` | Lee imágenes antes de demo |
| GUI / Cluster | Ejecución granja | `run_cluster_processing()` | Lanza `mpirun` |
| GUI / Cluster | Verificación final | `verify_cluster_results()` | Confirma 900 resultados |
| Integración | Asignador | `assign_balanced_50.py` | Reparte 150 imágenes en 3 grupos de 50 |
| Integración | Worker distribuido | `cluster_worker_nfs_fast.sh` | Ejecuta backend en cada nodo |
| Integración | Hostfile | `/opt/tc3003/hosts.openmpi` | Define nodos MPI |
| Backend C | Ejecutable | `image_processor/image_pipeline` | Procesa BMP desde CLI |
| Backend C | Orquestador | `image_processor/main.c` | Parseo, validaciones, métricas y flujo |
| Backend C | Transformaciones | `image_processor/image_transform.c` | Aplica filtros con OpenMP |
| Backend C | Header transformaciones | `image_processor/image_transform.h` | Declara funciones de filtros |
| Backend C | BMP I/O | `image_processor/bmp_image.c` | Lectura y escritura BMP |
| Backend C | Header BMP | `image_processor/bmp_image.h` | Define estructuras BMP |
| Sistema | NFS físico | `/srv/tc3003_nfs` | Carpeta real exportada desde master |
| Sistema | NFS montado | `/shared/tc3003` | Ruta común visible en todos los nodos |
| Sistema | Imágenes originales | `/shared/tc3003/images` | 150 BMP originales |
| Sistema | Asignaciones | `/shared/tc3003/assignments` | Symlinks por nodo |
| Sistema | Resultados | `/shared/tc3003/results` | 900 BMP finales |
| Sistema | Logs | `/shared/tc3003/logs` | Evidencia de ejecución |

---

## 5. Mapa de elementos gráficos y procesos relacionados

| Elemento gráfico | Evento UI | Función Python | Dato que genera | Comando / argumento | Efecto final |
|---|---|---|---|---|---|
| Botón **Procesar** | Clic | `run_processing()` | Configuración local completa | `image_pipeline` | Procesa imágenes en una sola PC |
| Botón **Cancelar** | Clic | `cancel_processing()` | Señal de terminación | `process.terminate()` | Cancela proceso activo |
| Botón **Compilar** | Clic | `compile_async()` | Comando `make` | `make -C image_processor` | Genera ejecutable C |
| Botón **Validar estructura** | Clic | `validate_structure()` | Lista de errores o éxito | Validaciones Python | Bloquea ejecución inválida |
| Campo **Carpeta de entrada** | Selección | `choose_input_dir()` | Ruta local | `--input <ruta>` | Define entrada local |
| Campo **Carpeta de salida** | Selección | `choose_output_dir()` | Ruta local | `--output <ruta>` | Define salida local |
| Zona drag & drop | Soltar archivos | `_handle_drop_event()` | Lista de BMP | `--input-list` | Usa archivos seleccionados |
| Botón **Agregar BMP** | Clic | `choose_dropped_files()` | Lista de BMP | `--input-list` | Agrega imágenes manuales |
| Botón **Limpiar** | Clic | `clear_dropped_files()` | Lista vacía | No ejecuta backend | Limpia selección |
| Tabla de imágenes | Refresco | `_refresh_input_files_list()` | Lista visible | No aplica | Muestra archivos a procesar |
| Checkbox **Todas** | Marcar/desmarcar | `_toggle_all_transforms()` | Todas o ninguna | `--transforms` | Activa/desactiva filtros |
| Checkbox **Escala de grises** | Marcar | `get_selected_transform_keys()` | `gray` | `--transforms gray` | Genera `_gray.bmp` |
| Checkbox **Espejo horizontal color** | Marcar | `get_selected_transform_keys()` | `mirror_h_color` | `--transforms mirror_h_color` | Genera `_mirror_h_color.bmp` |
| Checkbox **Espejo vertical color** | Marcar | `get_selected_transform_keys()` | `mirror_v_color` | `--transforms mirror_v_color` | Genera `_mirror_v_color.bmp` |
| Checkbox **Espejo horizontal gris** | Marcar | `get_selected_transform_keys()` | `mirror_h_gray` | `--transforms mirror_h_gray` | Genera `_mirror_h_gray.bmp` |
| Checkbox **Espejo vertical gris** | Marcar | `get_selected_transform_keys()` | `mirror_v_gray` | `--transforms mirror_v_gray` | Genera `_mirror_v_gray.bmp` |
| Checkbox **Desenfoque color** | Marcar | `get_selected_transform_keys()` | `blur_color` | `--transforms blur_color` | Genera `_blur_k55.bmp` |
| Slider **Threads OpenMP** | Mover | `_slider_changed()` | Entero `threads` | `--threads N` | Define threads locales |
| Slider **Kernel desenfoque** | Mover | `_slider_changed()` | Entero impar `kernel` | `--kernel N` | Define kernel blur |
| Slider **Máximo de imágenes** | Mover | `_slider_changed()` | Entero `max_images` | `--max-images N` | Limita lote local |
| Slider **Nodos locales** | Mover | `_cost_inputs_changed()` | Entero `node_count` | Fórmula costos | Cambia cálculo anual |
| Slider **Watts por nodo** | Mover | `_cost_inputs_changed()` | Watts | Fórmula costos | Cambia costo eléctrico |
| Campo **Costo kWh** | Editar | `recalculate_costs()` | MXN/kWh | Fórmula costos | Calcula costo local |
| Campo **AWS MXN/h** | Editar | `recalculate_costs()` | MXN/h | Fórmula costos | Calcula costo AWS |
| Pestaña **Consola** | Salida proceso | `append_log()` | Texto stdout | No aplica | Evidencia de ejecución |
| Pestaña **Métricas** | Post-ejecución | `parse_program_line()` | RunMetrics | stdout backend | Muestra rendimiento |
| Botón **Validar NFS** | Clic | `validate_nfs_cluster()` | Conteos NFS | `find /shared/tc3003/images` | Verifica 150 imágenes |
| Botón **Generar asignación** | Clic | `generate_balanced_assignments()` | Symlinks | `python3 assign_balanced_50.py` | Crea 50 asignadas por nodo |
| Botón **Precalentar caché** | Clic | `warm_nfs_cache()` | Lecturas previas | `cat imagen > /dev/null` | Reduce latencia inicial |
| Botón **Ejecutar granja** | Clic | `run_cluster_processing()` | Comando MPI | `mpirun ... cluster_worker_nfs_fast.sh` | Procesa en 3 nodos |
| Botón **Verificar resultados** | Clic | `verify_cluster_results()` | Conteo final | `find /shared/tc3003/results` | Confirma 900 salidas |

---

## 6. Flujo por ejecución local

El modo local permite probar el backend sin usar la granja.

```text
1. Usuario abre main.py
2. Usuario selecciona carpeta de entrada
3. Usuario selecciona carpeta de salida
4. Usuario selecciona transformaciones
5. Usuario ajusta threads
6. Usuario ajusta kernel
7. Usuario define máximo de imágenes
8. Usuario presiona Procesar
9. GUI valida estructura
10. GUI compila el backend si está activada la opción
11. GUI construye comando CLI
12. GUI ejecuta image_pipeline con subprocess.Popen()
13. Backend lee BMP
14. Backend llama image_transform.c
15. OpenMP paraleliza el procesamiento
16. Backend escribe BMP de salida
17. Backend imprime métricas
18. GUI captura stdout
19. GUI actualiza consola, progreso y métricas
20. GUI guarda reporte
```

Comando local típico:

```bash
./image_processor/image_pipeline \
  --input /opt/tc3003/Evaluacion-Final/images \
  --output /opt/tc3003/Evaluacion-Final/output_gui \
  --kernel 55 \
  --threads 8 \
  --max-images 50 \
  --transforms gray,mirror_h_color,mirror_v_color,mirror_h_gray,mirror_v_gray,blur_color
```

---

## 7. Flujo por ejecución distribuida

El modo distribuido usa OpenMPI, NFS y symlinks.

```text
1. Usuario abre main.py
2. Usuario entra a la pestaña Cluster
3. Usuario presiona Validar NFS
4. GUI verifica /shared/tc3003/images
5. GUI confirma 150 imágenes originales
6. Usuario presiona Generar asignación
7. GUI ejecuta assign_balanced_50.py
8. Se crean 50 symlinks para master
9. Se crean 50 symlinks para node1
10. Se crean 50 symlinks para node2
11. Usuario puede presionar Precalentar caché
12. GUI lee imágenes asignadas para reducir latencia inicial
13. Usuario presiona Ejecutar granja
14. GUI limpia /shared/tc3003/results
15. GUI limpia /shared/tc3003/logs
16. GUI ejecuta mpirun
17. OpenMPI lanza un proceso en master
18. OpenMPI lanza un proceso en node1
19. OpenMPI lanza un proceso en node2
20. Cada nodo ejecuta cluster_worker_nfs_fast.sh
21. Cada worker detecta su hostname
22. Cada worker selecciona su carpeta assignments
23. Cada worker llama image_pipeline
24. Cada image_pipeline procesa 50 imágenes
25. Cada nodo genera 300 resultados
26. Todos escriben en /shared/tc3003/results
27. Al terminar existen 900 BMP finales
28. GUI muestra consola, progreso y métricas
29. Usuario presiona Verificar resultados
```

Comando distribuido:

```bash
THREADS=8 KERNEL=55 mpirun --hostfile /opt/tc3003/hosts.openmpi -np 3 \
  -x THREADS -x KERNEL \
  bash -lc '/opt/tc3003/Evaluacion-Final/cluster_worker_nfs_fast.sh'
```

---

## 8. GUI a backend local

La GUI convierte los valores seleccionados por el usuario en argumentos CLI.

### 8.1 Campos generados por la GUI

| Dato visual | Variable / fuente | Argumento CLI |
|---|---|---|
| Carpeta de entrada | `input_dir` | `--input` |
| Lista drag & drop | `dropped_files` | `--input-list` |
| Carpeta de salida | `output_dir` | `--output` |
| Threads | `threads` | `--threads` |
| Kernel | `kernel` | `--kernel` |
| Máximo de imágenes | `max_images` | `--max-images` |
| Transformaciones | `transform_vars` | `--transforms` |

### 8.2 Construcción del comando

La función que construye el comando local es:

```text
_single_command()
```

Conceptualmente produce:

```text
[
  "image_processor/image_pipeline",
  "--input", "<entrada>",
  "--output", "<salida>",
  "--kernel", "<kernel>",
  "--threads", "<threads>",
  "--max-images", "<max_images>",
  "--transforms", "<lista_csv>"
]
```

Ejemplo real:

```bash
image_processor/image_pipeline \
  --input /opt/tc3003/Evaluacion-Final/images \
  --output /opt/tc3003/Evaluacion-Final/output_gui \
  --kernel 55 \
  --threads 8 \
  --max-images 50 \
  --transforms gray,mirror_h_color,mirror_v_color,mirror_h_gray,mirror_v_gray,blur_color
```

---

## 9. GUI a granja distribuida

En modo granja, la GUI no ejecuta directamente `image_pipeline` sobre una carpeta local. Primero prepara el ambiente distribuido.

### 9.1 Rutas usadas por la GUI

| Campo | Valor |
|---|---|
| Código local | `/opt/tc3003/Evaluacion-Final` |
| Shared root NFS | `/shared/tc3003` |
| Imágenes originales | `/shared/tc3003/images` |
| Asignaciones | `/shared/tc3003/assignments` |
| Resultados | `/shared/tc3003/results` |
| Logs | `/shared/tc3003/logs` |
| Hostfile OpenMPI | `/opt/tc3003/hosts.openmpi` |
| Asignador | `/opt/tc3003/Evaluacion-Final/assign_balanced_50.py` |
| Worker distribuido | `/opt/tc3003/Evaluacion-Final/cluster_worker_nfs_fast.sh` |

### 9.2 Acciones de la pestaña Cluster

| Acción GUI | Comando equivalente | Resultado esperado |
|---|---|---|
| Validar NFS | `find /shared/tc3003/images -iname "*.bmp" \| wc -l` | 150 imágenes |
| Generar asignación | `python3 assign_balanced_50.py` | 50 symlinks por nodo |
| Precalentar caché | `cat imagen.bmp > /dev/null` | Imágenes leídas antes de demo |
| Ejecutar granja | `mpirun --hostfile ...` | 900 resultados |
| Verificar resultados | `find /shared/tc3003/results -iname "*.bmp" \| wc -l` | 900 archivos |

---

## 10. Asignación balanceada

El archivo:

```text
/opt/tc3003/Evaluacion-Final/assign_balanced_50.py
```

genera la asignación de imágenes para la granja.

### 10.1 Entrada del asignador

```text
/shared/tc3003/images
```

Esta carpeta contiene:

```text
150 imágenes BMP originales
peso aproximado: 11 GB
```

### 10.2 Salida del asignador

```text
/shared/tc3003/assignments/master
/shared/tc3003/assignments/node1
/shared/tc3003/assignments/node2
```

Cada carpeta contiene 50 enlaces simbólicos.

### 10.3 Razón del balanceo

La primera versión usaba prefijos:

```text
master -> A
node1  -> B
node2  -> C
```

La versión final ya no depende de eso. En cambio, reparte las imágenes intentando balancear el tamaño total asignado a cada nodo.

Esto ayuda porque no todas las imágenes pesan exactamente lo mismo. Si un grupo contiene imágenes más pesadas, ese nodo podría tardar más.

### 10.4 Uso de symlinks

El asignador no copia imágenes. Crea enlaces simbólicos.

Ejemplo:

```text
/shared/tc3003/assignments/master/A1.bmp
```

apunta a:

```text
../../images/A1.bmp
```

Así:

```text
assignments/master/A1.bmp
        ↓
../../images/A1.bmp
        ↓
/shared/tc3003/images/A1.bmp
```

### 10.5 Por qué los symlinks son relativos

Un symlink absoluto como:

```text
/srv/tc3003_nfs/images/A1.bmp
```

solo funciona en `master`, porque `/srv/tc3003_nfs` es la ruta física del servidor NFS.

En cambio, un symlink relativo como:

```text
../../images/A1.bmp
```

funciona en:

```text
master
node1
node2
```

porque los tres ven la misma ruta montada:

```text
/shared/tc3003
```

---

## 11. Worker distribuido

El archivo:

```text
/opt/tc3003/Evaluacion-Final/cluster_worker_nfs_fast.sh
```

es ejecutado por OpenMPI en cada nodo.

### 11.1 Responsabilidades del worker

```text
1. Detectar hostname
2. Convertir hostname a NODE_ID
3. Seleccionar carpeta de entrada
4. Verificar que existan 50 imágenes asignadas
5. Crear carpeta de logs
6. Ejecutar image_pipeline
7. Escribir resultados en NFS
8. Guardar logs
```

### 11.2 Mapeo de host a entrada

| Hostname | NODE_ID | Entrada |
|---|---|---|
| `master` | `master` | `/shared/tc3003/assignments/master` |
| `node1` | `node1` | `/shared/tc3003/assignments/node1` |
| `node2` | `node2` | `/shared/tc3003/assignments/node2` |
| `VM-Ubuntu-MacOs` | `node2` | `/shared/tc3003/assignments/node2` |

### 11.3 Comando ejecutado por cada worker

```bash
/opt/tc3003/Evaluacion-Final/image_processor/image_pipeline \
  --input /shared/tc3003/assignments/<NODE_ID> \
  --output /shared/tc3003/results \
  --kernel "$KERNEL" \
  --threads "$THREADS" \
  --max-images 50 \
  --transforms gray,mirror_h_color,mirror_v_color,mirror_h_gray,mirror_v_gray,blur_color
```

Ejemplo en `node1`:

```bash
/opt/tc3003/Evaluacion-Final/image_processor/image_pipeline \
  --input /shared/tc3003/assignments/node1 \
  --output /shared/tc3003/results \
  --kernel 55 \
  --threads 8 \
  --max-images 50 \
  --transforms gray,mirror_h_color,mirror_v_color,mirror_h_gray,mirror_v_gray,blur_color
```

---

## 12. Parseo y orquestación en C

El ejecutable principal es:

```text
image_processor/image_pipeline
```

El archivo principal de control es:

```text
image_processor/main.c
```

### 12.1 Responsabilidades de `main.c`

```text
1. Leer argumentos CLI
2. Validar carpeta de entrada
3. Validar carpeta de salida
4. Validar kernel
5. Validar número de threads
6. Validar max-images
7. Parsear transformaciones
8. Recorrer imágenes BMP
9. Llamar funciones de transformación
10. Escribir resultados
11. Contar archivos generados
12. Calcular píxeles procesados
13. Calcular bytes procesados
14. Calcular throughput
15. Imprimir métricas
```

### 12.2 Argumentos recibidos

| Argumento | Ejemplo | Uso |
|---|---|---|
| `--input` | `/shared/tc3003/assignments/node1` | Carpeta con BMP de entrada |
| `--output` | `/shared/tc3003/results` | Carpeta de resultados |
| `--kernel` | `55` | Tamaño kernel blur |
| `--threads` | `8` | Threads OpenMP |
| `--max-images` | `50` | Límite de imágenes |
| `--transforms` | `gray,mirror_h_color,...` | Transformaciones activas |

---

## 13. Relación entre filtro GUI, argumento CLI, función C y archivo generado

| GUI | Código CLI | Archivo C | Función conceptual | Tipo de transformación | Sufijo salida |
|---|---|---|---|---|---|
| Escala de grises | `gray` | `image_transform.c` | transformación gris | RGB a gris | `_gray.bmp` |
| Espejo horizontal color | `mirror_h_color` | `image_transform.c` | espejo horizontal color | Izquierda-derecha color | `_mirror_h_color.bmp` |
| Espejo vertical color | `mirror_v_color` | `image_transform.c` | espejo vertical color | Arriba-abajo color | `_mirror_v_color.bmp` |
| Espejo horizontal gris | `mirror_h_gray` | `image_transform.c` | espejo horizontal + gris | Izquierda-derecha gris | `_mirror_h_gray.bmp` |
| Espejo vertical gris | `mirror_v_gray` | `image_transform.c` | espejo vertical + gris | Arriba-abajo gris | `_mirror_v_gray.bmp` |
| Desenfoque color | `blur_color` | `image_transform.c` | blur color | Box blur color | `_blur_k55.bmp` |

### 13.1 Ejemplo de trazabilidad de un filtro

```text
Checkbox Desenfoque color
        ↓
transform_vars["blur_color"] = True
        ↓
get_selected_transform_keys()
        ↓
--transforms blur_color
        ↓
main.c parsea transformaciones
        ↓
image_transform.c ejecuta blur color
        ↓
archivo generado: imagen_blur_k55.bmp
```

---

## 14. Validaciones por capa

| Capa | Validación |
|---|---|
| GUI local | Existe carpeta de entrada |
| GUI local | Existe o puede crearse carpeta de salida |
| GUI local | Hay al menos una imagen BMP |
| GUI local | Hay al menos una transformación seleccionada |
| GUI local | Kernel impar entre 55 y 155 |
| GUI local | Threads mayor o igual a 1 |
| GUI local | `image_processor/Makefile` existe |
| GUI local | `image_pipeline` existe o puede compilarse |
| GUI cluster | Existe `/shared/tc3003` |
| GUI cluster | Existe `/shared/tc3003/images` |
| GUI cluster | Hay 150 BMP originales |
| GUI cluster | Existe `/opt/tc3003/hosts.openmpi` |
| GUI cluster | Existe `assign_balanced_50.py` |
| GUI cluster | Existe `cluster_worker_nfs_fast.sh` |
| Asignador | Verifica 150 imágenes |
| Asignador | Crea 50 symlinks por nodo |
| Asignador | Usa symlinks relativos |
| Worker | Verifica carpeta de asignación |
| Worker | Verifica 50 imágenes asignadas |
| Worker | Verifica ejecutable local |
| Backend C | Revalida argumentos |
| Backend C | Valida lectura BMP |
| Backend C | Valida escritura BMP |
| Backend C | Reporta errores por stdout/stderr |

---

## 15. Manejo de concurrencia

El sistema usa concurrencia en tres niveles.

### 15.1 Concurrencia en la GUI

La GUI usa threads de Python para no congelar la ventana.

```text
Tkinter main loop
      │
      └── worker thread
              │
              └── subprocess.Popen()
```

Esto permite que mientras corre el backend o la granja:

```text
- la ventana siga respondiendo
- la consola se actualice
- la barra de progreso avance
- se puedan mostrar errores
```

### 15.2 Concurrencia distribuida con OpenMPI

OpenMPI lanza procesos en distintas computadoras:

```text
mpirun -np 3
  ├── rank 0 en master
  ├── rank 1 en node1
  └── rank 2 en node2
```

Cada rank ejecuta:

```text
cluster_worker_nfs_fast.sh
```

Así, las tres computadoras trabajan al mismo tiempo.

### 15.3 Concurrencia local con OpenMP

Dentro de cada nodo, el backend usa OpenMP.

```text
Nodo
  └── image_pipeline
        └── OpenMP threads
```

En la ejecución final se usa:

```text
THREADS=8
```

Por lo tanto:

```text
master -> 8 threads
node1  -> 8 threads
node2  -> 8 threads
```

La arquitectura completa es híbrida:

```text
OpenMPI distribuye entre computadoras
OpenMP paraleliza dentro de cada computadora
```

---

## 16. Entradas y salidas observables

| Entrada | Origen | Salida / efecto |
|---|---|---|
| Imágenes originales | `/shared/tc3003/images` | 150 BMP |
| Asignación | `assign_balanced_50.py` | 50 symlinks por nodo |
| Threads | Slider GUI / `THREADS` | `--threads` |
| Kernel | Slider GUI / `KERNEL` | `--kernel` |
| Transformaciones | Checkboxes GUI | `--transforms` |
| Hostfile | `/opt/tc3003/hosts.openmpi` | Nodos MPI |
| Worker | `cluster_worker_nfs_fast.sh` | Ejecuta backend por nodo |
| Backend | `image_pipeline` | Procesa BMP |
| Resultados | `/shared/tc3003/results` | 900 BMP |
| Logs | `/shared/tc3003/logs` | Evidencia de ejecución |
| Métricas | stdout backend | GUI y reporte |

Fórmula general:

```text
total_resultados = cantidad_imagenes × cantidad_transformaciones
```

En la ejecución final:

```text
150 imágenes × 6 transformaciones = 900 archivos BMP
```

---

## 17. Trazabilidad por funcionalidad

### 17.1 Carga de imágenes en modo local

```text
choose_input_dir()
  ↓
input_dir
  ↓
count_input_images()
  ↓
_single_command()
  ↓
--input <carpeta>
  ↓
image_pipeline
```

### 17.2 Carga de imágenes en modo granja

```text
/shared/tc3003/images
  ↓
assign_balanced_50.py
  ↓
/shared/tc3003/assignments/master
/shared/tc3003/assignments/node1
/shared/tc3003/assignments/node2
  ↓
cluster_worker_nfs_fast.sh
  ↓
image_pipeline --input /shared/tc3003/assignments/<nodo>
```

### 17.3 Selección de transformaciones

```text
Checkboxes
  ↓
transform_vars
  ↓
get_selected_transform_keys()
  ↓
--transforms gray,mirror_h_color,...
  ↓
main.c
  ↓
image_transform.c
  ↓
archivos BMP generados
```

### 17.4 Configuración de kernel

```text
Slider Kernel
  ↓
kernel
  ↓
--kernel 55
  ↓
main.c
  ↓
image_transform.c
  ↓
blur_color
  ↓
archivo _blur_k55.bmp
```

### 17.5 Configuración de threads

Modo local:

```text
Slider Threads
  ↓
threads
  ↓
--threads 8
  ↓
main.c
  ↓
omp_set_num_threads(8)
```

Modo granja:

```text
Slider Threads
  ↓
THREADS=8
  ↓
mpirun -x THREADS
  ↓
cluster_worker_nfs_fast.sh
  ↓
image_pipeline --threads 8
  ↓
OpenMP
```

### 17.6 Ejecución local

```text
Botón Procesar
  ↓
run_processing()
  ↓
validate_for_run()
  ↓
compile_sync_for_run()
  ↓
_run_worker()
  ↓
subprocess.Popen(image_pipeline)
  ↓
parse_program_line()
  ↓
pestaña Métricas
```

### 17.7 Ejecución distribuida

```text
Botón Ejecutar granja
  ↓
run_cluster_processing()
  ↓
rm -rf /shared/tc3003/results
  ↓
python3 assign_balanced_50.py
  ↓
mpirun
  ↓
cluster_worker_nfs_fast.sh en cada nodo
  ↓
image_pipeline en cada nodo
  ↓
/shared/tc3003/results
  ↓
900 BMP finales
```

### 17.8 Retorno de métricas a la GUI

```text
image_pipeline imprime stdout
  ↓
subprocess lee línea por línea
  ↓
program_line
  ↓
parse_program_line()
  ↓
RunMetrics
  ↓
pestaña Métricas
```

Patrones que la GUI interpreta:

```text
Procesada [N]
Threads OpenMP:
Kernel blur:
Modo:
Pixeles unicos de entrada:
Archivos generados:
Pixeles generados/procesados:
Bytes generados/procesados:
Tiempo total:
Pixeles/segundo:
Bytes/segundo:
```

---

## 18. Relación entre stdout del backend y GUI

El backend imprime información como:

```text
Procesada [1]: imagen.bmp
Procesada [2]: imagen.bmp
...
=== METRICAS ===
Threads OpenMP: 8
Kernel blur: 55
Modo: gray,mirror_h_color,mirror_v_color,mirror_h_gray,mirror_v_gray,blur_color
Pixeles unicos de entrada: 1332292576
Archivos generados: 300
Pixeles generados/procesados: 7.993755e+09
Bytes generados/procesados: 2.398127e+10
Tiempo total: 135.686886 s
Pixeles/segundo: 5.891325e+07
Bytes/segundo: 1.767398e+08
```

La GUI hace dos cosas con esa salida:

1. La imprime en la pestaña **Consola**.
2. La analiza con expresiones regulares para llenar la pestaña **Métricas**.

Ejemplo:

```text
Archivos generados: 300
```

se convierte en:

```text
metric_vars["generated_files"] = "300"
```

y se muestra visualmente en la tarjeta correspondiente.

---

## 19. Runbook de ejecución desde la GUI

### 19.1 Requisitos previos

En cada computadora:

```bash
sudo apt update
sudo apt install -y build-essential gcc make openssh-server openmpi-bin libopenmpi-dev rsync python3 python3-tk nfs-common htop
```

En `master`:

```bash
sudo apt install -y nfs-kernel-server
```

### 19.2 Verificar NFS

Desde cualquier nodo:

```bash
find /shared/tc3003/images -maxdepth 1 -type f -iname "*.bmp" | wc -l
du -sh /shared/tc3003/images
```

Resultado esperado:

```text
150
11G
```

### 19.3 Compilar backend en los tres nodos

Desde `master`:

```bash
for h in master node1 node2; do
  echo "=== $h ==="
  ssh "$h" 'cd /opt/tc3003/Evaluacion-Final/image_processor && make clean && make'
done
```

### 19.4 Abrir GUI

En `master`:

```bash
cd /opt/tc3003/Evaluacion-Final
python3 main.py
```

### 19.5 Ejecutar modo granja desde GUI

Orden recomendado:

```text
1. Abrir pestaña Cluster
2. Presionar Validar NFS
3. Presionar Generar asignación
4. Opcional: Presionar Precalentar caché
5. Presionar Ejecutar granja
6. Esperar a que termine la consola
7. Presionar Verificar resultados
```

Resultado esperado:

```text
originales: 150
asignadas master: 50
asignadas node1: 50
asignadas node2: 50
resultados finales: 900
```

---

## 20. Verificación manual equivalente

Si se desea ejecutar sin GUI:

```bash
cd /opt/tc3003/Evaluacion-Final

rm -rf /shared/tc3003/results /shared/tc3003/logs
mkdir -p /shared/tc3003/results /shared/tc3003/logs

python3 assign_balanced_50.py

THREADS=8 KERNEL=55 mpirun --hostfile /opt/tc3003/hosts.openmpi -np 3 \
  -x THREADS -x KERNEL \
  bash -lc '/opt/tc3003/Evaluacion-Final/cluster_worker_nfs_fast.sh'
```

Verificación:

```bash
mpirun --hostfile /opt/tc3003/hosts.openmpi -np 3 bash -lc '
HOST="$(hostname -s)"
echo "=== $HOST ==="
echo -n "imagenes originales: "
find /shared/tc3003/images -maxdepth 1 -type f -iname "*.bmp" | wc -l
echo -n "asignadas master: "
find -L /shared/tc3003/assignments/master -maxdepth 1 -type f -iname "*.bmp" | wc -l
echo -n "asignadas node1: "
find -L /shared/tc3003/assignments/node1 -maxdepth 1 -type f -iname "*.bmp" | wc -l
echo -n "asignadas node2: "
find -L /shared/tc3003/assignments/node2 -maxdepth 1 -type f -iname "*.bmp" | wc -l
echo -n "resultados finales: "
find /shared/tc3003/results -maxdepth 1 -type f -iname "*.bmp" | wc -l
'
```

---

## 21. Resultado esperado final

Al terminar una ejecución correcta:

```text
/shared/tc3003/images
  contiene 150 imágenes originales

/shared/tc3003/assignments/master
  contiene 50 symlinks

/shared/tc3003/assignments/node1
  contiene 50 symlinks

/shared/tc3003/assignments/node2
  contiene 50 symlinks

/shared/tc3003/results
  contiene 900 imágenes procesadas

/shared/tc3003/logs
  contiene evidencia de ejecución
```

---

## 22. Resumen final de integración

La integración completa queda así:

```text
GUI
  configura y ejecuta

Python
  valida, construye comandos y lanza procesos

assign_balanced_50.py
  reparte imágenes con symlinks

OpenMPI
  lanza un proceso por computadora

cluster_worker_nfs_fast.sh
  selecciona entrada por nodo

image_pipeline
  ejecuta backend C

image_transform.c
  transforma píxeles con OpenMP

NFS
  comparte entrada, asignaciones, logs y resultados

/shared/tc3003/results
  contiene los 900 BMP finales
```

Este diseño permite que la interfaz gráfica funcione como panel de control de todo el sistema, mientras que el procesamiento intensivo se mantiene en C/OpenMP y la ejecución distribuida se coordina con OpenMPI y NFS.