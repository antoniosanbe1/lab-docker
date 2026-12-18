# Análisis de los resultados de BLAST (apartado 3.2)

Búsqueda de la **proteína prion humana** (PrP, UniProt P04156, 253 aa) contra el **proteoma de pez cebra** (*Danio rerio*, 52 951 proteínas), con `blastp` (BLAST 2.2.31+) ejecutado desde el contenedor `biocontainers/blast:v2.2.31_cv2`, sin instalar BLAST en el ordenador. Resultado completo: `results-blast.txt`.

## Comandos (Docker Desktop en Windows, PowerShell)

```powershell
# Descomprimir la base de datos usando un contenedor de Ubuntu (Windows no trae gunzip)
docker run --rm -v "${PWD}:/data" ubuntu gunzip /data/zebrafish.1.protein.faa.gz
# Indexar la base de datos
docker run --rm -v "${PWD}:/data/" biocontainers/blast:v2.2.31_cv2 makeblastdb -in zebrafish.1.protein.faa -dbtype prot
# Búsqueda
docker run --rm -v "${PWD}:/data/" biocontainers/blast:v2.2.31_cv2 blastp -query P04156.fasta -db zebrafish.1.protein.faa -out results-blast.txt
```

El volumen `-v "${PWD}:/data"` conecta la carpeta de trabajo con `/data` dentro del contenedor, de modo que los ficheros generados (base de datos indexada y resultados) quedan en el ordenador aunque el contenedor se borre (`--rm`). En Windows no hace falta la opción `-u $(id -u):$(id -g)`.

## Resultados principales

| Hit | Bits | E-value | Identidad | Región de la PrP humana alineada |
|---|---|---|---|---|
| Piccolo, isoforma X2 (XP_017207509.1) | 43,9 | 2·10⁻⁴ | 34/80 (43 %) | 27–94 |
| Mucina-16, isoforma X4 | 43,9 | 2·10⁻⁴ | — | — |
| ... (otras isoformas de piccolo, CHD2) | 35,8–43,5 | 3·10⁻⁴–0,08 | — | — |
| **Prion protein b precursor (NP_001013315.2)** | 35,0 | **0,12** | 38/146 (26 %) | **99–235** |

## Discusión

**1. El mejor hit es un artefacto de baja complejidad.** La alineación con piccolo cubre las posiciones 27–94 de la PrP humana, que corresponden a la región de **repeticiones de octapéptido** (`PHGGGWGQ` repetido), rica en glicina, prolina y glutamina. En piccolo alinea otra región repetitiva (`QPQGAGRGGS` repetido). La identidad (43 %) procede de la composición sesgada de ambas regiones y no de un origen evolutivo común; BLAST necesita además numerosos huecos para hacerlas encajar. Lo mismo ocurre, previsiblemente, con la mucina-16 (proteína con largas regiones repetitivas).

**2. El homólogo verdadero aparece por debajo del umbral de significación.** La **proteína prion b del pez cebra** sí es homóloga de la PrP humana, pero obtiene E = 0,12 y queda por detrás de los artefactos. Su alineación cubre la parte funcional de la proteína (posiciones 99–235):
- el **dominio hidrofóbico central** (`AGAAAAGAVVGGLGGYMLG` en humano frente a `AAGVGAMAGMAIGYGIG` en pez cebra): pocas identidades, pero el mismo tipo de aminoácidos pequeños e hidrofóbicos en el mismo orden (más *positives* que identidades);
- el inicio del **dominio globular C-terminal**, con el motivo `RYY` conservado (`DYEDRYYRENM` frente a `PQEERYYNNHM`).

Con un 26 % de identidad está en la llamada *twilight zone* del alineamiento de proteínas (por debajo de ≈ 25–30 % de identidad), donde un alineamiento por parejas no basta para distinguir la homología del azar. Las PrP de peces y de mamíferos divergieron hace cientos de millones de años y conservan sobre todo la arquitectura (región repetitiva N-terminal, dominio hidrofóbico central, dominio globular y anclaje GPI) más que la secuencia.

**3. Conclusión.** Un E-value bajo no garantiza homología (piccolo) y un E-value no significativo no la descarta (prion b). Hay que inspeccionar qué región alinea y si tiene sentido biológico. Mejoras posibles: activar el filtro de baja complejidad (`-seg yes`), que eliminaría los hits de las regiones repetitivas, o usar métodos basados en perfiles (PSI-BLAST, HMMER), más sensibles para homólogos lejanos.

**4. Reproducibilidad.** El análisis usa una versión fijada de BLAST (`v2.2.31_cv2`), de modo que cualquiera con Docker puede repetirlo y obtener exactamente estos resultados. Por el contrario, `ubuntu` se descargó sin etiqueta (`latest`, hoy Ubuntu 26.04): repetir ese paso en el futuro podría usar otra versión. Para la descompresión no importa, pero en un análisis conviene fijar siempre la etiqueta de cada imagen.
