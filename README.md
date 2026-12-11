# Sistema de recomendación de plantas
En este proyecto el obejtivo es tener un data warehouse con información de plantas, para poder analizar los datos y obtener una lista de plantas viables para un lugar específico, u otros datos.

## Datasets usados
Para este objetivo se usaron 3 datasets principalmente; [GBIF backbone](https://www.gbif.org/dataset/d7dddbf4-2cf0-4f39-9b2a-bb099caae36c), [CoL](https://www.gbif.org/dataset/7ddf754f-d193-4cc9-b351-99906754a03b/download) y [Wikidata](https://www.gbif.org/dataset/ac5f72cf-172d-4eb4-ad8c-db66ea1c78e5). 

## Replicabilidad
Una vez descargados los datasets, primero hay que pasar los archivos de .tsv a .csv (a no ser que su instalación de Pentaho acepte archivos en formato .tsv), y luego habrá que ejecutar las transformaciones en orden. Finalmente, para el análisis de los datos, se usan archivos .ipynb.

## Enlace a la presentación de canva
Hemos hecho la presentación utilizando canva. Se puede acceder a ella mediante [el siguiente enlace](https://canva.link/44xzed364p4448e)
