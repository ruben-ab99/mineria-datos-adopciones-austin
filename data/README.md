# Datos del proyecto (Austin Animal Center)

Los archivos CSV originales y el conjunto depurado no se alojan directamente en este repositorio por su tamaño y para respetar la distribución desde la fuente oficial.

## Fuentes originales (Datos abiertos)
* **Proveedor:** City of Austin Open Data Portal (dominio público / libre disposición para investigación y análisis).
* **Cobertura descargada:** 1 de octubre de 2013 a 5 de mayo de 2025.
* **Austin Animal Center Intakes:** https://data.austintexas.gov/Health-and-Community-Services/Austin-Animal-Center-Intakes-10-01-2013-to-05-05-2/wter-evkm
* **Austin Animal Center Outcomes:** https://data.austintexas.gov/Health-and-Community-Services/Austin-Animal-Center-Outcomes-10-01-2013-to-05-05-/9t4d-g238

## Pasos para reproducir el conjunto de datos
1. Acceda a los dos enlaces anteriores y pulse **Export → CSV**.
2. Coloque ambos archivos en su carpeta de trabajo (en Google Drive: `MyDrive/Mineria_Datos_Proyecto/`).
3. Actualice, si procede, los nombres de fichero en la primera celda de `notebooks/Proyecto_Mineria_Adopciones.ipynb` (ejecutado con la descarga del 25/10/2026: `Austin_Animal_Center_Intakes_(10_01_2013_to_05_05_2025)_20261025.csv` y `Austin_Animal_Center_Outcomes_(10_01_2013_to_05_05_2025)_20261025.csv`).
4. Al ejecutar las celdas de integración y preprocesamiento del cuaderno, se generará automáticamente `dataset_adopciones_limpio.csv` (162.199 filas × 19 columnas, 0 nulos) utilizado en la fase de modelización.
