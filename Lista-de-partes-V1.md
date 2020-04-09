# Introducción
Este capítulo contiene una lista de partes y herramientas necesarias/recomendadas para el ensamble de el brazo _El Medallo_.

> Algunas partes de la documentación acá presentada fueron copiadas del pdf: "Printing and Assembly of Kwawu Arm 2.0 Socket Version" el cual fue escrito por Jacquin Buchanan, los archivos originales pueden encontrarse [aquí](http://ocltoolkit.h2020ibus.eu/product/kwawu-socket-design-external-affiliate-product).

## Resumen de los componentes clave
Estos son los principales componentes que se requieren para hacer un prototipo funcional de la prótesis, se requieren muchos más componentes pequeños que estos para construir un brazo que puedas entregarle a un beneficiario. Esto tiene simplemente el propósito de dar una idea de los componentes principales que van en la prótesis biónica.

 Imagen | Descripción
-----|---
![](https://github.com/enable-medellin/El-Medallo-Bionic-Arm/blob/master/wiki_images/Documentation-Part-Servo.jpg) | Servomotor  MG-996R.
![](https://github.com/enable-medellin/El-Medallo-Bionic-Arm/blob/master/wiki_images/Documentation-Part-Battery.jpg) | 2 baterías 18650 (Recomendamos 4 para que el beneficiario pueda cargar 2 mientras usa el otro par)
![](https://github.com/enable-medellin/El-Medallo-Bionic-Arm/blob/master/wiki_images/Documentation-Part-EMG.jpg) | Sensor OY Motion EMG
<img src =  "https://github.com/enable-medellin/RoboticArmV2/blob/master/wiki_images/Arduino-nano.jpg" width = "100"> | Arduino Nano
![](https://github.com/enable-medellin/El-Medallo-Bionic-Arm/blob/master/wiki_images/Documentation-Parts-MiscElec.jpg) | Elementos electrónicos varios. Si eres un aficionado a la electrónica puede que tengas varios de estos
![](https://github.com/enable-medellin/El-Medallo-Bionic-Arm/blob/master/wiki_images/Documentation-Part-BatteryCharger.jpg) | Cargador de batería
![](https://github.com/enable-medellin/El-Medallo-Bionic-Arm/blob/master/wiki_images/Documentation-Part-FishingLine.jpg) | 40-50 kg Línea de pesca trenzada con agarre entre 40-50 kg. Actúa como tendón artificial enlazando el servomotor con los dedos

# Herramientas necesarias
 Imagen | Descripción
-----|---
![alt][sandpaper] | Papel lija para pulir las partes después de ser impresas 
![alt][superglue] | Pegamento de cianoacrilato (CA), como el "Super pegante" para adherir el antebrazo y sellar los nudos del hilo de pesca. Resina epoxy de dos partes puede ser usada para ensamblar piezas del brazo.
![alt][phillips] | Destornillador Phillips para los tornillos del servomotor y otros tornillos. 
![alt][allen] | Llave hexagonal o destornillador Robertson. Elige dependiendo de si estás usando un tornillo de metal o un tornillo de impresión 3D. 
![alt][scissors] | Tijeras o un cuchillo afilado para cortar el sedal de pesca.
![alt][water] | Recipiente con agua caliente para termo-formar.
![alt][solder] | Cautin. Este necesita ser de buena calidad ya que los de menor precio tienden a calentarse demasiado y a dañar los componentes electrónicos. 
![alt][multi] | Multimetro. Requerido para ajustar correctamente el voltaje del regulador.
![alt][gluegun] | Pega caliente para asegurar los electrónicos. 
![alt][cutter] | Cortacables.
![alt][tape] | Cinta, esta se usa para marcar diferentes componentes y puede ser de utilidad.
![alt][shaving] | Kit de afeitadora. Si el beneficiario tiene gran cantidad de bellos en pequeñas áreas de su brazo, necesita ser afeitado para que el EMG funcione correctamente.

[sandpaper]:https://github.com/enable-medellin/El-Medallo-Bionic-Arm/blob/master/wiki_images/Documentation-Tool-Sandpaper.jpg
[superglue]:https://github.com/enable-medellin/El-Medallo-Bionic-Arm/blob/master/wiki_images/Documentation-Tool-Superglue.jpg
[phillips]:https://github.com/enable-medellin/El-Medallo-Bionic-Arm/blob/master/wiki_images/Documentation-Tool-Phillips.jpg
[allen]:https://github.com/enable-medellin/El-Medallo-Bionic-Arm/blob/master/wiki_images/Documentation-Tool-AllenKey.jpg
[scissors]:https://github.com/enable-medellin/El-Medallo-Bionic-Arm/blob/master/wiki_images/Documentation-Tool-Scissors.jpg
[water]:https://github.com/enable-medellin/El-Medallo-Bionic-Arm/blob/master/wiki_images/Documentation-Tool-Water.jpg
[solder]:https://github.com/enable-medellin/El-Medallo-Bionic-Arm/blob/master/wiki_images/Documentation-Tool-Solder.jpg
[multi]:https://github.com/enable-medellin/El-Medallo-Bionic-Arm/blob/master/wiki_images/Documentation-Tool-Multimeter.jpg
[gluegun]:https://github.com/enable-medellin/El-Medallo-Bionic-Arm/blob/master/wiki_images/Documentation-Tool-GlueGun.jpg
[cutter]:https://github.com/enable-medellin/El-Medallo-Bionic-Arm/blob/master/wiki_images/Documentation-Tool-WireCutter.jpg
[tape]:https://github.com/enable-medellin/El-Medallo-Bionic-Arm/blob/master/wiki_images/Documentation-Tool-Tape.jpg
[shaving]:https://github.com/enable-medellin/El-Medallo-Bionic-Arm/blob/master/wiki_images/Documentation-Tool-Razor.jpg

# Herramientas recomendadas
 Imagen | Descripción
---|---
![alt][file] | Lijador metálico plano , lijador metálico redndo , lijador metálico mixto; para pulir las piezas impresas.
![alt][toothpick] | Palillo dental o una punta desechable similar para esparcir el pegamento.
![alt][utilityknife] | Bisturí o navaja para pulir. Una navaja afilada ayuda a limpiar el "rizado" de las partes flexibles.
![alt][pliers] | Un par de pinzas de punta pueden ser útiles.
![alt][heatgun] | Una pistola caliente es muy útil para termo-formar. Y un par de guantes de cuero para manipular el plástico caliente (Esto reemplaza el recipiente con agua hirviendo).
![alt][plasti] | Vinilo líquido Plasti Dip. Pinto la punta de los dedos y la zona entera de agarre de la palma. Es durable cuando se usa con el tapaporos.
![alt][thread] | Una herramienta de roscado es de utilidad. Puedes calentar el tornillo de metal y usarlo para definir los conductos del plástico. Pero una "tapping tool" es para esto.  A thread Tap tool is handy. You can always heat a metal bolt and use it to clean the threads in the plastic. But a tapping tool is made to do this. Es posible que solo necesite unos pocos tamaños.
![alt][epoxy] | Epoxy de 2 partes, Cloroformo (para PLA) o Acetona (para ABS) para ensamblar las piezas del brazo si se imprimieron en dos partes
![alt][strippers] | Pela cables Este puede ser útil para ahorrar tiempo si tienes dificultad pelando un cable con el corta cables. 
![alt][goodsolder] | Estación de soldadura con temperatura ajustable.
![alt][solderstation] | Estructura para soldar, con ganchos para sostener los componentes, lupa, etc. 

[file]:https://github.com/enable-medellin/El-Medallo-Bionic-Arm/blob/master/wiki_images/Documentation-Tool-Files.jpg
[toothpick]:https://github.com/enable-medellin/El-Medallo-Bionic-Arm/blob/master/wiki_images/Documentation-Tool-Toothpick.jpg
[utilityknife]:https://github.com/enable-medellin/El-Medallo-Bionic-Arm/blob/master/wiki_images/Documentation-Tool-Knife.jpg
[pliers]:https://github.com/enable-medellin/El-Medallo-Bionic-Arm/blob/master/wiki_images/Documentation-Tool-Pliers.jpg
[heatgun]:https://github.com/enable-medellin/El-Medallo-Bionic-Arm/blob/master/wiki_images/Documentation-Tool-HeatGun.jpg
[plasti]:https://github.com/enable-medellin/El-Medallo-Bionic-Arm/blob/master/wiki_images/Documentation-Tool-Plasti.jpg
[thread]:https://github.com/enable-medellin/El-Medallo-Bionic-Arm/blob/master/wiki_images/Documentation-Tool-ThreadTap.jpg
[epoxy]:https://github.com/enable-medellin/El-Medallo-Bionic-Arm/blob/master/wiki_images/Documentation-Tool-Epoxy.jpg
[strippers]:https://github.com/enable-medellin/El-Medallo-Bionic-Arm/blob/master/wiki_images/Documentation-Tool-WireStripper.jpg
[goodsolder]:https://github.com/enable-medellin/El-Medallo-Bionic-Arm/blob/master/wiki_images/Documentation-Tool-GoodSolder.jpg
[solderstation]:https://github.com/enable-medellin/El-Medallo-Bionic-Arm/blob/master/wiki_images/Documentation-Tool-SolderStation.jpg
