# Sistema de detección de gases con notificación en ThingSpeak usando GPRS Shield

# Introducción
Los equipos de detección de gases son productos de tecnología de seguridad y son utilizados preferentemente para proteger a las personas y asegurar la seguridad de un lugar determinado. Los sistemas de detección de gases están dedicados a detectar concentraciones de gas peligrosas, para activar alarmas y contramedidas antes de que se pueda producir una situación peligrosa para las personas, instalaciones y medioambiente.
# Resumen
El proyecto consiste en detectar concentraciones de gases peligrosos en un lugar determinado antes que puedan tener consecuencias dramáticas en bienes y personas.
Se logra detectar los gases mediante la implementación de un sistema de detección de gases con su respectiva envió de información a la plataforma ThingSpeak. Dentro de la plataforma se mostrara información gráfica de los datos para su respectivo análisis de los mismos.
Usamos dos sensores de gases de la familia MQ: el MQ-135 y el MQ-2. Cada uno de estos sensores nos permitirá detectar las concentraciones de gases. Una vez detectados se enviara esa información a la plataforma ThingSpeak para mediante esta mostrar gráficos en función de estos datos.
Si las concentraciones de gases son altas entonces se enviara un mensaje de texto al celular de la persona encargada de esa instalación o lugar, para alertarlo de las altas concentraciones y evitar daños ya sea a personas o a bienes.
Para enviar la información a ThingSpeak y enviar el mensaje de texto usamos el GPRS Shield.
# Materiales
## Arduino UNO
Arduino es la plataforma de desarrollo de proyectos en electrónica y robótica más utilizada a nivel mundial, esto debido a su facilidad de aprendizaje y uso, abundante documentación y múltiples aplicaciones. Arduino Uno R3 es una tarjeta de desarrollo que utiliza el microcontrolador ATmega328P (Atmel), es la versión más recomendada para iniciarse en esta plataforma.
Arduino Uno R3 posee 14 entradas/salidas digitales (6 pueden usarse como PWM), 6 entradas analógicas, un resonador cerámico de 16 MHz, conexión USB, conector de alimentación, conector ICSP y un botón de Reset. La tarjeta contiene todo lo necesario para el funcionamiento del microcontrolador; basta conectarlo al puerto USB o alimentarlo con una fuente de voltaje continuo o una batería para empezar a usarlo.
### Especificaciones técnicas
* Microcontrolador:  ATmega328P
* Chip USB: ATmega16U2
* Voltaje de Operación: 5V
* Voltaje de alimentación: 6-20V (7-12V recomendado)
* Pines digitales I/O:  14 (6 salidas PWM)
* Entradas analógicas: 6 
* Corriente máxima entrada/salida: 40mA
* Memoria flash: 32K
* Memoria SRAM: 2K
* Memoria EEPROM: 1K
* Velocidad de reloj: 16Mhz
![](https://firebasestorage.googleapis.com/v0/b/pagina-personal-73696.appspot.com/o/arduino.jpg?alt=media&token=c5bf1b00-eef8-45d6-b995-64791427d6f0)
## Sensor de gas MQ-2
Este es un sensor muy sencillo de usar, ideal para medir concentraciones de gas natural en el aire. Puede detectar concentraciones desde 300 hasta 10000 ppm.
El módulo posee una salida analógica que proviene del divisor de voltaje que forma el sensor y una resistencia de carga. También tiene una salida digital que se calibra con un potenciómetro, esta salida tiene un Led indicador. 
La resistencia del sensor cambia de acuerdo a la concentración del gas en el aire.
El MQ-2 es sensible a LPG, i-butano, propano, metano, alcohol, hidrogeno y humo.
### Especificaciones técnicas
* Voltaje de Operación: 5V DC
* Respuesta rápida y alta sensibilidad
* Rango de detección: 300 a 10000 ppm
* Gas característico: 1000ppm, Isobutano
* Resistencia de sensado: 1KΩ 50ppm Tolueno a 20KΩ in
* Tiempo de Respuesta: ≤ 10s
* Tiempo de recuperación: ≤ 30s
* Temperatura de trabajo: -20 ℃ ~ +55 ℃
* Humedad: ≤ 95% RH
* Contenido de oxigeno ambiental: 21%
* Consume menos de 150mA a 5V.
![](https://firebasestorage.googleapis.com/v0/b/pagina-personal-73696.appspot.com/o/mq2.jpg?alt=media&token=dd36be10-458a-47f8-a57d-e82d7d7d967f)
## Sensor de gas MQ-135
Este sensor de control de calidad de aire es usado para la detección de contaminación en el medio ambiente, por lo general es implementado en circuitos de control como alarmas en las casas, sitios donde se desea prevenir altos niveles de contaminación a nivel aeróbico como industrias que manejan compuestos químicos que pueden ser nocivos también para la salud, especialmente en equipos controladores de calidad de aire en edificios/oficinas.
Este sensor se encarga de la detección de concentración de gas en diversos porcentajes, tal y como los son sus análogos MQ-3/4/5. La señal de salida que proporciona el MQ-135 es dual, de carácter analógico y digital. Respecto a la señal analógica proporcionada, esta viene a ser directamente proporcional al incremento de voltaje. La señal digital, esta presenta niveles TTL por lo que esta señal puede ser procesada por un microcontrolador.
### Especificaciones técnicas
* Voltaje de operación: 5V DC
* Corriente de operación: 150mA
* Potencia de consumo: 800mW
* Tiempo de precalentamiento: 20 segundos
* Resistencia de carga: Potenciómetro (Ajustable)
* Detección de partes por millón: 10ppm~1000ppm
* Concentración detectable: Amoniaco, sulfuro, benceno, humo
* Concentración de oxígeno: 2%~21%
* Humedad de operación: <95%RH
* Temperatura de operación: -20°C~70°
![](https://firebasestorage.googleapis.com/v0/b/pagina-personal-73696.appspot.com/o/mq135.jpg?alt=media&token=9906fa03-3ca3-4b06-979f-8093715cc6ca)
## GPRS Shield
El GPRS Shield incluye todas las piezas necesarias para conectar directamente a Arduino el módulo celular SIM900. Esta shield trabaja en las bandas de 850/900/1800/1900MHz permitiendo añadir fácilmente SMS, GPRS a tu Arduino. Todo lo que se necesita para agregar funcionalidad celular es una tarjeta SIM  y se puede empezar a enviar mensajes, realizar llamadas, entre otros.
El Shield incluye antena SMA.
### Especificaciones técnicas
* Quad-Band 850/ 900/ 1800/ 1900 MHz
* GPRS multi-slot class 10/8
* GPRS mobile station class B
* Compliant to GSM phase 2/2+
* Trabaja solo con Tecnología 2G (en Perú movistar, Claro y Entel)
* Class 4 (2 W @850/ 900 MHz)
* Class 1 (1 W @ 1800/1900MHz)
* Control via comandos AT (GSM 07.07 ,07.05 and SIMCOM enhanced AT Commands)
* Voltaje de Operación: 5V
* Bajo consumo de corriente: 1.5mA(sleep mode)
* Temperatura de operación: -40°C to +85 °C
* Conector miniplug para audifono y micrófono
![](https://firebasestorage.googleapis.com/v0/b/pagina-personal-73696.appspot.com/o/gprshield.jpg?alt=media&token=ee89fba0-ae7d-4476-9b1e-b81fc0d7c6cd)
## Protoboard
El Protoboard sirve para probar circuitos sin tener que fabricar un PCB, cuenta con 4 líneas de energía, 63 columnas y 10 filas para un total de 830 puntos.
Todos los pines están espaciados por un estándar de 0,1". Los dos conjuntos de cinco filas están separadas por aproximadamente 0,3", perfecto para integrados tipo DIP. La Junta acepta cables en el rango de 29-20AWG, para mejores resultados utilizar el cable especial para protoboard. Posee un auto-adhesivo en la parte posterior. Pueden conectarse varios protoboards juntos
### Especificaciones técnicas
* Contactos de bronce fosforoso y níquel plata
* Vida útil de más 10.000 inserciones
* Soporte en plástico ABS
* Plegable y Expandible– Se ponen uno al lado de otro por 3 encastres.
* 100mils de separación estándar.
* Compatible con las fuentes para protoboard
* Dimensiones: (16.5 x 5.5 x 0.8 cm)
![](https://firebasestorage.googleapis.com/v0/b/pagina-personal-73696.appspot.com/o/protoboard.jpg?alt=media&token=7a42eefd-4c20-4ec5-b70f-355f28f14a85)
## Led
Los leds agregan siempre un toque llamativo a nuestros proyectos. Este modelo de led tiene la cubierta difusa, por lo que la luz se difumina por casi todo el led, logrando un efecto más agradable a la vista. Ideal para trabajar con Arduino y Protoboard.
Estos leds están disponibles en 5 colores: Blanco, Azul, Rojo, Verde y Ambar.
No pueden faltar en tu laboratorio de electrónica, los puedes utilizar como indicadores, para carteles, cubos led y un sin fin de aplicaciones.
### Especificaciones técnicas
* Voltaje de Operación: Rojo:1.8V/Verde:2.25V/Azul:3.0V
* Luminosidad: (R:800,G:4000,B:900) mcd
* Ángulo de visión: 20º
* Diámetro: 5mm
* Temperatura de trabajo: -40ºC hasta 70ºC
![](https://firebasestorage.googleapis.com/v0/b/pagina-personal-73696.appspot.com/o/led.jpg?alt=media&token=5fd5e870-9c46-42cb-bc3c-ec9cb3fa25ff)
## Diseño del Circuito
## Fotografías del Proyecto Implementado
![](https://firebasestorage.googleapis.com/v0/b/pagina-personal-73696.appspot.com/o/proye1.jpg?alt=media&token=02e2446b-defa-43e9-bced-6dbfb7b0377a)
![](https://firebasestorage.googleapis.com/v0/b/pagina-personal-73696.appspot.com/o/proye2.jpg?alt=media&token=84ec663a-2806-4a25-9f23-fad44305fd22)
![](https://firebasestorage.googleapis.com/v0/b/pagina-personal-73696.appspot.com/o/proye3.jpg?alt=media&token=19c90e61-7231-41b6-85a4-089f032426a8)
![](https://firebasestorage.googleapis.com/v0/b/pagina-personal-73696.appspot.com/o/proye4.png?alt=media&token=8504246f-7efd-4ae8-a991-d2cf09f9cb7a)
 