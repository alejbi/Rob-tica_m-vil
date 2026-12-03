## Práctica 5: Mapa de rejilla probabilístico

La práctica consta de un robot que navega por el mapa de forma autónoma mientras va descubriendo y el mapa y explorando zonas nuevas.




<img width="1200" height="458" alt="1366_521" src="https://github.com/user-attachments/assets/aeced75b-3b68-4a84-a838-4cd764ed025c" />



Lo primero es cargar un mundo vacío, ya que no conocemos el mapa ni donde se encuentran los obstáculos, así que lo cargamos todos con valor de incertidumbre (color gris).
Con el mapa vacío vemos la posición relativa del coche, con ruido incluido con Odom. 
Después miramos los rayos del láser y recorremos los 360 que rodean al coche y vamos evaluando uno a uno mediante un bucle for para que vaya desde el laser 0 al 359.


En mi caso el robot es capaz de conocer la región que lo rodea a en un radio de 2 metros (poco más que el tamaño del robot), si el láser detecta un valor (que no sea infinito) y si es menor que 2 lo guarda como obstáculo; si no, es vía libre 



<img width="540" height="513" alt="WhatsApp Image 2026-12-03 at 18 17 31" src="https://github.com/user-attachments/assets/42d49312-0a5d-4547-a776-18d266088e28" />


Guarda hasta el punto del obstáculo o los dos metros y va pintando desde el centro del robot hasta ese punto.
La forma de pintar es recorrer cada dirección del láser en pequeños pasos de 0.1. Primero coge las coordenadas de ese punto y las lleva a coordenadas del mapa, se asegura que son coordenadas 
dentro del mapa y de que no sean obstáculos (pintadas a 0). Una vez que comprueba, calcula el logaritmo con probabilidad de casilla libre y se lo añade a la casilla para pintarla de blanco
y mueve el  0.1 para pintar el siguiente punto.

Con  las zonas que ha guardado como obstáculo, están guardadas en una lista que se pintan al final de los rayos, siguen la misma lógica de transformar los puntos... pero esta vez multiplican las casillas por la probabilidad con el logaritmo de obstáculo para que sea negro en el mapa.





Una vez que tenemos ya la forma de descubrir el mapa, ahora toca ver el movimiento.


Lo que haces es avanzar hasta que se encuentra con un obstáculo, mira si puede moverse a la derecha primero y sino va a la izquierda, girando el timepo necesario para que haga 90º, ese tiempo es 3,207 segundos si gira con velocidad angular de 0.5.


Para explorar zonas que no están pintadas lo que hace es mirar los láseres más allá de 2. Los láseres que ven esas zonas calcula la posición y si se encuentran con color de incertidumbre (gris),
en el caso de que sea una zona inexplorada gira 90º hacia esa dirección, solucionando así que no se quede dando vueltas de forma infinita



