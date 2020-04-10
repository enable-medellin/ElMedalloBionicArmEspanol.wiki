# Introducción
Este capítulo cubre la calibración EMG sensor-beneficiario. La calibración tiene como objetivo encontrar la posición ideal para los sensores, si es posible eliminando cualquier falso positivo del ruido de los alrededores u otros movimientos cotidianos o señales falsos negativos debido a un umbral de disparo bajo. Este proceso puede tomar de 20 minutos en adelante, dependiendo de la actividad muscular eléctrica del beneficiario. Sin embargo, si esta actividad es pobre, sigue con el proceso, ya que al final valdrá la pena lograr el agarre correcto y deseado. Este documento asume ya que tienes el [circuito](https://github.com/enable-medellin/ElMedalloBionicArmEspanol/wiki/Circuito-V1) completado.

## Revisión general del código
Este diagrama de flujo describe el flujo del algoritmo de detección para un sensor (escrito por Bryn Davies), sin embargo, el código EMG que se cargará (editado por Mark Wallbran y Ben Complin) para la detección EMG contiene el mismo flujo para dos sensores.

![flow diagram detection algorithm](https://github.com/enable-medellin/El-Medallo-Bionic-Arm/blob/master/wiki_images/flow%20diagram%20of%20algo.jpg)

A continuación hay un diagrama de flujo del código de calibración del sensor-beneficiario en Octave, mostrando el proceso para un sensor, sin embargo, el código completo de calibración es para dos sensores que siguen el mismo flujo.

![Flow diagram of calibration code](https://github.com/enable-medellin/El-Medallo-Bionic-Arm/blob/master/wiki_images/flow%20diagram%20for%20calibration%20cod.jpg)

# Preparación
_A realizar antes de la llegada del beneficiario_
## Software requerido
* [Arduino IDE](https://www.arduino.cc/en/Main/Software)
* Librería Arduino: [Open Source Filters Package](https://github.com/JonHub/Filters) (haz clic en el enlace y busca en google cómo descargar librerías de arduino)
* Microsoft Excel
* [Octave(GUI)](https://www.gnu.org/software/octave/)
* [PuTTY](https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html)

## Hardware necesario
* El circuito previamente ensamblado
* Cable micro-USB
* 2 Sensores [OYMotion]((https://github.com/enable-medellin/El-Medallo-Bionic-Arm/wiki/The-OYMotion-EMG-Sensor)
* Kit de afeitar

## Carga del código
1. Abre el [código completo](https://github.com/enable-medellin/El-Medallo-Bionic-Arm/blob/master/full_release_v1/full_release_v1.ino) en el IDE de Arduino
2. Elige las banderas adecuadas en el código (aquí están en el orden en el que aparecen en el código):
      * `boolean EMGDebugging = 1;`
      * `boolean lockSwitchDebugging = 0;`
      * `boolean buttonFlag = 0;`
      * `boolean motorFlag1 = 0;`
      * `boolean motorFlag2 = 0;`
      * `boolean sensorType = 1;`
      * `boolean sensorType2 = 1;`
      * `int sensorFlag = 1;`
      * `int sensorFlag2 = 2;`*

_*Establece Sensor Position: 0 para no usarlo, 1 para bícep y 2 para antebrazo. Sin embargo, algunos beneficiarios pueden no tener suficiente actividad muscular en estas áreas y los sensores requerirán diferentes posiciones, como en el área pectoral. Estos nombres de las posiciones son la combinación más común, si está disponible. Sin embargo, son solo nombres y pueden cambiarse para adaptarse al beneficiario. Si se cambia la posición del sensor, sigue el protocolo, reemplazando la posición inicial, por ejemplo antebrazo, con la nueva posición a pectoral, cada vez que aparezca._

3. Conecta el cable micro-USB al Arduino y en el puerto COM de elección
4. En el IDE, bajo herramientas, elige la tarjeta como "Arduino Leonardo" en caso de ser un Arduino Beetle o "Arduino Nano" en caso de ser Arduino Nano.

_**Si tu computador no está detectando el Arduino, trata todas las posibles combinaciones de puerto COM con el cable USB. Si esto falla are el Administrador de tareas dando clic derecho en "Mi computador" y selecciona el panel de control. Mira en la opción Puertos (COM & LPT). Debes ver un puerto abierto llamaddo "Puerto Serial USB". Da clic derecho en esta ocpción y escoge "Actualizar software de Driver", luego trata de nuevo._

5. Presiona cargar y espera un mensaje en la esquina inferior izquierda que avise que el código ha sido cargado.

## Conexión de los sensores
1. Conecta el Sensor 1 a tierra (GND), 5V y su conexión serial A0. Con cinta de enmascarar y un lapicero marca un "1".
1. Conecta el Sensor 1 a tierra (GND), 5V y su conexión serial A0. Con cinta de enmascarar y un lapicero marca un "2".

Una foto de ejemplo se muestra a continuación:
![EMG Debugging Setup](https://github.com/enable-medellin/El-Medallo-Bionic-Arm/blob/master/wiki_images/Sensor%20Debugging%20Setup.jpg)


# Funcionalidad inicial del sensor y posicionamiento
_Para ser realizado una vez sobre usted mismo antes de la llegada del beneficiario y sobre el beneficiario al llegar_
1. Haz que el beneficiario se sienta como en casa y explica que esta es una prueba para calibrar la actividad muscular eléctrica a los sensores que controlarán el agarre de El Medallo.
2. Pídele al paciente que contraiga sus bíceps de manera cómoda pero fuerte, con el menor movimiento posible de las extremidades. Observa la posición con la mayor contracción muscular a través del tacto y la vista. Repitelo si es necesario.
3. Coloca el Sensor 1 en ese punto, con el cable de audio fluyendo hacia abajo del brazo, y asegura con la correa elástica ajustable provista.
4. Pídele al paciente que contraiga su antebrazo de manera cómoda, pero fuerte, con el menor movimiento posible de las extremidades. Observe la posición con la mayor contracción muscular a través del tacto y la vista. Repitelo si es necesario.
5. Si esta posición está cubierta de pelo, afeítala.
6. Coloca el Sensor 2 en ese punto, con el cable de audio fluyendo hacia abajo del brazo, y asegura con la correa elástica ajustable provista.
![attaching sesnsors](https://github.com/enable-medellin/El-Medallo-Bionic-Arm/blob/master/wiki_images/applying%20sensors%20.jpg)
7. En el IDE de Arduino, debajo de las herramientas, abre el 'Serial Plotter' y espera 30 segundos a que se establezca la señal. Debería verse así (no te preocupes por la señal azul superior más grande que se ve similar):

![Clean, flat EMG signal viewed in the serial plotter](https://github.com/enable-medellin/El-Medallo-Bionic-Arm/blob/master/wiki_images/clean%20emg%20signal.jpg) 

Si lo hace, no hay ruido no deseado y puede omitir los pasos 7 y 8.

8. Si el Serial Plotter no se ve así y en su lugar se ve similar a la captura de pantalla a continuación, hay una señal ruidosa proveniente de alguna parte.

![Noisy EMG signal when it is supposed to be flat](https://github.com/enable-medellin/El-Medallo-Bionic-Arm/blob/master/wiki_images/messy%20EMG%20signal.jpg)

9. Primero verifica la conexión entre la piel y el sensor EMG. Si hay buen contacto, entonces este no es el problema. Es muy probable que el ruido provenga de un problema de conexión. Por lo tanto, asegúrese de que todos los cables y cables de audio Jack estén conectados correctamente.

_***Si sostener los cables en un lugar representa una reducción significativa del ruido mostrado, deben ser reemplazados._

10. Al observar el Serial Plotter, pídele al beneficiario que contraiga su bícep con comodidad pero fuerte, pero con la menor movimiento de la extremidad como sea posible, espera por dos segundos y haz lo mismo para el antebrazo. Debe verse la señal más o menos así****:

![EMG signal after contraction at sensor 1 and then sensor 2, as viewed in the serial plotter](https://github.com/enable-medellin/El-Medallo-Bionic-Arm/blob/master/wiki_images/signal%20from%20sensor%201%20and%202.jpg)

_****Sin embargo, esta es una señal proveniente se un voluntario con un brazo funcional, de manera que la señal del beneficiario debe ser más débil._

Las señales tomadas por el Sensor 1 y el Sensor 2 se muestra a continuación en las ondas azul y rosa respectivamente. Las ondas naranja y negra son respectivamente las formas de señal transitoria del EMG (rectificadas y removidas del fondo). Enfocate en identificar las formas de onda naranja y negra, fuera de todo ruido, estas son las más importantes

11. Toma una foro de las posiciones del sensor.

# Calibración
1. Abre PuTTY
2. En la ventana de configuración se sesión, elige serial, define el puerto COM correctamente (si no estás seguro revisa en herramientas en el Arduino IDE) y coloca la velocidad a 38400.

![PuTTY configuration initial screen where the COM port, serial and rate can be selected. Also where the settings are named and saved in step 4](https://github.com/enable-medellin/El-Medallo-Bionic-Arm/blob/master/wiki_images/PuTTY%20photo%201cropped.jpg)

3. En la parte izquierda de la pantalla, abre las opciones de ingreso. Elige "All Session output" y luego da clic en buscar, luego elige la ubicación apropiada para guardar tu archivo y nombralo "DataSet1".

![PuTTY screen two where the logging settings are set and the data name and folder is selected](https://github.com/enable-medellin/El-Medallo-Bionic-Arm/blob/master/wiki_images/PuTTY%20photo%202cropped.jpg)

