## Diagramas de flujo

Para comenzar con la planificación de nuestro proyecto, hemos decidido elaborar un diagrama de flujo que represente en términos algorítmicos las acciones que el BICI-CHALECO será capaz de hacer mediante una serie de comandos que el usuario ingrese.
![Diagrama en blanco](https://github.com/murregoe/BICI-CHALECO/assets/148975109/dab7b982-0eff-4e25-b4ea-595808279e17)




## Código

Para la programación de los botones y las luces LED se usó el lenguaje de MycroPython, mediante el uso del modulo "machine" para controlar los pines de salida del microcontrolador y el módulo "neopixel" para poder programar las luces LED. <br><br> El código se basa en el uso de un bucle While true, el cuál estará evaluando continuamente los estados de los botones del chaleco, permitiendo así identificar que, cuando uno se active, éste enviará la señal al microcontrolador y a su respectivo LED, haciendo que se enciendan todos los LED de la señal uno por uno y se mantengan encendidos durante 20 segundos para finalmente ser apagados. A continuación el código y su estructura: ![Codigo PARTE1](https://github.com/murregoe/BICI-CHALECO/assets/148975109/70e7edb3-b3c8-43c5-89e4-bfc3b190b53b)![Codigo PARTE2](https://github.com/murregoe/BICI-CHALECO/assets/148975109/3f273386-88cc-49b4-a540-e3bc1f2ae61a)![Codigo PARTE3](https://github.com/murregoe/BICI-CHALECO/assets/148975109/adaad350-37f4-4f2b-9d7b-db92cad40b28)![Codigo PARTE4](https://github.com/murregoe/BICI-CHALECO/assets/148975109/fbb8dbb4-4d35-4257-a53b-f6ec5c94fb72)
<br><br>

El código por si lo quieres descargar: <br> <br> https://github.com/dsabogals/BICI-CHALECO/blob/main/Programaci%C3%B3n/main.py


