# Test_A_B_incompleto
He recibido una tarea analítica de una tienda en línea internacional. Los predecesores no consiguieron completarla: lanzaron una prueba A/B y luego abandonaron. Solo dejaron las especificaciones técnicas y los resultados de las pruebas.

### Descripción técnica

- Nombre de la prueba: `recommender_system_test`
- Grupos: А (control), B (nuevo embudo de pago)
- Launch date: 2020-12-07
- Fecha en la que dejaron de aceptar nuevos usuarios: 2020-12-21
- Fecha de finalización: 2021-01-01
- Audiencia: 15% de los nuevos usuarios de la región de la UE
- Propósito de la prueba: probar cambios relacionados con la introducción de un sistema de recomendaciones mejorado
- Resultado esperado: dentro de los 14 días posteriores a la inscripción, los usuarios mostrarán una mejor conversión en vistas de la página del producto (el evento `product_page`), instancias de agregar artículos al carrito de compras (`product_card`) y compras (`purchase`). En cada etapa del embudo `product_page → product_card → purchase`, habrá al menos un 10% de aumento.
- Número previsto de participantes de la prueba: 6 000

## **Plan de trabajo**
### Paso 1. Describir los objetivos del proyecto
### Paso 2. Análisis EDA
### Paso 3. Prueba A/B
### Conclusiones

### Paso 1. Objetivos del proyecto
El objetivo de este proyecto es obtener los mejores resultados posibles y concluir con datos analizados de la prueba abandonada a la mitad del preiodo.

### Paso 2. Análisis EDA
Utilizamos las librerías:
- import pandas as pd
- import numpy as np
- import matplotlib.pyplot as plt
- from plotly import graph_objects as go

Importé todos los datasets e inicié una exploración de datos, cambié los formatos de fecha a tipo Datetime.
Después, continue con un análisis de embudo de marketing, a lo que me di cuenta que había una opción paralela antes de revisar la página de 'carrito' que te mandaba directo a la página de pago, por lo que fue necesario realizar una análisis por separado a los que llamé embudo tradicional(login --> product_page --> product_cart --> purchase) y embudo express (login --> product_page --> purchase).

### Paso 3. Prueba A/B
Realicé dos pruebas, uno para cada embudo y en ambos, los resultados obtenido de la prueba A/B nos indica que no rechazamos la hipótesis nula.
El cambio no muestra impacto medible en conversión en ninguna de las rutas, las diferencias observadas son pequeñas y compatibles con variación aleatoria.

### Conclusiones
Por lo tanto, con los datos disponibles a los 7 días, no hay evidencia estadística suficiente para confirmar una diferencia concluyente. Los resultados sugieren una posible tendencia, pero se recomienda repetir el experimento hasta completar el tamaño de muestra requerido