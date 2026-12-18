# lab-docker

Repositorio del **Laboratorio 7: Usando Docker en Bioinformática** de la asignatura *Cloud, HPC & Bio* (Máster en Bioinformática, Universidad de Murcia, curso 2026-27).

- Usuario del clúster GACOP: `alumno20`
- Imágenes en Docker Hub: [`antoniosanbe1/lab-docker`](https://hub.docker.com/r/antoniosanbe1/lab-docker) (etiquetas `v1` y `v2`)
- Entorno: Docker Desktop en Windows (motor Docker 29.10, Linux sobre WSL 2), comandos ejecutados en PowerShell.

## Contenido

| Apartado | Ficheros |
|---|---|
| 3.2 Explorando Docker | `lab-docker-hello-world-alumno20.out`, `lab-docker-pantallazo-alumno20.png` (tutorial *getting-started*), `results-blast.txt`, `lab-docker-images-list-alumno20.out`, `blast-analisis.md` (interpretación de BLAST) |
| 3.3 Imagen creada de forma interactiva (`docker commit`) | `lab-docker-image-result-alumno20.out`, `lab-docker-python-results-alumno20.png`, `lab-docker-pantallazo-newimagen-alumno20.png` |
| 3.4 Extra: imagen creada con Dockerfile | `lab-docker-Dockerfile-alumno20`, `.dockerignore` |

## Cómo reproducir

```bash
# Imagen creada de forma interactiva (3.3)
docker run --rm antoniosanbe1/lab-docker:v1 ipython /app/reduc-operation-array-par-alumno20.ipynb 100000

# Imagen creada con el Dockerfile (3.4): ejecuta el notebook por defecto (CMD)
docker build -f ./lab-docker-Dockerfile-alumno20 -t antoniosanbe1/lab-docker:v2 .
docker run --rm antoniosanbe1/lab-docker:v2
```

## Observaciones

**BLAST con BioContainers (3.2).** Se buscó la proteína prion humana (P04156) contra el proteoma del pez cebra sin instalar BLAST, con la imagen `biocontainers/blast:v2.2.31_cv2` y un volumen (`-v "${PWD}:/data"`). La descompresión de la base de datos se hizo también con un contenedor (`ubuntu gunzip`), ya que Windows no incluye `gunzip`. El mejor *hit* (piccolo, E = 2·10⁻⁴) es un artefacto de baja complejidad sobre las repeticiones de octapéptido de la PrP, mientras que el homólogo verdadero (*prion protein b*, 26 % de identidad) queda por debajo del umbral (E = 0,12). Detalles en `blast-analisis.md`.

**Etiquetas y reproducibilidad.** `ubuntu` se descargó sin etiqueta (`latest`, hoy Ubuntu 26.04), lo que no garantiza obtener la misma versión en el futuro. BLAST se usó con versión fijada y, en el Dockerfile, la imagen base se fija incluso por su *digest* (`python:3.11-slim@sha256:7032…`) y los paquetes de Python con versión exacta (obtenidas con `pip freeze` en el contenedor del apartado 3.3: numpy 2.4.6, numba 0.68.1, llvmlite 0.50.0, ipython 9.19.1, jupyter 1.1.1).

**El argumento `10**5`.** El enunciado lanza el notebook con `10**5`, pero el notebook del laboratorio 5 solo acepta argumentos formados por dígitos (`arg.isdigit()`): `10**5` se ignoraría en silencio y se usaría el valor por defecto (10⁷, cien veces mayor). Por eso se usa `100000`; el notebook imprime `value = 100000` al empezar, lo que permite comprobarlo.

**Paralelismo con 10⁵ elementos.** Dentro del contenedor (8 CPUs del portátil), con un array tan pequeño la versión secuencial con Numba (≈ 0,10 ms) es la más rápida: `prange` tarda ≈ 0,4 ms con cualquier número de hilos y `multiprocessing` entre 9 y 38 ms, empeorando al añadir procesos. El coste fijo de la maquinaria paralela (repartir entre hilos, crear procesos) supera al trabajo; en el laboratorio 5, con 10⁸ elementos en mendel, sí había aceleración.

**Lo que reproduce un contenedor y lo que no.** Al ejecutar el notebook en el contenedor de trabajo y en la imagen `v1`, los tiempos coinciden (bucle Python 9,74 ms en ambos), pero la suma no (50011,75 frente a 50057,30): el notebook genera los datos con `np.random.rand` sin fijar semilla. Docker reproduce el entorno (sistema, versiones de Python y de las librerías), no el comportamiento no determinista del código; para reproducir también los resultados habría que fijar la semilla (p. ej. `np.random.default_rng(0)`).

**Capas al subir la imagen.** En el `docker push` de `v1`, 4 capas aparecen como *Mounted from library/python* (Docker Hub ya las tiene, son las de la imagen base) y solo se sube 1 capa nueva con lo instalado y el notebook.

**Imagen interactiva (`v1`) frente a Dockerfile (`v2`).** Con el mismo software, `v2` ocupa 211 MB (comprimida) frente a 357 MB de `v1`, un 41 % menos: en `v1` quedaron dentro de la imagen la caché de `pip` y otros restos de la instalación manual, mientras que el Dockerfile usa `pip install --no-cache-dir`. Además, el Dockerfile documenta exactamente cómo se construye la imagen, instala los paquetes antes de copiar el notebook (si el notebook cambia, Docker reutiliza la capa de `pip` de la caché) y usa un `.dockerignore` para enviar al motor solo el notebook (contexto de 13,5 kB en lugar de toda la carpeta, que incluye la base de datos de BLAST).
