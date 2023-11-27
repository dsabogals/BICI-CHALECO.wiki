A través del desarrollo del proyecto se presentaron los siguientes desafíos:

1. Se realizo la primera selección de materiales, sin embargo, eran componentes muy costos y difíciles de conseguir por lo cual se decidió por cambiar el diseño original del chaleco a uno aun mas sencillo, modificar el diagrama tecnológico y redefinir componentes.

2. Desarrollo de la PCB mediante la herramienta KiCAD, se presentaron algunos errores y se hicieron correcciones para finalmente imprimir la placa.

![image2](https://github.com/dsabogals/BICI-CHALECO/assets/148975109/cd6990e4-a3ab-498a-8ded-d20bd4b233ae)
![image](https://github.com/dsabogals/BICI-CHALECO/assets/148975109/b567aac7-0661-4c00-bb68-68f7d9713ea6)

3. Se consiguió la mayoría de materiales correspondientes para la formación del circuito pero hubieron algunos componentes complicados de encontrar como los Jack del RJ9, se encontró un par de estos, sin embargo, se necesitaban cuatro por lo cual finalmente nos decidimos por soldar los cables directamente a la PCB.

![IMG_3839](https://github.com/dsabogals/BICI-CHALECO/assets/148975109/90a6ba91-4233-48ea-93ea-380bd0db1e2d)
![aaaa](https://github.com/dsabogals/BICI-CHALECO/assets/148975109/bce552df-40af-472d-8a20-2429613b13fb)

4. Se soldaron los componentes con algo de dificultad y cuidado, se pensó que se habían quemado las luces cuando simplemente las habíamos conectado al revés, al probar la programación únicamente encendía una parte pero luego se soluciono.

![ssssss](https://github.com/dsabogals/BICI-CHALECO/assets/148975109/bad9de4c-ef67-468e-af0c-6459cfa45c60)

5. La programación de los botones como queríamos resulto ser mas difícil de lo planeado por lo cual se cambio la idea inicial por la repetición del patrón de las luces una cantidad de veces especifica.

6. El código fue probado por otro ESP-32, cuando se fue a ingresar al ESP-32 soldado a la placa nos dimos cuenta que el Thonny no lo reconocía, se intento desoldar para cambiarlo sin embargo no se logro de ningún modo. El circuito fue trasladado a una protoboard.