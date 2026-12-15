# P6: Localización de un robot usando el algoritmo de MonteCarlo adaptativo


El objetivo de esta práctica es lograr conocer, mediante el método de Montecarlo, la posición del robot.

<img width="1024" height="637" alt="Gemini_Generated_Image" src="https://github.com/user-attachments/assets/228046e3-1e44-4ecd-b78d-89decb1b4f0f" />


La idea principal es formar una primera generación de partículas y en función de las medidas del laser saber cuales son las más probables para formar una nueva generación a partir de ahí.


Profundizando ya en código, lo primero es  crear una primera generación de partículas (para ello se ha creado una función aparte para así poder reutilizarlo,como cuando tiene que crear partículas desde 0 por falta de creencia).  Estas partículas se forman de forma aleatoria en el interior de la casa y se verifican con la función creada "es_libre".

Después se leen las medidas del láser y la Odometría, guardando siempre la posición relativa del robot y mueve a su vez las partículas. Eso de "mover las particulas" se refiere a la función que se encarga de mover la misma distancia que se mueva el robot, leyendo la posiciñon de odometría del tick actual y del ticj anterior
