# Granja distribuida de procesamiento de imágenes BMP con OpenMP, OpenMPI y NFS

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
3. **NFS** para compartir las imágenes originales, la asignación de carga y los resultados finales entre todos los nodos.
4. **SSH** para permitir que `master` ejecute procesos remotamente en los nodos.
5. **Symlinks** para crear subconjuntos de 50 imágenes por nodo sin copiar físicamente los archivos BMP.

La granja final utiliza tres equipos. Las **150 imágenes originales**, con peso aproximado de **11 GB**, se almacenan físicamente en `master` dentro de una carpeta NFS. Los nodos `node1` y `node2` montan esa carpeta en la misma ruta:

```text
/shared/tc3003
```

De esta forma, los tres equipos pueden ver las mismas imágenes originales, las mismas asignaciones y los mismos resultados finales sin replicar manualmente una carpeta completa de resultados en cada computadora.

---

## Descripción del proyecto

**Granja distribuida de procesamiento de imágenes BMP con OpenMP, OpenMPI y NFS** es una aplicación para procesar imágenes BMP de 24 bits mediante un backend en C y una interfaz gráfica en Python/Tkinter.

El sistema tiene dos formas de uso:

- **Modo local con GUI:** el usuario selecciona carpeta de entrada, carpeta de salida, número de imágenes, kernel, threads y parámetros de costo.
- **Modo distribuido optimizado con OpenMPI + NFS:** `master` genera una asignación balanceada de 50 imágenes por nodo, representada con enlaces simbólicos dentro de `/shared/tc3003/assignments`. Después, `master` lanza un proceso por computadora con OpenMPI. Cada proceso ejecuta el backend C/OpenMP sobre su carpeta asignada y escribe directamente los resultados en `/shared/tc3003/results`.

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

## Equipos utilizados

La granja se ejecutó con tres equipos heterogéneos:

| Nodo | Equipo físico | Procesador / plataforma | Hostname | Usuario SSH | Rol |
|---|---|---|---|---|---|
| Nodo maestro | Dell G7 7790 | Intel Core i5 de 9ª generación | `master` | `humbertopg` | Lanza OpenMPI, exporta NFS y procesa |
| Nodo 1 | Dell Inspiron 15 3535 | AMD Ryzen | `node1` | `humbertopg` | Worker |
| Nodo 2 | MacBook Pro M2 Pro | Apple Silicon M2 Pro con Ubuntu en VM | `node2` / `VM-Ubuntu-MacOs` | `humbertopg` | Worker |

La versión optimizada ya no depende de que una computadora procese necesariamente las imágenes con prefijo `A`, `B` o `C`. En su lugar, `master` genera una asignación balanceada por tamaño de archivo:

```text
/shared/tc3003/assignments/master -> 50 symlinks
/shared/tc3003/assignments/node1  -> 50 symlinks
/shared/tc3003/assignments/node2  -> 50 symlinks
```

Cada nodo procesa 50 imágenes y genera 300 resultados. En total:

```text
50 imágenes × 6 transformaciones = 300 resultados por nodo
300 resultados × 3 nodos = 900 resultados finales
```

---

## Estructura local del proyecto

El código y el ejecutable se conservan localmente en cada equipo:

```text
/opt/tc3003/Evaluacion-Final
```

La estructura principal es:

```text
Evaluacion-Final/
├── README.md
├── main.py                         # Interfaz gráfica en Python/Tkinter
├── assets/                         # Recursos visuales
├── image_processor/
│   ├── Makefile                     # Compilación del backend C
│   ├── main.c                       # CLI, argumentos, métricas y control general
│   ├── bmp_image.c                  # Lectura/escritura BMP 24 bits
│   ├── bmp_image.h
│   ├── image_transform.c            # Transformaciones con OpenMP
│   ├── image_transform.h
│   └── image_pipeline               # Ejecutable generado localmente
├── assign_balanced_50.py            # Genera asignación balanceada por tamaño
├── cluster_worker_nfs_fast.sh       # Worker distribuido optimizado con NFS
├── logs/                            # Logs locales del nodo
└── output_gui/                      # Salidas de prueba desde la GUI
```

Aunque el código está en `/opt`, las imágenes, asignaciones y resultados compartidos viven en NFS.

---

## Estructura NFS

En `master`, la carpeta física real es:

```text
/srv/tc3003_nfs
```

En los tres equipos, la ruta común visible es:

```text
/shared/tc3003
```

La estructura compartida queda así:

```text
/shared/tc3003/
├── images/          # 150 imágenes BMP originales, aproximadamente 11 GB
├── assignments/     # Symlinks balanceados: 50 para master, 50 para node1, 50 para node2
│   ├── master/
│   ├── node1/
│   └── node2/
├── results/         # 900 resultados finales, visibles desde los 3 equipos
└── logs/            # Logs compartidos por nodo
```

Las rutas de trabajo son:

```text
/shared/tc3003/images       -> entrada compartida
/shared/tc3003/assignments  -> asignación balanceada de 50 imágenes por nodo
/shared/tc3003/results      -> salida final compartida
/shared/tc3003/logs         -> evidencia de ejecución
```

---

## Stack tecnológico

| Capa | Tecnología | Propósito |
|---|---|---|
| Backend | C | Procesamiento de BMP de 24 bits |
| Paralelización local | OpenMP | Paralelizar recorridos de píxeles dentro de cada máquina |
| Distribución | OpenMPI | Lanzar un proceso por computadora |
| Carpeta compartida | NFS | Compartir imágenes originales, asignaciones y resultados finales |
| Asignación de carga | Python + symlinks | Balancear 50 imágenes por nodo sin copiar físicamente los BMP |
| Ejecución remota | SSH | Permitir que `master` ejecute comandos en los nodos |
| Sincronización auxiliar | rsync | Copiar código y scripts entre máquinas |
| Interfaz gráfica | Python 3 + Tkinter | Configuración visual, progreso, ETA, métricas y costos |
| Compilación | GCC + Make | Construcción del ejecutable `image_pipeline` |

---

## Requisitos del sistema

En cada computadora se requiere:

```bash
sudo apt update
sudo apt install -y build-essential gcc make openssh-server openmpi-bin libopenmpi-dev rsync python3 python3-tk nfs-common htop
```

En `master`, además se requiere el servidor NFS:

```bash
sudo apt install -y nfs-kernel-server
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

---

## Backend C con OpenMP

El backend principal es:

```text
image_processor/image_pipeline
```

Se genera compilando localmente en cada computadora:

```bash
cd /opt/tc3003/Evaluacion-Final/image_processor
make clean
make
```

Cada equipo compila su propio ejecutable para evitar problemas de arquitectura entre Intel, AMD Ryzen y Apple Silicon/VM.

En modo distribuido optimizado, cada nodo recibe como entrada una carpeta de symlinks de NFS:

```bash
./image_processor/image_pipeline \
  --input /shared/tc3003/assignments/master \
  --output /shared/tc3003/results \
  --kernel 55 \
  --threads 8 \
  --max-images 50 \
  --transforms gray,mirror_h_color,mirror_v_color,mirror_h_gray,mirror_v_gray,blur_color
```

En `node1` y `node2`, la carpeta de entrada cambia a:

```text
/shared/tc3003/assignments/node1
/shared/tc3003/assignments/node2
```

Internamente, `main.c` configura el número de threads mediante:

```c
omp_set_num_threads(cfg.threads);
```

Las transformaciones usan directivas OpenMP como:

```c
#pragma omp parallel for schedule(static)
```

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

En el modo distribuido usado para la demostración final, la ejecución se realiza desde terminal con OpenMPI y el script `cluster_worker_nfs_fast.sh`.

---

## Flujo de datos completo

```text
Usuario
  │
  ├── Modo local: configura la GUI en Python/Tkinter
  │       │
  │       └── GUI ejecuta image_processor/image_pipeline
  │
  └── Modo distribuido optimizado:
          │
          ├── NFS expone /shared/tc3003/images con las 150 imágenes
          ├── master genera una asignación balanceada de 50 imágenes por nodo
          ├── La asignación se guarda como symlinks relativos en /shared/tc3003/assignments
          ├── master ejecuta mpirun
          ├── OpenMPI lanza un proceso en master
          ├── OpenMPI lanza un proceso en node1
          └── OpenMPI lanza un proceso en node2
                  │
                  └── Cada nodo ejecuta cluster_worker_nfs_fast.sh
                          │
                          ├── Lee solo su carpeta de symlinks asignada
                          ├── Procesa 50 imágenes con image_pipeline + OpenMP
                          └── Escribe directamente sus 300 resultados en /shared/tc3003/results
```

La optimización consiste en eliminar copias físicas intermedias de las imágenes. En lugar de copiar varios gigabytes hacia cada nodo, se crean enlaces simbólicos dentro de NFS. Así cada worker ve una carpeta con 50 entradas, pero los archivos originales siguen viviendo en `/shared/tc3003/images`.

---

## Configuración del clúster

### IPs y hostnames

| Hostname | IP | Equipo |
|---|---|---|
| `master` | `192.168.100.35` | Dell G7 7790 |
| `node1` | `192.168.100.21` | Dell Inspiron 15 3535 |
| `node2` | `192.168.100.81` | MacBook Pro M2 Pro / VM Ubuntu |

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
    User humbertopg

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

## Configuración de NFS

En `master`, la carpeta física compartida es:

```text
/srv/tc3003_nfs
```

La exportación se configuró con:

```text
/srv/tc3003_nfs 192.168.100.0/24(rw,sync,no_subtree_check,no_root_squash)
```

Después se aplicó:

```bash
sudo exportfs -ra
sudo systemctl restart nfs-kernel-server
sudo exportfs -v
```

En `node1` y `node2`, la carpeta se monta así:

```bash
sudo mkdir -p /shared/tc3003
sudo mount -t nfs master:/srv/tc3003_nfs /shared/tc3003
```

Para montaje persistente, en `/etc/fstab` de los nodos:

```text
master:/srv/tc3003_nfs /shared/tc3003 nfs defaults,_netdev,nofail 0 0
```

La prueba de escritura usada fue:

```bash
# Desde node1
echo "hola desde node1" > /shared/tc3003/test_node1.txt

# Desde node2
cat /shared/tc3003/test_node1.txt
echo "hola desde node2" > /shared/tc3003/test_node2.txt

# Desde master
cat /srv/tc3003_nfs/test_node1.txt
cat /srv/tc3003_nfs/test_node2.txt
rm /srv/tc3003_nfs/test_node1.txt /srv/tc3003_nfs/test_node2.txt
```

Si los archivos creados en un nodo se ven en los demás, NFS quedó funcionando.

---

## Asignación balanceada de imágenes

Las 150 imágenes originales se encuentran en:

```text
/shared/tc3003/images
```

La asignación optimizada se genera con:

```bash
cd /opt/tc3003/Evaluacion-Final
python3 assign_balanced_50.py
```

El script ordena las imágenes por tamaño de archivo y las reparte entre los tres nodos manteniendo 50 imágenes por computadora. Esto evita depender de los prefijos `A`, `B` y `C`, y ayuda a que los nodos reciban cargas más equilibradas.

La asignación se crea con symlinks relativos. Esto es importante porque los enlaces deben funcionar desde `master`, `node1` y `node2`. Por ejemplo, un enlace dentro de:

```text
/shared/tc3003/assignments/master/A1.bmp
```

apunta de forma relativa a:

```text
../../images/A1.bmp
```

Así, cualquier nodo que monte `/shared/tc3003` puede resolver correctamente el archivo original.

Verificación:

```bash
for h in master node1 node2; do
  echo "=== $h ==="
  ssh "$h" '
    echo -n "originales: "
    find /shared/tc3003/images -maxdepth 1 -type f -iname "*.bmp" | wc -l

    echo -n "asignadas master: "
    find -L /shared/tc3003/assignments/master -maxdepth 1 -type f -iname "*.bmp" | wc -l

    echo -n "asignadas node1: "
    find -L /shared/tc3003/assignments/node1 -maxdepth 1 -type f -iname "*.bmp" | wc -l

    echo -n "asignadas node2: "
    find -L /shared/tc3003/assignments/node2 -maxdepth 1 -type f -iname "*.bmp" | wc -l

    echo -n "resultados: "
    find /shared/tc3003/results -maxdepth 1 -type f -iname "*.bmp" 2>/dev/null | wc -l
  '
done
```

Resultado esperado antes de procesar:

```text
=== master ===
originales: 150
asignadas master: 50
asignadas node1: 50
asignadas node2: 50
resultados: 0

=== node1 ===
originales: 150
asignadas master: 50
asignadas node1: 50
asignadas node2: 50
resultados: 0

=== node2 ===
originales: 150
asignadas master: 50
asignadas node1: 50
asignadas node2: 50
resultados: 0
```

---

## Ejecución distribuida optimizada

La ejecución final se realiza desde `master`:

```bash
cd /opt/tc3003/Evaluacion-Final

rm -rf /shared/tc3003/results /shared/tc3003/logs
mkdir -p /shared/tc3003/results /shared/tc3003/logs

python3 assign_balanced_50.py

THREADS=8 KERNEL=55 mpirun --hostfile /opt/tc3003/hosts.openmpi -np 3 \
  -x THREADS -x KERNEL \
  bash -lc '/opt/tc3003/Evaluacion-Final/cluster_worker_nfs_fast.sh'
```

Cada nodo imprime información similar a:

```text
NODE=master
NODE_ID=master
RANK=0
SIZE=3
THREADS=8
KERNEL=55
INPUT=/shared/tc3003/assignments/master
OUTPUT=/shared/tc3003/results
ASSIGNED_IMAGES=50
START=...
```

El mismo patrón aparece para `node1` y `node2`, cambiando la carpeta de entrada asignada.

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

Todos los resultados finales se publican en una sola carpeta NFS:

```text
/shared/tc3003/results
```

Verificación desde los tres equipos:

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

Resultado esperado en cada nodo:

```text
imagenes originales: 150
asignadas master: 50
asignadas node1: 50
asignadas node2: 50
resultados finales: 900
```

---

## Métricas experimentales

La última ejecución distribuida completa disponible generó las siguientes métricas. Si se vuelve a correr la versión final optimizada con `cluster_worker_nfs_fast.sh`, estos valores se deben actualizar con los logs nuevos.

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

La arquitectura final elimina dos costos importantes del flujo anterior:

1. Ya no se copian físicamente las 50 imágenes asignadas a cada nodo.
2. Ya no se hace una etapa final de recolección o replicación de resultados.

El uso de NFS permite que todos los nodos vean las 150 imágenes originales y los 900 resultados finales. El uso de symlinks permite que cada nodo reciba exactamente 50 imágenes sin duplicar datos. La asignación balanceada por tamaño ayuda a repartir archivos pesados entre los nodos, en lugar de depender estrictamente de los prefijos `A`, `B` y `C`.

El rendimiento final depende de:

- Diferencias de CPU entre Intel, AMD Ryzen y Apple Silicon/VM.
- Diferencias entre ejecución nativa y ejecución en máquina virtual.
- Velocidad de red y switch.
- Velocidad de lectura/escritura sobre NFS.
- Carga del sistema operativo durante la prueba.
- Temperatura o limitaciones de energía del equipo.
- Tamaño real de cada imagen BMP.

Aunque NFS introduce acceso por red, el flujo optimizado reduce movimientos innecesarios de datos. En lugar de copiar 11 GB de originales a todas las máquinas o replicar los resultados finales, todos los nodos trabajan sobre una vista compartida y escriben en una única salida final.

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
images/02_nfs_images.png
images/03_assignments_balanced.png
images/04_ejecucion_distribuida_fast.png
images/05_resultados_nfs_900.png
images/06_metricas_distribuidas.png
images/07_gui_principal.png
images/08_gui_metricas.png
images/09_gui_costos.png
images/10_htop_master.png
images/11_htop_node1.png
images/12_htop_node2.png
```

Comandos para capturas:

```bash
mpirun --hostfile /opt/tc3003/hosts.openmpi -np 3 hostname
```

```bash
find /shared/tc3003/images -maxdepth 1 -type f -iname "*.bmp" | wc -l
du -sh /shared/tc3003/images
```

```bash
python3 /opt/tc3003/Evaluacion-Final/assign_balanced_50.py

for h in master node1 node2; do
  echo "=== $h ==="
  ssh "$h" '
    echo -n "originales: "
    find /shared/tc3003/images -maxdepth 1 -type f -iname "*.bmp" | wc -l
    echo -n "asignadas master: "
    find -L /shared/tc3003/assignments/master -maxdepth 1 -type f -iname "*.bmp" | wc -l
    echo -n "asignadas node1: "
    find -L /shared/tc3003/assignments/node1 -maxdepth 1 -type f -iname "*.bmp" | wc -l
    echo -n "asignadas node2: "
    find -L /shared/tc3003/assignments/node2 -maxdepth 1 -type f -iname "*.bmp" | wc -l
  '
done
```

```bash
THREADS=8 KERNEL=55 mpirun --hostfile /opt/tc3003/hosts.openmpi -np 3 \
  -x THREADS -x KERNEL \
  bash -lc '/opt/tc3003/Evaluacion-Final/cluster_worker_nfs_fast.sh'
```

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

## Problemas encontrados y soluciones

| Problema | Causa | Solución |
|---|---|---|
| Un nodo se quedaba sin espacio al copiar las 150 imágenes completas localmente | Las imágenes BMP pesan aproximadamente 11 GB y los resultados pueden crecer mucho porque cada imagen genera seis salidas | Se migró a NFS: las imágenes originales viven en `master` y todos los nodos las ven en `/shared/tc3003/images` |
| Era necesario que todos los equipos vieran los resultados finales | Si cada nodo escribe solo en su disco local, cada computadora ve únicamente sus 300 salidas | Se usa `/shared/tc3003/results` por NFS para que los 900 resultados sean visibles desde los tres equipos |
| Copiar las 50 imágenes a disco local agregaba tiempo y uso de espacio | Cada nodo debía mover varios GB antes de procesar | Se reemplazó la copia por symlinks en `/shared/tc3003/assignments` |
| Los symlinks absolutos no funcionaban en los nodos | Apuntaban a `/srv/tc3003_nfs`, ruta que solo existe físicamente en `master` | Se cambiaron a symlinks relativos, por ejemplo `../../images/A1.bmp` |
| El proyecto tuvo que moverse a `/opt` | La ruta en `home` no era la más conveniente para la estructura final de ejecución | Se estandarizó la ruta `/opt/tc3003/Evaluacion-Final` en las tres computadoras |
| Diferencias de arquitectura entre máquinas | El ejecutable compilado en una arquitectura puede no servir en otra | Cada equipo compila localmente `image_processor/image_pipeline` con `make clean && make` |
| SSH puede pedir contraseña y romper la ejecución MPI | OpenMPI necesita entrar automáticamente a los nodos | Se configuró `~/.ssh/config` y `ssh-copy-id` desde `master` hacia cada nodo |
| Desbalance de tiempos entre nodos | Los equipos no tienen exactamente el mismo rendimiento | Se agregó asignación balanceada por tamaño de archivo y las métricas usan el tiempo del nodo más lento como tiempo real del sistema |

---

## Conclusiones

El proyecto logró transformar un procesador local de imágenes BMP en una granja distribuida funcional de tres computadoras. El backend en C usa OpenMP para paralelizar recorridos de píxeles dentro de cada equipo, mientras que OpenMPI permite lanzar un proceso por computadora desde `master`.

La arquitectura final usa NFS para compartir las 150 imágenes originales, las asignaciones de carga y los 900 resultados finales. Esta decisión permite que los tres equipos vean la misma entrada y la misma salida final mediante `/shared/tc3003`.

La optimización final reemplaza la copia física de imágenes por symlinks relativos. Así, cada nodo ve una carpeta de 50 imágenes asignadas sin duplicar los archivos originales. Además, la asignación balanceada por tamaño de archivo evita depender de los prefijos `A`, `B` y `C`, ayudando a distribuir mejor la carga entre equipos heterogéneos.

La ejecución final produce 900 archivos BMP, correspondientes a 150 imágenes de entrada y 6 transformaciones por imagen. Las métricas obtenidas se expresan en notación científica, considerando como tiempo distribuido el tiempo del nodo más lento.

La comparación de costos muestra que AWS puede ser más conveniente cuando se incluye compra de hardware nuevo y mano de obra. Sin embargo, la granja local es atractiva cuando los equipos ya existen, cuando se desea mantener los datos dentro de la red local o cuando se busca reutilizar infraestructura académica o empresarial.

---

## Referencias

- Tecnológico de Monterrey. **Evaluación final — Implementación de redes de área amplia y servicios distribuidos**, junio 2026.
- Tanenbaum, A. S., & Van Steen, M. **Sistemas distribuidos: principios y paradigmas**. Pearson.
- Chapman, B., Jost, G., & Van der Pas, R. **Using OpenMP: Portable Shared Memory Parallel Programming**. MIT Press.
- Stallings, W. **Computer Organization and Architecture**. Macmillan.
- Rabiner, L. R., & Gold, B. **Theory and Application of Digital Signal Processing**. Prentice-Hall.
- Ubuntu Community Help Wiki. **MpichCluster**. https://help.ubuntu.com/community/MpichCluster
- MPI Tutorial. **MPI Broadcast and Collective Communication**. https://mpitutorial.com/tutorials/mpi-broadcast-and-collective-communication/
- AWS. **Amazon EC2 On-Demand Pricing**. https://aws.amazon.com/ec2/pricing/on-demand/
- Vantage. **AWS EC2 c7i.4xlarge pricing and specs**. https://instances.vantage.sh/aws/ec2/c7i.4xlarge
- CFE. **Tarifa PDBT — Pequeña demanda baja tensión**. https://app.cfe.mx/aplicaciones/ccfe/tarifas/tarifascrenegocio/tarifas/pequenademandabt.aspx
- Indeed México. **Sueldo de Ingeniero/a en sistemas en México**. https://mx.indeed.com/career/ingeniero-en-sistemas/salaries
- Cyberpuerta. **Mini PC Lanix Titan Mini**. https://www.cyberpuerta.mx/Mini-PC-s-Lanix/
- Amazon México. **Lenovo ThinkStation P3 Tiny**. https://www.amazon.com.mx/
- DDTech. **Computadoras gamer/workstation**. https://ddtech.mx/productos/computadoras
- Banxico / DOF. **Tipo de cambio FIX / Dólar DOF**.