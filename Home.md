# 01 - Descripción del proyecto

## Problema a resolver

El reto consiste en demostrar el poder de procesamiento de tres equipos conectados en red. Cada computadora debe procesar 50 imágenes de gran formato utilizando técnicas de paralelización. Para este proyecto, la paralelización interna se realiza con OpenMP y la coordinación entre computadoras se realiza con OpenMPI.

## Objetivo

Construir un sistema distribuido capaz de procesar imágenes BMP de 24 bits en una granja de computadoras conectadas por red local, generando salidas procesadas con nombres identificables y reportando métricas de rendimiento en notación científica.

## Enfoque usado

El sistema se organizó con una computadora maestra y dos nodos trabajadores:

| Máquina | Rol | Imágenes asignadas |
|---|---|---|
| `master` | Coordinación y procesamiento local | `A1.bmp` a `A50.bmp` |
| `node1` | Nodo de procesamiento | `B1.bmp` a `B50.bmp` |
| `node2` | Nodo de procesamiento | `C1.bmp` a `C50.bmp` |

La carpeta completa con las 150 imágenes se conserva en `master` como respaldo en:

```text
/opt/tc3003/Evaluacion-Final/images_all
```

Cada máquina procesa únicamente su carpeta local:

```text
/opt/tc3003/Evaluacion-Final/images
```

Esto evita copiar las 150 imágenes completas a cada nodo y reduce el uso de almacenamiento local.

## Diferencia respecto al diseño anterior

Inicialmente se consideró usar una carpeta `cluster_input` para copiar temporalmente las imágenes asignadas a cada nodo. Sin embargo, durante la prueba se detectó que un nodo se quedaba sin espacio al intentar mantener las 150 imágenes completas.

Por ello, el diseño final elimina `cluster_input` del flujo principal. Ahora cada nodo ya tiene en `images/` únicamente las 50 imágenes que le corresponden.

## Tecnologías utilizadas

| Tecnología | Uso |
|---|---|
| C | Backend de procesamiento de imágenes |
| OpenMP | Paralelización dentro de cada computadora |
| OpenMPI | Lanzamiento distribuido de procesos en la red |
| SSH | Ejecución remota sin contraseña desde `master` |
| Python Tkinter | Interfaz gráfica |
| Bash | Scripts de ejecución y automatización |
| rsync | Sincronización de código y recolección opcional de logs/resultados |