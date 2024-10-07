Se ilustrarán las conexiones de la instrumentación usada y de los dispositivos de control al ordenador.
En primer lugar se muestra la conexión del generador de nanoamperios Keithley 236 y del voltímetro HP, para el caso del generador (dispositivo superior) se conecta un cable BNC propio del generador (encerrado en rojo) al puerto a la izquierda como se puede ver en la figura (NO sirven otros cables BNC debido al recubierto y la forma que tiene la conexión de la fuente) al terminal positivo, los otros dos terminales aledaños a este se usan para conexiones de aislamiento de campos eléctricos para los medidores de la fuente, luego a la derecha se conecta usando un cable con puerto banana (encerrado en negro) la tierra de la fuente. Por otro lado se interconectan tanto fuente como voltimetro con una cable GPIB-GPIB (cable blanco, encerrado en azul los dos terminales en la fuente y el voltimetro), el cual será conectado en serie encimando encima de uno de los dos puertos de este cable un cable GPIB-USB (cable negro, encerrado con un circulo verde), dicho cable es el que realiza el control sobre los dos instrumentos por medio de un ordenador, las conexiones a energía de ambos instrumentos se muestra en los cables encerrados con un circulo café:

![WhatsApp Image 2024-10-07 at 4 19 58 PM](https://github.com/user-attachments/assets/bd97c644-5130-4671-aa2e-d624ab12106e)

A continuación se muestra en la siguiente imagen la conexión de los sensores de temperatura PT100, se tienen un arduino (encerrado en un circulo azul) para realizar las comunicaciones con el ordenador por medio de un puerto USB y dos conversores seriales por separado para cada sensor (encerrados en circulos rojos), el conversor serial de la derecha con la etiqueta blanca recibe datos del sensor superior en el brazo mientras que la de la izquierda con la etiqueta azul recibe datos del sensor inferior en el brazo:

![WhatsApp Image 2024-10-07 at 4 23 11 PM (1)](https://github.com/user-attachments/assets/79b04274-0239-45f6-9e2e-209d4d6a6f68)

En la siguiente imagen se muestra la conexión del motor a pasos que mueve la banda en el brazo, de acá se resaltan dos conexiones, la del circulo rojo es el cable de poder para el motor, mientras que el cable encerrado en el circulo azul permite la comunicación del motor con el ordenador por medio del arduino:

![WhatsApp Image 2024-10-07 at 4 24 17 PM](https://github.com/user-attachments/assets/5fecf063-c8f9-41d3-8e80-558bc95333a3)

En la siguiente imagen se muestra el adaptador del cable de poder para el motor a pasos con sus caracteristicas:

![WhatsApp Image 2024-10-07 at 4 24 55 PM](https://github.com/user-attachments/assets/e2e6e56f-3236-4b61-8e79-9ad67ceb4cf2)


En las siguientes dos imágenes se muestra la conexión desde los puertos BNC, donde se ubican los elementos a medir, a los cables externos desde donde se mide y se energiza el componente, los cables se encuentran numerados del 1 al 3, siendo este orden equivalente en los puertos BNC de izquierda a derecha de forma ascendente:

![WhatsApp Image 2024-10-07 at 4 21 54 PM](https://github.com/user-attachments/assets/031bad75-56c3-4a0f-ae7a-8dfa3d944f02)
![WhatsApp Image 2024-10-07 at 4 21 22 PM](https://github.com/user-attachments/assets/e3112a7a-31fb-4362-88b9-6a2e858260b9)

En la siguiente imagen se tiene una visión frontal de la conexión usual al medir transistores con toda la instrumentación, en el circulo rojo se resaltan los dos puertos a usar para medir voltaje con el voltimetro desde el panel frontal, mientras que en el circulo azul se muestra la conexión a otra fuente de voltaje que se conectará al puerto de gate o de base dependiendo del elemento, cabe resaltar que esta fuente adicional al arreglo mostrado originalmente no está interconectada a los otros instrumentos además de que no se programó para los fines anteriormente usados.

![WhatsApp Image 2024-10-07 at 5 49 55 PM](https://github.com/user-attachments/assets/925a8da0-93cb-4f40-97e4-0eab261d31ea)

En la siguiente imagen se muestra el Dewar donde se introduce el nitrógeno íquido y se insertan los componentes por medio del brazo del banco de pruebas, dicho dewar antes de poder ser usado con estos fines debe de generarse vacio en su camara en la doble pared, para ello se usa una bomba la cual se conecta por medio de una manguera como se puede ver en la conexión encerrada en el circulo rojo, para poder nivelar el vacio en la camara de doble pared se ajusta la tuerca que se encuentra al lado de la conexión de la manguera:

![WhatsApp Image 2024-10-07 at 4 28 17 PM](https://github.com/user-attachments/assets/903d5157-8afd-4fae-9ccf-145779bcaa27)
 
A continuación se muestra la bomba que genera el vacío en el Dewar, la bomba que se ha usado hasta el momento se enciende por medio de un interruptor que se encuentra en su cable a poder, una vez prendida la bomba se debe de esperar al menos 10 minutos para asegurar que se tiene la zona de vacío en el Dewar:

![WhatsApp Image 2024-10-07 at 4 28 24 PM](https://github.com/user-attachments/assets/f4a0a57a-8551-4e9f-b951-31e180b9b2b6)

Lo que se muestra a continuación unos interruptores de contacto ubicados al inicio y final de carrera para la banda, estos sensores NO tienen conexión y no cumplen un papel en la conexión propuesta en este texto ni en su programación:

![WhatsApp Image 2024-10-07 at 4 25 48 PM (1)](https://github.com/user-attachments/assets/0370d0a4-4dea-4a85-8a20-31006f7e013b)
![WhatsApp Image 2024-10-07 at 4 25 57 PM](https://github.com/user-attachments/assets/6b257a43-7902-43c6-b49d-60ec51a8d8ea)



