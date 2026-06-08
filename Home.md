# Granja distribuida de procesamiento de imágenes BMP con OpenMP y OpenMPI

**Autor:** Humberto Perez Galindo  
**Repositorio:** [Evaluacion-Final](https://github.com/HumbertoPG/Evaluacion-Final)  
**Materia:** Implementación de redes de área amplia y servicios distribuidos  
**Proyecto:** Evaluación final TC3003  

---

## Introducción y contexto

El procesamiento de imágenes digitales de gran formato es una tarea computacionalmente costosa porque cada archivo contiene millones de píxeles. En este proyecto se trabajó con imágenes BMP de 24 bits, todas con resolución mayor a **3000 × 3000 píxeles**. Esto implica que cada imagen contiene más de:

```text
3000 × 3000 = 9,000,000 píxeles = 9.00 × 10^6 píxeles
```

Como cada píxel BMP de 24 bits utiliza tres canales de color, B, G y R, cada transformación debe recorrer grandes bloques de memoria. Además, algunas operaciones como el desenfoque requieren consultar píxeles vecinos mediante un kernel. Por lo tanto, el costo de procesamiento crece con el tamaño de la imagen y con la cantidad de transformaciones solicitadas.

Para reducir el tiempo total de ejecución, el proyecto implementa una solución híbrida:

1. **OpenMP** para paralelizar el procesamiento dentro de cada computadora.
2. **OpenMPI** para lanzar trabajo en tres computadoras conectadas en red local.
3. **SSH** para ejecutar remotamente el worker en cada nodo.
4. **rsync** para sincronizar código y, si se requiere, recolectar resultados o logs.

La granja final utiliza tres equipos. Cada computadora procesa localmente 50 imágenes, evitando copiar las 150 imágenes completas a cada nodo. Esta decisión se tomó porque durante las pruebas un nodo se quedaba sin espacio al intentar guardar el lote completo. Por ello, la computadora maestra conserva el conjunto completo en `images_all`, mientras que cada nodo conserva únicamente sus 50 imágenes asignadas en `images`.

---

## Descripción del proyecto

**Granja distribuida de procesamiento de imágenes BMP con OpenMP y OpenMPI** es una aplicación para procesar imágenes BMP de 24 bits mediante un backend en C y una interfaz gráfica en Python/Tkinter.

El sistema está dividido en dos formas de uso:

- **Modo local con GUI:** el usuario selecciona una carpeta de entrada, una carpeta de salida, número de imágenes, kernel, threads y parámetros de costo.
- **Modo distribuido con OpenMPI:** la computadora `master` lanza un proceso por equipo. Cada proceso ejecuta el backend C/OpenMP sobre las 50 imágenes locales asignadas al nodo.

El backend genera seis salidas por imagen:

1. Escala de grises.
2. Espejo horizontal a color.
3. Espejo vertical a color.
4. Espejo horizontal en escala de grises.
5. Espejo vertical en escala de grises.
6. Desenfoque a color con kernel impar entre 55 y 155.

---

## Objetivo

El objetivo es demostrar el poder de procesamiento de una granja de tres computadoras conectadas en red local para procesar imágenes BMP de gran formato. El sistema debe repartir la carga entre los equipos, usar OpenMP dentro de cada computadora, generar archivos de salida con nombres identificables, calcular métricas en notación científica y comparar el costo anual de operación contra un servicio de AWS.

---

## Estructura del proyecto

La estructura principal del repositorio es:

```text
Evaluacion-Final/
├── README.md
├── main.py                         # Interfaz gráfica en Python/Tkinter
├── assets/
│   └── tec-logo.png                 # Logo usado por la GUI
├── image_processor/
│   ├── Makefile                     # Compilación del backend C
│   ├── main.c                       # CLI, argumentos, métricas y control general
│   ├── bmp_image.c                  # Lectura/escritura BMP 24 bits
│   ├── bmp_image.h
│   ├── image_transform.c            # Transformaciones con OpenMP
│   ├── image_transform.h
│   └── image_pipeline               # Ejecutable generado localmente
├── images/                          # 50 imágenes locales por nodo
├── images_all/                      # 150 imágenes originales, solo en master
├── cluster_worker.sh                # Worker ejecutado por OpenMPI en cada nodo
├── cluster_output/                  # Salidas locales por nodo
├── cluster_logs/                    # Logs recolectados en master
├── cluster_results/                 # Resultados consolidados, opcional
└── output_gui/                      # Salidas de prueba desde la GUI
```

La ruta final usada en la granja fue:

```text
/opt/tc3003/Evaluacion-Final
```

El archivo de hosts MPI usado por la computadora maestra fue:

```text
/opt/tc3003/hosts.openmpi
```

---

## Stack tecnológico

| Capa | Tecnología | Propósito |
|---|---|---|
| Backend | C | Procesamiento de BMP de 24 bits |
| Paralelización local | OpenMP | Paralelizar recorridos de píxeles dentro de cada máquina |
| Distribución | OpenMPI | Lanzar un proceso por computadora |
| Ejecución remota | SSH | Permitir que `master` ejecute comandos en los nodos |
| Sincronización | rsync | Copiar código, logs o resultados entre máquinas |
| Interfaz gráfica | Python 3 + Tkinter | Configuración visual, progreso, ETA, métricas y costos |
| Compilación | GCC + Make | Construcción del ejecutable `image_pipeline` |

---

## Requisitos del sistema

En cada computadora se requiere:

```bash
sudo apt update
sudo apt install -y build-essential gcc make openssh-server openmpi-bin libopenmpi-dev rsync python3 python3-tk
```

También se requiere SSH sin contraseña desde `master` hacia `master`, `node1` y `node2`.

---

## Transformaciones implementadas

| Transformación | Sufijo generado | Descripción |
|---|---|---|
| Escala de grises | `_gray.bmp` | Convierte cada píxel RGB a luminancia gris |
| Espejo horizontal color | `_mirror_h_color.bmp` | Refleja la imagen de izquierda a derecha conservando color |
| Espejo vertical color | `_mirror_v_color.bmp` | Refleja la imagen de arriba hacia abajo conservando color |
| Espejo horizontal gris | `_mirror_h_gray.bmp` | Refleja horizontalmente y convierte a escala de grises |
| Espejo vertical gris | `_mirror_v_gray.bmp` | Refleja verticalmente y convierte a escala de grises |
| Desenfoque color | `_blur_k55.bmp`, `_blur_k57.bmp`, etc. | Aplica box blur a color con kernel impar |

La fórmula de escala de grises usada en el backend es:

```text
gray = 0.21 × R + 0.72 × G + 0.07 × B
```

El desenfoque usa un algoritmo de tipo **box blur** en dos pasadas:

1. Pasada horizontal.
2. Pasada vertical.

Esta implementación reduce el costo respecto a aplicar directamente una matriz completa `k × k`.

---

## Backend C con OpenMP

El backend principal es:

```text
image_processor/image_pipeline
```

Se genera compilando desde:

```bash
cd /opt/tc3003/Evaluacion-Final/image_processor
make clean
make
```

El backend acepta argumentos por terminal:

```bash
./image_processor/image_pipeline \
  --input ./images \
  --output ./output_gui \
  --kernel 55 \
  --threads 8 \
  --max-images 600
```

También permite seleccionar transformaciones específicas:

```bash
./image_processor/image_pipeline \
  --input ./images \
  --output ./output_gui \
  --kernel 55 \
  --threads 8 \
  --max-images 50 \
  --transforms gray,mirror_h_color,mirror_v_color,mirror_h_gray,mirror_v_gray,blur_color
```

Internamente, `main.c` configura el número de threads mediante:

```c
omp_set_num_threads(cfg.threads);
```

Las transformaciones usan directivas OpenMP como:

```c
#pragma omp parallel for schedule(static)
```

Estas directivas aparecen en los recorridos de píxeles de escala de grises, espejos y desenfoque. Así, cada computadora aprovecha varios núcleos locales mientras procesa sus imágenes asignadas.

---

## Interfaz gráfica en Python/Tkinter

La GUI se ejecuta desde la raíz del repositorio:

```bash
cd /opt/tc3003/Evaluacion-Final
python3 main.py
```

La interfaz permite:

- Seleccionar carpeta de entrada.
- Seleccionar carpeta de salida.
- Elegir hasta 600 imágenes.
- Configurar número de threads OpenMP.
- Configurar kernel de desenfoque entre 55 y 155.
- Seleccionar transformaciones.
- Mostrar progreso y ETA.
- Mostrar métricas de píxeles/segundo y bytes/segundo.
- Mostrar comparación de costos locales contra AWS.
- Mostrar un submenú con el autor del proyecto.

La GUI compila automáticamente el backend con `make` antes de procesar si está activada la opción de compilación automática. En el modo distribuido usado para la demostración final, la ejecución se realiza desde terminal con OpenMPI y el script `cluster_worker.sh`.

---

## Flujo de datos completo

```text
Usuario
  │
  ├── Modo local: configura la GUI en Python/Tkinter
  │       │
  │       └── GUI ejecuta image_processor/image_pipeline
  │
  └── Modo distribuido: ejecuta mpirun desde master
          │
          ├── OpenMPI lanza un proceso en master
          ├── OpenMPI lanza un proceso en node1
          └── OpenMPI lanza un proceso en node2
                  │
                  └── Cada nodo ejecuta cluster_worker.sh
                          │
                          └── Cada worker llama image_pipeline con OpenMP
```

En el modo distribuido, OpenMPI no reparte imágenes dentro del binario. La distribución se realizó previamente mediante carpetas locales:

```text
master/images -> A1.bmp ... A50.bmp
node1/images  -> B1.bmp ... B50.bmp
node2/images  -> C1.bmp ... C50.bmp
```

Cada equipo procesa sus propias imágenes y genera resultados en:

```text
/opt/tc3003/Evaluacion-Final/cluster_output
```

---

## Configuración del clúster

### Topología final

| Equipo | Hostname | Usuario SSH | IP | Rol | Imágenes |
|---|---|---|---|---|---|
| Maestra | `master` | `humbertopg` | `192.168.100.35` | Lanza OpenMPI y también procesa | `A1.bmp` a `A50.bmp` |
| Nodo Intel | `node1` | `martin` | `192.168.100.21` | Worker | `B1.bmp` a `B50.bmp` |
| VM Ubuntu Mac/UTM | `node2` / `VM-Ubuntu-MacOs` | `humbertopg` | `192.168.100.81` | Worker | `C1.bmp` a `C50.bmp` |

El archivo `/etc/hosts` en las máquinas contiene:

```text
192.168.100.35 master
192.168.100.21 node1
192.168.100.81 node2
```

El archivo `/opt/tc3003/hosts.openmpi` contiene:

```text
master slots=1
node1 slots=1
node2 slots=1
```

Se usa `slots=1` porque se lanza un proceso MPI por computadora, y dentro de cada proceso se usan varios threads OpenMP.

---

## Configuración de SSH

En `master`, el archivo `~/.ssh/config` permite entrar a los nodos con alias:

```sshconfig
Host master
    HostName 192.168.100.35
    User humbertopg

Host node1
    HostName 192.168.100.21
    User martin

Host node2
    HostName 192.168.100.81
    User humbertopg
```

Pruebas:

```bash
ssh master hostname
ssh node1 hostname
ssh node2 hostname
```

Si estos comandos no piden contraseña, OpenMPI puede lanzar procesos remotamente.

---

## Distribución de imágenes

El conjunto completo de 150 imágenes se conserva en `master`:

```text
/opt/tc3003/Evaluacion-Final/images_all
```

Cada equipo tiene localmente solo 50 imágenes:

```text
master:/opt/tc3003/Evaluacion-Final/images -> A1.bmp ... A50.bmp
node1:/opt/tc3003/Evaluacion-Final/images  -> B1.bmp ... B50.bmp
node2:/opt/tc3003/Evaluacion-Final/images  -> C1.bmp ... C50.bmp
```

Esta estrategia evita llenar el disco de los nodos copiando las 150 imágenes completas en cada computadora. Además, reduce la necesidad de transferir archivos grandes por red antes de cada ejecución.

---

## Verificación de la asignación de imágenes

Antes de procesar, se valida que cada nodo tenga exactamente 50 imágenes y que los prefijos correspondan al nodo correcto:

```bash
mpirun --hostfile /opt/tc3003/hosts.openmpi -np 3 bash -lc '
ROOT=/opt/tc3003/Evaluacion-Final
HOST="$(hostname -s)"
RANK="${OMPI_COMM_WORLD_RANK}"
COUNT="$(find "$ROOT/images" -maxdepth 1 -type f -iname "*.bmp" | wc -l)"
A="$(find "$ROOT/images" -maxdepth 1 -type f -iname "A*.bmp" | wc -l)"
B="$(find "$ROOT/images" -maxdepth 1 -type f -iname "B*.bmp" | wc -l)"
C="$(find "$ROOT/images" -maxdepth 1 -type f -iname "C*.bmp" | wc -l)"
echo "$HOST rank=$RANK total=$COUNT A=$A B=$B C=$C"
'
```

Salida obtenida:

```text
VM-Ubuntu-MacOs rank=2 total=50 A=0 B=0 C=50
master rank=0 total=50 A=50 B=0 C=0
node1 rank=1 total=50 A=0 B=50 C=0
```

Esto confirma que OpenMPI ejecuta comandos en las tres máquinas y que cada nodo tiene su lote correcto.

---

## Ejecución distribuida

La ejecución final usada para validar la granja fue:

```bash
THREADS=8 KERNEL=55 mpirun --hostfile /opt/tc3003/hosts.openmpi -np 3 \
  -x THREADS -x KERNEL \
  bash -lc '/opt/tc3003/Evaluacion-Final/cluster_worker.sh'
```

Cada nodo imprime su información de ejecución:

```text
NODE=master
RANK=0
SIZE=3
EXPECTED_PREFIX=A
THREADS=8
KERNEL=55
INPUT=/opt/tc3003/Evaluacion-Final/images
OUTPUT=/opt/tc3003/Evaluacion-Final/cluster_output
ASSIGNED_IMAGES=50
```

El mismo patrón aparece para `node1` y `VM-Ubuntu-MacOs`, cambiando el prefijo esperado a `B` y `C`.

---

## Resultados generados

Cada nodo procesa 50 imágenes y genera 6 transformaciones por imagen:

```text
50 imágenes × 6 transformaciones = 300 archivos por nodo
300 archivos × 3 nodos = 900 archivos totales
```

Los archivos de salida conservan el nombre original y agregan un sufijo:

```text
A1_gray.bmp
A1_mirror_h_color.bmp
A1_mirror_v_color.bmp
A1_mirror_h_gray.bmp
A1_mirror_v_gray.bmp
A1_blur_k55.bmp
```

El backend no genera archivos `*_original.bmp`, porque los originales ya se conservan en `images_all` en `master` y en la carpeta `images` de cada nodo.

---

## Recolección de resultados

Recolectar resultados significa copiar las salidas de los nodos remotos a `master`. En esta arquitectura, por red solo viajarían los resultados de `node1` y `node2`:

```text
node1 -> master: 300 imágenes
node2 -> master: 300 imágenes
master -> master: 300 imágenes locales
```

Por lo tanto, recolectar todo implica transferir 600 imágenes procesadas por red. Para demostrar funcionamiento no es obligatorio copiar todas las imágenes; basta con mostrar ejecución, conteos remotos y métricas. Para evidencia final se puede copiar únicamente logs o una muestra de resultados.

Conteo remoto sin copiar imágenes:

```bash
for h in master node1 node2; do
  echo "=== $h ==="
  ssh "$h" 'find /opt/tc3003/Evaluacion-Final/cluster_output -type f -iname "*.bmp" | wc -l'
done
```

Salida esperada:

```text
master: 300
node1: 300
node2: 300
```

---

## Métricas experimentales

La ejecución distribuida final generó las siguientes métricas:

| Nodo | Archivos generados | Píxeles procesados | Bytes procesados | Tiempo |
|---|---:|---:|---:|---:|
| `node1` | 300 | `7.108366e+09` | `2.132510e+10` | `33.849573 s` |
| `node2` / `VM-Ubuntu-MacOs` | 300 | `7.917912e+09` | `2.375373e+10` | `38.310420 s` |
| `master` | 300 | `7.993755e+09` | `2.398127e+10` | `135.686886 s` |

Totales del sistema:

| Métrica | Valor |
|---|---:|
| Archivos generados totales | `900` |
| Píxeles procesados totales | `2.302003e+10` |
| Bytes procesados totales | `6.906010e+10` |
| Tiempo distribuido usado | `135.686886 s` |
| Píxeles/segundo del sistema | `1.696555e+08` |
| Bytes/segundo del sistema | `5.089667e+08` |

El tiempo distribuido usado es el tiempo del nodo más lento, no la suma de los tiempos individuales. Esto se debe a que los tres nodos trabajan al mismo tiempo; el sistema termina cuando termina el último nodo.

---

## Análisis de rendimiento

La ejecución confirma que la granja funciona como un sistema distribuido: tres equipos trabajan en paralelo sobre subconjuntos diferentes de imágenes. `node1` y `node2` terminaron antes que `master`, mientras que `master` fue el nodo más lento con `135.686886 s`.

El desbalance puede deberse a varios factores:

- Diferencias de CPU entre equipos.
- Diferencias entre arquitectura física y VM.
- Carga del sistema operativo durante la prueba.
- Velocidad de disco local.
- Temperatura o limitaciones de energía del equipo.
- Costo de lectura y escritura de imágenes grandes.

Aun así, el sistema completo procesó `2.302003e+10` píxeles y generó 900 archivos BMP en una sola ejecución distribuida.

---

## Comparación de costos: granja local vs AWS

La práctica pide comparar el costo de operación anual del sistema distribuido ejecutando el programa 8 horas diarias, de lunes a viernes.

### Supuestos de operación

| Concepto | Valor |
|---|---:|
| Horas por día | 8 |
| Días por semana | 5 |
| Semanas por año | 52 |
| Horas anuales | 2,080 h |
| Número de equipos | 3 |
| Tarifa eléctrica estimada | `$3.50 MXN/kWh` |
| Potencia estimada total | `0.575 kW` |
| Tipo de cambio usado | `$17.4755 MXN/USD` |

La potencia total estimada se modeló así:

| Equipo de referencia | Potencia usada para cálculo |
|---|---:|
| Lenovo ThinkStation P3 Tiny | 160 W |
| Lanix Titan Mini | 65 W |
| Computadora gamer / workstation de escritorio | 350 W |
| **Total** | **575 W = 0.575 kW** |

La potencia no representa necesariamente el consumo máximo de las fuentes de poder; se usa como estimación de carga durante procesamiento sostenido. El consumo real puede variar por CPU, GPU, almacenamiento, ventilación, sistema operativo y carga de trabajo.

### Hardware local de referencia

Para actualizar el presupuesto se tomaron precios de equipos actuales en México que representan tres perfiles similares a los usados como referencia en la práctica: estación compacta Lenovo, mini PC Lanix y computadora de escritorio tipo gamer/workstation.

| Equipo | Precio usado |
|---|---:|
| Lenovo ThinkStation P3 Tiny | `$38,235 MXN` |
| Lanix Titan Mini i5-13600H, 8GB RAM, 512GB SSD | `$12,939 MXN` |
| Computadora gamer/workstation DDTech con RTX 5060, Ryzen 7, 16GB RAM, 1TB SSD | `$21,999 MXN` |
| **Total hardware** | **`$73,173 MXN`** |

### Costo eléctrico anual

```text
Potencia total = 0.575 kW
Horas anuales = 2,080 h
Consumo anual = 0.575 × 2,080 = 1,196 kWh
Costo eléctrico = 1,196 × $3.50 = $4,186.00 MXN/año
```

### Mano de obra

Se considera una persona responsable de configurar, mantener, monitorear y documentar el sistema. Para estimar ese costo se usa un salario promedio mensual de ingeniería en sistemas en México:

```text
Sueldo mensual = $13,287 MXN
Sueldo anual = $13,287 × 12 = $159,444 MXN/año
```

### Costo anual local

| Concepto | Cálculo | Costo |
|---|---:|---:|
| Hardware inicial | Suma de equipos | `$73,173.00 MXN` |
| Electricidad | 1,196 kWh × $3.50 | `$4,186.00 MXN` |
| Mano de obra | $13,287 × 12 | `$159,444.00 MXN` |
| **Total local año 1** | Hardware + electricidad + mano de obra | **`$236,803.00 MXN`** |

Si el equipo ya existe y no se compra hardware nuevo, el costo marginal anual de operar localmente baja a:

```text
Electricidad + mano de obra = $4,186.00 + $159,444.00 = $163,630.00 MXN/año
```

Si además la mano de obra no se carga al proyecto porque el laboratorio ya cuenta con personal, el costo marginal directo sería principalmente la electricidad:

```text
$4,186.00 MXN/año
```

### Costo anual estimado en AWS

Para AWS se tomó como referencia una instancia compute-optimized:

```text
EC2 c7i.4xlarge
16 vCPU
32 GiB RAM
Precio On-Demand: $0.714 USD/h
```

Se comparan tres instancias, una por cada computadora local:

```text
3 instancias × 2,080 h/año × $0.714 USD/h = $4,455.36 USD/año
```

Con tipo de cambio de `$17.4755 MXN/USD`:

```text
$4,455.36 USD × $17.4755 = $77,859.64 MXN/año
```

Este valor solo considera cómputo EC2 On-Demand. No incluye almacenamiento EBS adicional, transferencia de datos, snapshots, monitoreo avanzado ni impuestos.

### Comparación final

| Escenario | Incluye | Costo anual estimado |
|---|---|---:|
| Granja local, año 1 | Hardware + electricidad + mano de obra | `$236,803.00 MXN` |
| Granja local, si ya existe hardware | Electricidad + mano de obra | `$163,630.00 MXN` |
| Granja local, costo marginal directo | Electricidad | `$4,186.00 MXN` |
| AWS EC2 | 3 × c7i.4xlarge On-Demand, cómputo | `$77,859.64 MXN` |

### Proyección para años posteriores

Para años posteriores ya no se considera nuevamente la compra del hardware. Se agrega un mantenimiento preventivo estimado del 10% anual sobre el costo de hardware.

```text
Mantenimiento = $73,173 × 10% = $7,317.30 MXN/año
```

| Concepto | Año 1 | Años posteriores |
|---|---:|---:|
| Hardware | `$73,173.00` | `$0.00` |
| Electricidad | `$4,186.00` | `$4,186.00` |
| Mano de obra | `$159,444.00` | `$159,444.00` |
| Mantenimiento | `$0.00` | `$7,317.30` |
| **Total** | **`$236,803.00`** | **`$170,947.30`** |

### Interpretación

AWS tiene un costo directo menor que comprar y mantener hardware nuevo durante el primer año si se incluye mano de obra. Además, AWS evita la inversión inicial y permite escalar por demanda.

Sin embargo, la granja local tiene ventajas importantes:

- Los datos permanecen dentro de la red local.
- No depende de conexión a servicios externos para procesar.
- Si ya se tienen los equipos, el costo marginal directo puede ser muy bajo.
- El hardware puede reutilizarse en cursos, pruebas o proyectos posteriores.
- Se tiene control directo sobre configuración, red, almacenamiento y ejecución.

Por ello, AWS conviene cuando se busca elasticidad inmediata y pago por uso. La granja local conviene cuando se prioriza reutilizar infraestructura, mantener datos localmente y operar con recursos propios.

---

## Evidencia de funcionamiento

### Video demostrativo

Pendiente:

```text
<insertar enlace de video demostrativo>
```

### Presentación

Pendiente:

```text
<insertar enlace de presentación>
```

### Capturas recomendadas para esta wiki

Subir estas imágenes a la carpeta `images/` de la wiki:

```text
images/01_mpi_hostname.png
images/02_distribucion_abc.png
images/03_ejecucion_distribuida.png
images/04_metricas_distribuidas.png
images/05_gui_principal.png
images/06_gui_metricas.png
images/07_gui_costos.png
images/08_htop_master.png
images/09_htop_node1.png
images/10_htop_node2.png
```

Comandos para capturas:

```bash
mpirun --hostfile /opt/tc3003/hosts.openmpi -np 3 hostname
```

```bash
mpirun --hostfile /opt/tc3003/hosts.openmpi -np 3 bash -lc '
ROOT=/opt/tc3003/Evaluacion-Final
HOST="$(hostname -s)"
RANK="${OMPI_COMM_WORLD_RANK}"
COUNT="$(find "$ROOT/images" -maxdepth 1 -type f -iname "*.bmp" | wc -l)"
A="$(find "$ROOT/images" -maxdepth 1 -type f -iname "A*.bmp" | wc -l)"
B="$(find "$ROOT/images" -maxdepth 1 -type f -iname "B*.bmp" | wc -l)"
C="$(find "$ROOT/images" -maxdepth 1 -type f -iname "C*.bmp" | wc -l)"
echo "$HOST rank=$RANK total=$COUNT A=$A B=$B C=$C"
'
```

```bash
THREADS=8 KERNEL=55 mpirun --hostfile /opt/tc3003/hosts.openmpi -np 3 \
  -x THREADS -x KERNEL \
  bash -lc '/opt/tc3003/Evaluacion-Final/cluster_worker.sh'
```

```bash
for h in master node1 node2; do
  echo "=== $h ==="
  ssh "$h" 'find /opt/tc3003/Evaluacion-Final/cluster_output -type f -iname "*.bmp" | wc -l'
done
```

---

## Problemas encontrados y soluciones

| Problema | Causa | Solución |
|---|---|---|
| Un nodo se quedaba sin espacio al copiar las 150 imágenes | Las imágenes BMP eran grandes y la carpeta completa ocupaba demasiado espacio local | Se dejó el respaldo completo en `master/images_all` y cada nodo conserva solo 50 imágenes en `images` |
| El proyecto tuvo que moverse a `/opt` | La ruta en `home` no era la más conveniente para la estructura final de ejecución | Se estandarizó la ruta `/opt/tc3003/Evaluacion-Final` en las tres computadoras |
| Diferencias de arquitectura entre máquinas | El ejecutable compilado en una arquitectura puede no servir en otra | Cada equipo compila localmente `image_processor/image_pipeline` con `make clean && make` |
| Recolectar todas las salidas implica transferir muchas imágenes por red | `node1` y `node2` generan 300 BMP cada uno | Para demo se validan conteos y logs remotamente; la recolección completa se deja como evidencia opcional |
| SSH puede pedir contraseña y romper la ejecución MPI | OpenMPI necesita entrar automáticamente a los nodos | Se configuró `~/.ssh/config` y `ssh-copy-id` desde `master` hacia cada nodo |
| Desbalance de tiempos entre nodos | Los equipos no tienen exactamente el mismo rendimiento | Las métricas distribuidas usan el tiempo del nodo más lento como tiempo real del sistema |

---

## Conclusiones

El proyecto logró transformar un procesador local de imágenes BMP en una granja distribuida funcional de tres computadoras. El backend en C usa OpenMP para paralelizar recorridos de píxeles dentro de cada equipo, mientras que OpenMPI permite lanzar un proceso por computadora desde `master`.

La distribución final por prefijos `A`, `B` y `C` resolvió el problema de espacio en los nodos, ya que cada equipo almacena únicamente las 50 imágenes que debe procesar. Esto también simplifica la ejecución: cada worker lee directamente su carpeta local `images` y escribe resultados en `cluster_output`.

La ejecución final produjo 900 archivos BMP, correspondientes a 150 imágenes de entrada y 6 transformaciones por imagen. Las métricas obtenidas se expresaron en notación científica, alcanzando `1.696555e+08` píxeles por segundo y `5.089667e+08` bytes por segundo considerando el tiempo distribuido del nodo más lento.

La comparación de costos muestra que AWS puede ser más conveniente cuando se incluye compra de hardware nuevo y mano de obra. Sin embargo, la granja local es atractiva cuando los equipos ya existen, cuando se desea mantener los datos dentro de la red local o cuando se busca reutilizar infraestructura académica o empresarial.

---

## Referencias

- Tecnológico de Monterrey. **Evaluación final — Implementación de redes de área amplia y servicios distribuidos**, junio 2026.
- Tanenbaum, A. S., & Van Steen, M. **Sistemas distribuidos: principios y paradigmas**. Pearson.
- Chapman, B., Jost, G., & Van der Pas, R. **Using OpenMP: Portable Shared Memory Parallel Programming**. MIT Press.
- Stallings, W. **Computer Organization and Architecture**. Macmillan.
- Rabiner, L. R., & Gold, B. **Theory and Application of Digital Signal Processing**. Prentice-Hall.
- AWS. **Amazon EC2 On-Demand Pricing**. https://aws.amazon.com/ec2/pricing/on-demand/
- Vantage. **AWS EC2 c7i.4xlarge pricing and specs**. https://instances.vantage.sh/aws/ec2/c7i.4xlarge
- CFE. **Tarifa PDBT — Pequeña demanda baja tensión**. https://app.cfe.mx/aplicaciones/ccfe/tarifas/tarifascrenegocio/tarifas/pequenademandabt.aspx
- Indeed México. **Sueldo de Ingeniero/a en sistemas en México**. https://mx.indeed.com/career/ingeniero-en-sistemas/salaries
- Cyberpuerta. **Mini PC Lanix Titan Mini**. https://www.cyberpuerta.mx/Mini-PC-s-Lanix/
- Amazon México. **Lenovo ThinkStation P3 Tiny**. https://www.amazon.com.mx/
- DDTech. **Computadoras gamer/workstation**. https://ddtech.mx/productos/computadoras
- Banxico / DOF. **Tipo de cambio FIX / Dólar DOF**.