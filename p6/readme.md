# P6: Localización de un robot usando el algoritmo de MonteCarlo adaptativo


El objetivo de esta práctica es lograr conocer, mediante el método de Montecarlo, la posición del robot.

<img width="1024" height="637" alt="Gemini_Generated_Image" src="https://github.com/user-attachments/assets/228046e3-1e44-4ecd-b78d-89decb1b4f0f" />


La idea principal es formar una primera generación de partículas y en función de las medidas del laser saber cuales son las más probables para formar una nueva generación a partir de ahí.


Profundizando ya en código, lo primero es **crear una primera generación de partículas** (para ello se ha creado una función aparte para así poder reutilizarlo,como cuando tiene que crear partículas desde 0 por falta de creencia).  Estas partículas se forman de forma aleatoria en el interior de la casa y se verifican con la función creada "es_libre".

Después se leen las medidas del láser y la Odometría, guardando siempre la posición relativa del robot y mueve a su vez las partículas. Eso de "**mover las particulas**" se refiere a la función que se encarga de mover la misma distancia que se mueva el robot, leyendo la posición de odometría del tick actual y del tick anterior y añadiendola a cada partícula (Se hace una lectura inicial para que en instante 0 tenga un Odom sobre el que comparar,siendo 0 sobre 0, misma distancia para evitar el error de leer un instante -1. A cada partícula se le añade un ruido ligero para que no sea exactamente igual y así cuando se aplique el método de montecarlo (tirar de la ruleta) con esa variación pueda llegar a parecerse más a la posición del robot deseada y poder generar más partículas parecidas posteriores.



Después de modificar las partículas comprueba que las nuevas generadas (con ruido) estén dentro de la casa.


Ya lo siguiente es medir los láseres de nuestro robot para así empezar a averiguar en que posición se encuentra. Medimos, de los 180 laseres que tiene, solo 20 equidistantes. Leer todos los láseres añade demasiada sobrecarga a la CPU porque compararía cada láser con cada partícula en cada iteración, si fueran 180 sería 180* n_partículas por iteración; así solamente es 20*n_partículas.  En mi caso 20*120.

A la hora de **comparar los láseres del robot con los de cada partícula**, lo que hace es coger el láser que detecta  una distancia y trasladarlo a cada posición de partícula.
Compara las dos y acumula el error. Después e eleva al cuadrado para que dé igual si el error es por exceso o por defecto, y para que un error grande cuente mucho más que varios pequeños. Al terminar el bucle, la veriable peso no es final: es la suma de los errores de los 20 rayos. Cuanto más pequeña, mejor encaja la partícula. Después normaliza entre los 20 rayos.




Antes de "tirar de la ruleta", lo que se hace es comprobar el peso de todas las partículas y se mira si cumple con un umbral mínimo para saber es si óptimo calcular con esa generación; si no se vuelven a crear de forma aleatoria,llamando a la función anteror de crear partículas.




Ya a la hora de **generar las partículas con la ruleta** lo que se hace es el sumatorio de todas (para saber hasta cuando generar el número aleatorio que hace de ruleta) y se tira de la ruleta tantas veces como partículas tenga (en mi caso es 120). Recorre las partículas sumando sus pesos, como si las colocaras una detrás de otra en la ruleta, cada una ocupando un trozo proporcional a su peso. La primera vez que lo acumulado alcanza el objetivo, esa es la partícula donde cayó la bola. Una partícula con mucho peso ocupa un trozo grande, así que cae mucho; una con peso casi 0 ocupa un trozo diminuto y casi nunca sale. La partícula elegida se le añade también un ruido para generar hijas que lpuedan llegar a parecerse en la siguiente tirada.  




Por último ya se muestran las partículas en el mapa y y se mueve el robot.


El **movimiento del robot** es un bump and go clásico para que navegue de forma autónoma sin chocarse mucho con las paredes.

Un problema que he tenido a lo largo de la práctica es a la hora de mostrar las partículas o entender las posiciones, ya que tenía que trasponer las posiciones para que así encajaran y tuvieran sentido con la imagen de la casa.


Ejemplo de funcionamiento:
Para poder visualizar mejor como se mueven las partículas he utilizado una frecuencia baja de 4 Hz, funciona también dejándolo predeterminado con 50 HZ pero no llega a apreciarse.

También se ve como crea nuevas generaciones aleatorias si no llegan las partículas al umbral de incertidumbre.


[Screencast From 2026-12-15 12-24-16.webm](https://github.com/user-attachments/assets/37495355-a6bc-4445-b3ea-3b64dfd2dc2a)




Video donde se ve como no lo encuentra al principio pero luego logra ubicarse:

Como es un método probabilístico no siempre a la primera se ubica, pero con el tiempo logra ubicarse


[Screencast From 2026-12-15 12-23-23.webm](https://github.com/user-attachments/assets/14d0cefb-f8a3-4d44-9edb-2c4907d4d3d1)




Video a 50 Hz para demostrar que funciona:



[Screencast From 2026-12-15 12-24-55.webm](https://github.com/user-attachments/assets/db051689-54ed-4a5a-86c8-cdee3c08533d)





También se ha probado a secuestrar el robot, haciendo que después de ubicarse y moverlo recalcule su nueva posición, en el video se muestra como se mueve y se recupera con el paso del tiempo.



[Screencast From 2026-12-17 11-35-20.webm](https://github.com/user-attachments/assets/ec6fc42e-aa9b-4850-a350-04f7fa07e4b8)

