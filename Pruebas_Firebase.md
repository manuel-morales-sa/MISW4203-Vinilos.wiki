# Firebase tests



Se aplicaron pruebas robo en un dispositivo Pixel  5 nivel de API 30

**Estas pruebas fueron ✅ exitosas:**
No identificaron errores pero sí 4 advertencias de "Infracción de uso de una API que no pertenece al SDK" esto porque la ap usa 4 interfaces que no pertenecen al SDK ni son compatibles con Android P y versiones posteriores.

![image](https://user-images.githubusercontent.com/98669202/205512854-0de436c8-6ccd-4aa2-9ba5-9a4d6e87cf3d.png)

## Rendimiento ##

En cuanto al rendimiento, la prueba sólo presentó 2% de sincronizaciones verticales perdidas , 8% de latencia de entrada alta y 6% de subproceso de la UI lento, 0% de comandos de diseño lentos y 0% de cargas de mabas de bits lentas. . Los detalles están en el siguiente archivo

El consumo de RAM estuvo por los 200k y rara vez el uso de CPU tomó más del 10%

** Estos resultados demuestran un buen rendimiento de la aplicación ✅**

[RendimientoFirebase.pdf](https://github.com/manuel-morales-sa/MISW4203-Vinilos/files/10149391/RendimientoFirebase.pdf)


## Ejecución

La prueba tomó en ejecutarse casi 3 minutos, realizndo 146 acciones en 5actividades y 23 pantallas. 

![image](https://user-images.githubusercontent.com/98669202/205513002-cd834c26-9e0b-4527-9de7-46475d525441.png)

El video de la prueba muestra la ejecución correcta ✅ de la prueba:[Video](https://user-images.githubusercontent.com/98669202/205513885-c055ab60-6f0c-45ea-b14b-8e6973aaaaba.mp4)

El gráfico de rastreo se muestra a continuación:![Rastreo](https://user-images.githubusercontent.com/98669202/205513027-d2e802f9-1d2e-41dd-954f-e3ed09c882fe.png)

El archivo de registro para la prueba se presenta a continuación: [ArchivoRegistroFirebase.txt](https://github.com/manuel-morales-sa/MISW4203-Vinilos/files/10149370/ArchivoRegistroFirebase.txt)

El archivo de capturas de pantalla se presenta a continuación: ![CapturasPantallaFirebase](https://user-images.githubusercontent.com/98669202/205513270-c64b5293-ccf7-437e-92d1-8e7e6d0ff92d.png)

## Accesibilidad

Las pruebas señalaron 12 problemas menores y 10 sugerencias que **procedimos a arreglar para la entrega ✅**. La mayoría de ellos se relacionaban con proporcionar mayores contrastes con el texto.

Los detalles de los hazasgos se presentan en el siguient documento [AccesibilidadFirebase.pdf](https://github.com/manuel-morales-sa/MISW4203-Vinilos/files/10149408/AccesibilidadFirebase.pdf)




