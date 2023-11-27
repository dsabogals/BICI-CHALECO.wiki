## Código

Para la programación de los botones y las luces LED se usó el lenguaje de MycroPython, mediante el uso del modulo "machine" para controlar los pines de salida del microcontrolador y el módulo "neopixel" para poder programar las luces LED. <br><br> El código se basa en el uso de un bucle While true, el cuál estará evaluando continuamente los estados de los botones del chaleco, permitiendo así identificar que, cuando uno se active, éste enviará la señal al microcontrolador y a su respectivo LED, haciendo que se enciendan todos los LED de la señal uno por uno y se mantengan encendidos durante 20 segundos para finalmente ser apagados. A continuación el código y su estructura:

 ![Codigo PARTE1](https://github.com/murregoe/BICI-CHALECO/assets/148975109/70e7edb3-b3c8-43c5-89e4-bfc3b190b53b)!

[Codigo PARTE2](https://github.com/murregoe/BICI-CHALECO/assets/148975109/3f273386-88cc-49b4-a540-e3bc1f2ae61a)!

[Codigo PARTE3](https://github.com/murregoe/BICI-CHALECO/assets/148975109/adaad350-37f4-4f2b-9d7b-db92cad40b28)!

[Codigo PARTE4](https://github.com/murregoe/BICI-CHALECO/assets/148975109/fbb8dbb4-4d35-4257-a53b-f6ec5c94fb72)
<br><br>

Como pudimos ver en el código, dependiendo del pulsador que activemos, este hará que itere y prenda uno por uno los LED de su respectiva señal a encender, lo que mantendrá la señal activa durante 20 segundos y finalmente apagarse y volver a esperar que el usuario active otra señal, ahora bien, cabe recalcar que estas LED son programables, por ende, podemos aumentar o reducir el tiempo de encendido si el usuario lo desea y también cambiar el color de las señales y personalizarlas, esto abre infinitas posibilidades a albergar por los usuarios del BICI-CHALECO.
<br><br>

Link del código para personalización del usuario: [Codigo](https://github.com/dsabogals/BICI-CHALECO/blob/main/Programaci%C3%B3n/main.py)


