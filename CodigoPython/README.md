# CÓDIGO PYTHON – SIMULACIÓN DE PARQUEADEROS

## Descripción

Esta carpeta contiene el notebook desarrollado en Python para representar y analizar el funcionamiento del sistema de pago de parqueaderos del Centro Comercial Supercentro.

El modelo permite generar usuarios, simular llegadas y tiempos de servicio, calcular indicadores estadísticos y comparar diferentes escenarios de atención.

## Archivo principal

`FinalSimulacion_JulianFranco_codigo.ipynb`

Este notebook contiene el desarrollo computacional de la actividad final.

## Características del modelo

- Simulación de tres cajeros independientes.
- Cuatro categorías de usuarios: rápido, normal, lento y muy lento.
- Distribuciones exponenciales para llegadas y servicios.
- 30 réplicas independientes.
- Horizonte de simulación de 10.000 minutos por réplica.
- Análisis del estado transitorio.
- Eliminación del periodo de calentamiento de 3.000 minutos.
- Comparación entre tres y cuatro cajeros.
- Generación de tablas y gráficas.

## Herramientas y librerías

- Python
- NumPy
- Pandas
- Matplotlib
- SciPy

## Instrucciones para ejecutar

1. Descargar el archivo `.ipynb` o abrirlo directamente desde GitHub.
2. Ingresar a Google Colab.
3. Seleccionar la opción para cargar el notebook.
4. Cargar el archivo de simulación.
5. Ejecutar las celdas en orden, desde el inicio hasta el final.
6. Revisar las tablas, resultados estadísticos y gráficas generadas.

## Resultados

Los resultados obtenidos durante la ejecución se encuentran organizados en la carpeta `Resultados` del repositorio.


La ejecución del notebook puede generar resultados aleatorios diferentes en cada ejecución, debido al uso de distribuciones probabilísticas en el modelo.

