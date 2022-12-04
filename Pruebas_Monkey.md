# Monkey tests

[Video Monkey test](https://uniandes.sharepoint.com/:v:/s/EquipodeestudioMISO/Ec9uAVeP0VxCsRMCqq4G2CEBQ1e7ccTtyNk-XBO3MaYzyA?e=ByiI08)


Para la demostración de estas pruebas se han ejecutado 6 pruebas secuenciales de monkey test desde las interfaces iniciales de la aplicación y desde cada funcionalidad de listado para asegurar que se testeen todas las funcionalidades.

## Ejecución de las pruebas

|Prueba|Resultado|Detalle|
|--|--|--|
|1|Exitoso✅|Se indujeron 100 eventos aleatorios desde la interfaz inicial de la app y la prueba llegó a ingresar a la app, dar click en uno de los botones de ingreso a listado de álbumes y mostrar el detalle de uno de los álbumes. **No se encontraron errores**|
|2|Exitoso✅|Se indujeron 100 eventos aleatorios desde la interfaz del detalle de un álbum y la prueba no alcanzó a salir de este punto y dar al botón para volver atrás. **No se encontraron errores**|
|3|Exitoso✅|Se regresó manualmente al listado de álbumes y se indujeron 1.000 eventos aleatorios. La prueba alcanzó a dar click en uno de los álbumes y ver su detalle pero no alcanzó a salir de él. **No se encontraron errores**|
|4|Exitoso✅|Con la finalidad de asegurar el testeo de las otras funcionalidades se hizo el paso manual a los artistas y se indurejon 1.000 eventos aleatorios. La prueba alcanzó a dar click en uno de los artistas y ver su detalle pero no alcanzó a salir de él. **No se encontraron errores**|
|5|Exitoso✅|Con la finalidad de asegurar el testeo de las otras funcionalidades se hizo el paso manual a los coleccionestas y se indurejon 1.000 eventos aleatorios. La prueba alcanzó a dar click en uno de los coleccionistas y ver su detalle pero no alcanzó a salir de él. En esta ocasión se detona en segundo plano una de las últimas canciones que estaban en la cola de reproducción de otra app de música y se procede a cerrarla. **No se encontraron errores**|
|6|Exitoso✅| Con la finalidad de asegurar el testeo de las otras funcionalidades se hizo el paso manual a la creación de álbumes y se indurejon 1.000 eventos aleatorios. La prueba alcanzó introducir información en los campos de creación pero por invalidez de los datos no alcanzó a terminar correctamente. **No se encontraron errores**|
