Prótesis biónica El Medallo V1.0 (Mayo de 2019)

> Este trabajo está bajo la licencia Creative Commons Attribution 4.0 International License. Para obtener más información, consulta el final de la página.

_El Medallo_ es la prótesis biónica de código abierto más barata del mundo, creada en eNABLE Medellín ahora llamado Humanos3D, el diseño mecánico del dispositivo es una variante del [Brazo Kwawu (hecho por Jacquin Buchanan)](http://ocltoolkit.h2020ibus.eu/product/kwawu-socket-design-external-affiliate-product). Puedes ver la historia de su creación en [youtube](https://www.youtube.com/watch?v=TpkXdN15b6Q).

<img src="https://github.com/enable-medellin/El-Medallo-Bionic-Arm/blob/master/wiki_images/Documentation-Rendering-BP.png" width="700" align="middle"> 

Nuestras características de diseño constan de 2 diferentes agarre, un agarre de pinza y un agarre de fuerza, cada una activada por un señales de un sensor EMG provenientes de 2 contracciones únicas de músculos. Estos 2 agarres son logrados alternando los tiempos de movimiento de 2 servomotores para controlar los dedos.

La construcción de esta prótesis se ve complicada en una primera instancia, sin embargo acá brindamos una guía paso a paso, cualquiera con experiencia en electrónica básica e impresión 3D puede hacerlo por sí mismo. El tiempo estimado de fabricación de principio a fin es de aproximadamente 80 horas. Si estás creando un ajuste personalizado de inserción, agrega otras 10 horas a la fabricación; esto puede tomar más tiempo si no estás familiarizado con fusion 360. Este estimado incluye la preparación de archivos, abastecimiento de las piezas, soldadura del circuito, calibración de los sensores EMG con el beneficiario y el ensamble. Este tiempo puede ser machos si necesitas alterar la prótesis para algún beneficiario en particular o si la prótesis no encaja en un primer intento.

Antes de empezar por favor lee cada uno de los articulo a continuación para entender el proceso completo de la fabricación del brazo biónico.

> Disclaimer: Esta prótesis sigue estando en desarrollo y tanto el dispositivo como la documentación está sujeta a cambios. No recomendamos esta prótesis a beneficiarios que pueden recibir y usar una prótesis mecánica tal como el Kwawu Arm sin modificaciones. El ajuste final de la prótesis y el entrenamiento del paciente debe ser completado por medio de una experiencia individual en prótesis médicas.

1. Preparación
    1. [Lista de partes](Lista-de-partes-V1) 
    1. [Recolección de información de beneficiario](https://github.com/enable-medellin/RoboticArmV2Espanol/wiki/Recolecci%C3%B3n-de-informaci%C3%B3n-de-beneficiario)
    1. [Preparación de archivos](Preparación-de-archivos-V1)
    1. [Inserción ajustada a la forma](https://github.com/enable-medellin/RoboticArmV2Espanol/wiki/Inserci%C3%B3n-ajustada-a-la-forma)
1. Fabricación
    1. [Impresión](https://github.com/enable-medellin/RoboticArmV2Espanol/wiki/Impresion)
    1. [Circuito](Circuito-V1)
    1. [Calibración del EMG](Calibración-de-EMG-V1)
    1. [Carga del código](https://github.com/enable-medellin/RoboticArmV2Espanol/wiki/Carga-del-c%C3%B3digo)
1. Ensamble
    1. [Ensamble del Kwawu Arm](https://github.com/enable-medellin/RoboticArmV2Espanol/wiki/Ensamble-del-Kwawu-Arm)
    1. [Ensamble de componentes mecatrónicos](Ensamble-de-componentes-mecatrónicos-V1)
1. Guía de usuario
    1. [Guía de usuario](https://github.com/enable-medellin/RoboticArmV2Espanol/wiki/Guia-de-usuario-Robotic-Arm-V2)

**Las personas que ayudaron a dar vida a este proyecto, sin ningún orden en particular:**

- Mark Walbran: Electrónica y programación, gestión de proyectos
- Mohith Mothukuri: Diseño de socket, electrónica
- Oliver Vogel-Reed: Modificaciones del brazo Kwawu, integración del sistema
- Brynmor Davis: Sensor de investigación y desarrollo del protocolo EMG para beneficiarios
- Ben Complin: Protocolo de calibración EMG y depuración de algoritmos
- Esteban Rojas: Asistente de impresión 3D
- Adam Armfield: Director de eNABLE Medellin
- Vincent Nguyen: Diseño del socket
- Elena Guss Tarazona: Trabajo CAD y montaje
- Natasha Pentin: Administración

> Este trabajo está bajo la licencia Creative Commons Attribution 4.0 International License. Para ver una copia de esta licencia, visite https://creativecommons.org/licenses/by/4.0/ o envíe una carta a Creative Commons, PO Box 1866, Mountain View, CA 94042, EE. UU.

> En lenguaje simple puedes:
> - Compartir: copie y redistribuya el material en cualquier medio o formato.
> - Adaptar - mezclar, transformar y construir sobre el material para cualquier propósito, incluso comercialmente.

> Bajo los siguientes términos:
> - Atribución - Debe otorgar el crédito apropiado, proporcionar un enlace a la licencia e indicar si los cambios fueron hechos. Puede hacerlo de cualquier manera razonable, pero de ninguna manera que sugiera que el licenciante respalda
usted o de su uso.
> - Sin restricciones adicionales - No puede aplicar términos legales o medidas tecnológicas que restrinjan legalmente a otros de hacer cualquier cosa que permita la licencia