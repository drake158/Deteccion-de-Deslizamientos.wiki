El desarrollo teórico modular tiene como propósito explicar el funcionamiento de cada sensor empleado en el sistema, detallando las variables que mide, su relevancia frente a la problemática de los deslizamientos y la manera en que aporta a la solución propuesta. Esta organización facilita comprender el papel individual de cada componente y, al mismo tiempo, cómo su integración mediante lógica de fusión contribuye a la detección temprana y confiable de condiciones de riesgo.

## 4.1 Módulo de acelerómetro y giroscopio (MPU6050)
El módulo MPU6050 combina en un solo dispositivo un acelerómetro triaxial y un giroscopio triaxial, lo que permite medir tanto la aceleración como la velocidad angular en los tres ejes cartesianos. Estas mediciones posibilitan la detección de cambios en la inclinación y desplazamientos anómalos del terreno.\
\
En el contexto del sistema, el MPU6050 cumple una función crítica al proporcionar datos sobre posibles movimientos iniciales del suelo. Su uso, en conjunto con otros sensores, mejora la capacidad de detección al identificar variaciones en la estabilidad del terreno que podrían preceder a un deslizamiento. La información generada es procesada en tiempo real por el microcontrolador y utilizada en la lógica de fusión de datos.

## 4.2 Módulo de vibraciones

## 4.3 Módulo de detector de lluvia (análogo)

## 4.5 Integración y lógica de fusión de datos

La fortaleza del sistema radica en la integración de los diferentes módulos mediante una lógica de fusión de datos. Este enfoque permite combinar la información obtenida por los sensores para reducir la incertidumbre y generar resultados más confiables que los proporcionados por un único dispositivo de manera aislada.\
\
El microcontrolador procesa las lecturas y establece umbrales de riesgo basados en la correlación de variables como inclinación del terreno, vibraciones detectadas, presencia de lluvia y humedad acumulada en el suelo. Solo cuando se cumplen simultáneamente ciertas condiciones críticas, el sistema activa la alarma visual y sonora, minimizando así las falsas alertas y aumentando la confiabilidad en la detección de eventos reales