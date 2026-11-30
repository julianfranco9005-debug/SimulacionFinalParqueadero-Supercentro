# RESULTADOS DE LA SIMULACIÓN

## Descripción

Esta carpeta contiene los archivos gráficos y tabulares obtenidos durante el desarrollo del laboratorio final de simulación del sistema de parqueaderos del Centro Comercial Supercentro.

Los archivos permiten visualizar y analizar el comportamiento del sistema, comparar los cajeros y evaluar la estrategia de mejora propuesta.

## Contenido de la carpeta

Se incluyen los siguientes tipos de archivos:

### 1. Gráficas de simulación

Representaciones gráficas utilizadas para analizar:

- Evolución de los tiempos promedio de espera.
- Comportamiento de los tres cajeros.
- Tiempos de espera por tipo de usuario.
- Resultados de las 30 réplicas.
- Comparación entre los escenarios de tres y cuatro cajeros.
- Comparación de resultados antes y después de eliminar el estado transitorio.

### 2. Tablas de resultados

Archivos que contienen información estadística de la simulación, incluyendo promedios, tiempos de espera, tiempos de servicio y otros indicadores de desempeño.

### 3. Archivo CSV

`tabla_comparativa.csv`

Contiene los datos de comparación de los indicadores antes y después de eliminar el periodo transitorio.

## Resultados principales

La simulación comparativa presentó los siguientes resultados:

| Indicador | 3 cajeros | 4 cajeros |
|---|---:|---:|
| Espera promedio (min) | 15,203 | 0,649 |
| Tiempo en el sistema (min) | 18,814 | 4,261 |
| Longitud promedio de cola | 9,766 | 0,417 |

La alternativa de cuatro cajeros con asignación centralizada presentó mejores resultados en los indicadores analizados.

## Propósito

Los archivos de esta carpeta sirven como evidencia gráfica y estadística del desarrollo de la simulación y respaldan los resultados presentados en el informe final.
