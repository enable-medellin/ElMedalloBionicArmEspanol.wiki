# Introducción 

<img src="https://github.com/enable-medellin/El-Medallo-Bionic-Arm/blob/master/wiki_images/electronics%20outside%20forearm.JPG" width=700 align="middle">

Este documento cubre la preparación de todos los componentes electrónicos del brazo. Incluye un esquemático general de la electrónica del brazo como también una sugerencia detalla de diseño para la tarjeta principal del circuito.

Habilidades básicas electrónicas que debes tener:
- Soldar y desoldar componentes
- Pruebas de conexión usando un multímetro
- Incorporación de soluciones de aislamiento como pegamento, termoencogible y espuma

Si no te sientes en confianza para esto hay muchas guías en línea con recomendaciones para la buena práctica de soldadura de electrónicos. Puedes practicar soldando y desoldando pines a un PCB y uniendo cables.

# Esquemático

El circuito completo para el brazo robótico se muestra a continuación, los componentes serán referidos a como se muestran [aqui](https://github.com/enable-medellin/ElMedalloBionicArmEspanol/wiki/Lista-de-partes-V1). El conversor de voltaje de 6V es el [MP1584](https://didacticaselectronicas.com/index.php/fuentes-adaptadores/fuentes-variables/mini-fuente-voltaje-variable-alimentaci%C3%B3n-poder-suicheada-swicheada-regualdor-step-down-mp1584-detail). El conversor de voltaje de 5V es el [7805](https://www.adafruit.com/product/2164).

Nota: El microcontrolador especificado en el diagrama es un Arduino Uno, pero cualquier microcontrolador del estilo de un Arduino puede ser usado.

<img src="https://github.com/enable-medellin/El-Medallo-Bionic-Arm/blob/master/wiki_images/Documentation-CircuitDiagram.png" align="middle">

La fuente del diagrama de este circuito la puedes encontrar en [este archivo](https://github.com/enable-medellin/El-Medallo-Bionic-Arm/blob/master/wiki_images/Documentation-CircuitDiagram.cddx) and may be edited on [this website](https://www.circuit-diagram.org/editor/) en caso de ser necesario.

# Breadboarding
Recomendamos hacer un test de los servomotores, los sensores EMG y el arduino antes de empezar a soldarlo a una tarjeta. Puedes cargar el código usando estas [instrucciones](https://github.com/enable-medellin/RoboticArmV2Espanol/wiki/Carga-del-c%C3%B3digo).

### Preparación de los componentes
1. Establece el conversor de voltaje MP1584 a 6V
    1. Conecta la fuente de poder (2 baterías 18650) en las terminales "In+" e "In-".
    1. Conecta las puntas del multímetro en las terminales "Out+" y "Out-"
    1. Enciende el multímetro y colocalo en modo de medición de voltaje.
    1. Usa un destornillador (si no tienes uno puedes usar la punta de un cuchillo) para girar el tornillo en el conversor de voltaje.
    1. Revisa el voltaje de salida hasta que sea de 6.0 V. Reptie estos pasos hasta que esta condición sea satisfecha.
1. Solda los pines al Arduino Beetle o Nano

    Obtén una serie de pines en fila como los que se muestran a continuación y empuja cada segundo pin. Luego solda cada set de pins a los orificios del arduino como se indica a continuación.

    <img src="https://github.com/enable-medellin/El-Medallo-Bionic-Arm/blob/master/wiki_images/Documentation-Circuitry-HeaderPins.jpg" align="middle" height=200>
    <img src="https://github.com/enable-medellin/El-Medallo-Bionic-Arm/blob/master/wiki_images/Documentation-Circuitry-BeetlePins.jpg" align="middle" height=200>

1. Unidad de batería

    El modulo de batería consiste de:
    1. Un conector macho JST que va hacia la tarjeta
    1. Un fusible de 10A y un contenedor para montarlo (un micro fusible es preferible por su tamaño)

    Solda estas piezas como se muestra a continuación.

    <img src="https://github.com/enable-medellin/El-Medallo-Bionic-Arm/blob/master/wiki_images/Documentation-Circuitry-BatteryUnit.png" align="middle" height=300>

# Tarjeta del circuito
Este diseño está basado en los componentes y PCB que tuvimos disponibles en el momento. Tu objetivo durante la fabricación del circuito debe ser de obtener una dimensión de 40 mm x 40 mm x 12 mm (de espesor). Basando en la disponibilidad específica de tus piezas el diseño puede variar. El diseño recomendado es mostrado a continuación como nuestro prototipo final.

<img src="https://github.com/enable-medellin/El-Medallo-Bionic-Arm/blob/master/wiki_images/Documentation-Circuitry-PCB.png" width=800 align="middle">

<img src="https://github.com/enable-medellin/El-Medallo-Bionic-Arm/blob/master/wiki_images/circuit%20finalized.jpg" height=500 align="middle">

### Componentes a preparar
1. Ajustando los conectores de los servomotores
    1. Corta los cables en los servomotores de manera que sean de aproximadamente 6 cm de largo y sus puntas queden expuestas, puedes usar la herramienta con la que más cómodo te sientas.
    1. Une con estaño los extremos de los cables con soldadura
    1. Solda los cables a la tarjeta con un pin JST de 3 conexiones

    <img src="https://github.com/enable-medellin/El-Medallo-Bionic-Arm/blob/master/wiki_images/Documentation-Circuitry-CustomServo.jpg" height=300 align="middle">

1. Pelado de los cables para el EMG
    Vas a conectar a la tarjeta los pines JST macho y hembra que vienen con el sensor EMG
    1. Corta las puntas dejando aproximadamente 8 cm entre el corte y el conector JST macho. Deja las puntas expuestas
    1. Colocale estaño a las puntas para preparalas para soldarlas en la tarjeta.

1. Solda los interruptores
    Prepara ambos interruptores soldando un conector JST hembra a las dos terminales del interruptor

    <img src="https://github.com/enable-medellin/El-Medallo-Bionic-Arm/blob/master/wiki_images/Documentation-Circuitry-Switch.jpg" align="middle" height=300>

### Instrucciones
Para cada uno de estos componentes, asegúrate de que tengan aplicados previamente estaño (excepto el arduino) y luego conectalos a la tarjeta como se ha mostrado. A continuación está nuestro orden recomendado para soldar, esto ayuda a prevenir calentamiento excesivo de alguno de los electrónicos que son sensibles como el arduino y el regulador de 6V.
1. Solda los cables de EMG
1. Solda los conectores JST de los servomotores
1. Solda los conectores JST a la batería y al interruptor de energía
1. Solda las puntas libres de la batería y el interruptor el uno con el otro
1. Solda los cables de conexión entre los diferentes puntos de la tarjeta
1. Solda los resistores
1. Solda los chips de regulación de voltaje ( las líneas de 5V de 6V)
1. Solda el botón
1. Solda el arduino. Este debe ser el último componente soldado al PBC con el propósito de reducir el flujo de calor a través del circuito
1. Adhiere los reguladores a espuma
1. Prueba y calibra

### Consejos de fabricación para el circuito
- Inspecciona visualmente cada punto soldado para que sea consecuente con el esquemático, tamaño, apariencia y evitar cortocircuitos y daños residuales a los componentes y PCB; si cada junta soldada va a tener una apariencia sosa y globular, indicando continuidad cuestionable a lo largo de la conexión. Prolongadas aplicaciones de calor al PCB, los circuitos integrados y otros componentes pueden conllevar fallas en el circuito, y peligro potencial de incendio.
- Usa un multímetro para probar las conexiones (midiendo entre los contactos de resistencia) luego de crear cada punto de soldado. Esto puede retrasar el proceso de fabricación, pero te va a salvar de futuras preocupaciones haciendo pruebas y debug. Discontinuidades identificadas pueden ser corregidas inmediatamente en vez de tener que aplicar ingeniería inversa en caso de futuros problemas de funcionamiento.


