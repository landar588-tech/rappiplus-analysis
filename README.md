# RappiPlus: análisis de negocio con Python, SQL y Power BI

Proyecto de análisis de datos desarrollado durante mi formación en TripleTen y aprobado en la primera revisión. Esta versión incorpora mejoras posteriores para el portafolio.

## Objetivo

Evaluar la calidad de los datos, la rentabilidad, la conversión de usuarios, la retención por cohortes y el resultado de un experimento A/B sobre la interfaz del checkout.

## Herramientas

- Python: pandas y SciPy.
- SQL: agregaciones, JOIN y CTE.
- Power BI: Power Query, modelado relacional y medidas DAX.
- Jupyter Notebook.

## Trabajo realizado

- Limpieza y validación de pedidos, catálogo y gastos de marketing.
- Análisis de rentabilidad con y sin pedidos de cantidades extremas.
- Consultas SQL para analizar conversión y retención.
- Prueba Chi-cuadrado para evaluar el experimento A/B.
- Dashboard de cinco páginas con indicadores, filtros y navegación al detalle.

Los datasets limpios contienen 24,916 pedidos, 7 productos y 1,620 registros de marketing.

## Principales resultados

### Rentabilidad

| Indicador | Todos los pedidos | Sin 10 pedidos extremos |
|---|---:|---:|
| Ingreso total | 51,954,718.94 | 9,610,018.94 |
| Profit después de costos de productos y marketing | 5,958,806.40 | 2,909,306.40 |
| Ticket promedio | 2,085.20 | 385.85 |
| Productos por pedido | 7.12 | 1.50 |

Ambos escenarios conservan el mismo gasto de marketing. Recomiendo utilizar el escenario sin extremos para describir el comportamiento habitual y conservar el total registrado para comparación. No se confirmó que los pedidos extremos fueran errores.

### Conversión

La relación entre compradores y usuarios con primera visita fue de 80.04 %. La mayor disminución entre conteos de etapas fue de 958 usuarios, entre inicio del checkout e información de pago.

Los conteos son independientes por evento: no verifican un recorrido secuencial ni permiten confirmar abandonos individuales.

### Retención

La retención de la tercera semana estuvo entre 40.32 % y 43.98 %. Febrero presentó el mayor porcentaje y enero el menor.

Cada semana mide actividad de manera independiente. Estas diferencias descriptivas no demuestran causalidad.

### Experimento A/B

- Control: 15.69 % de conversión.
- Tratamiento: 16.29 % de conversión.
- Chi-cuadrado: p = 0.431871, con α = 0.05.

No se encontró evidencia estadística suficiente de una diferencia en conversión. No rechazar la hipótesis nula no demuestra equivalencia entre variantes.

## Dashboard y archivos

[Acceder al dashboard de Power BI, notebook y datasets limpios en Google Drive](https://drive.google.com/drive/folders/1UUsI_954GvhrricmpLKMhGux7J1RO7r5?usp=sharing)

El archivo Power BI incluye:

1. Resumen ejecutivo.
2. Detalle de pedidos.
3. Conversión.
4. Experimento A/B.
5. Retención.

El escenario Habitual está seleccionado inicialmente y se sincroniza entre el resumen y el detalle de pedidos.

## Ejecución y limitaciones

El notebook conserva los resultados del análisis para su consulta.

Para volver a ejecutar las consultas SQL se requiere acceso autorizado a la base del curso. El usuario y la contraseña se solicitan durante la ejecución y no están escritos en el código.

La ejecución local de SQL queda pendiente de resolver un bloqueo de Windows sobre una DLL del controlador. Los resultados SQL guardados corresponden al análisis revisado.

Para actualizar Power BI en otro equipo puede ser necesario ajustar las rutas de los archivos de origen.

## Autor

Ricardo Huacuja Landa

[GitHub](https://github.com/landar588-tech)  
[LinkedIn](https://www.linkedin.com/in/ricardo-huacuja-landa-bab551178)
