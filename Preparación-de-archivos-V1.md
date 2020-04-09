# Introducción

Este documento te va a guiar por el proceso de usar OpenSCAD para escalar y hacer archivos STL imprimibles para El Medallo. Debes tener las medidas requeridas del beneficiario de la sección [Recolección de información de beneficiario](https://github.com/enable-medellin/RoboticArmV2Espanol/wiki/Recoleccion-dei-informacion-de-beneficiario). Este documento no cubre como hacer un ajuste de inserción a la forma usando Fusion 360, esto lo puedes encontrar en esta [guía](https://github.com/enable-medellin/RoboticArmV2Espanol/wiki/Inserci%C3%B3n-ajustada-a-la-forma)

> La mayoría de la documentación aquí presentada es copiada del pdf: "Using OpenSCAD to Render Kwawu Arm 2.0 - Socket_Version" que fue escrito por Jacquin Buchanan, los archivos originales los puedes encontrar [aqui](http://ocltoolkit.h2020ibus.eu/product/kwawu-socket-design-external-affiliate-product).

# Descarga de archivos

Todos los archivos necesarios pueden ser tomados de nuestro [google drive](https://drive.google.com/open?id=1ghoaJCVFFuuzt6SiooPEqW8GdD1JRBO4), el archivo que necesitas se llama "OperSCAD Files.zip". Las demás carpetas pueden ser ignoradas, estas son para el desarrollo continuo de El Medallo dentro de la comunidad de e-NABLE y no es necesario  para el ensamble.

# Descarga e instalación de OpenSCAD

1. Para descargar e instalar OpenSCAD necesitas la ultima foto de desarrollo para poder utilizar las características de personalización. A diferencia de la antigua versión estable que tiene un icono de programación amarillo, la imagen de desarrollo tiene un icono azul. Lo puedes encontrar aquí: [http://www.openscad.org/downloads.html#snapshots](http://www.openscad.org/downloads.html#snapshots)
1. Una vez instalado OpenSCAD, abre el archivo “El_Medallo_1.0_Prosthetic_Arm.scad”
1. Ve al menú de preferencias "Preferences menu", y en la sección de propiedades "Features" asegúrate que la opción "Customizer" está habilitada (solo tienes que hacerlo una vez)

    <img src="https://github.com/enable-medellin/El-Medallo-Bionic-Arm/blob/master/wiki_images/Documentation-FilePreperation-OpenSCAD1.jpg" width="500"> 

1. Desmarca la opción "Hide Customizer" en el menú de vista para mostrar el UI de personalización a la derecha.

    <img src="https://github.com/enable-medellin/El-Medallo-Bionic-Arm/blob/master/wiki_images/Documentation-FilePreperation-OpenSCAD2.jpg" height="500"> 

1. En el menú de personalización al lado derecho, da click en la pequeña flecha negra para desplegar los parámetros. Asegúrate de que "Automatic Preview" y "Show Details" estén ambos seleccionados.

    <img src="https://github.com/enable-medellin/El-Medallo-Bionic-Arm/blob/master/wiki_images/Documentation-FilePreperation-OpenSCAD3.jpg"> 

1. Presiona el botón de previsualización "Preview button" (F5) para obtener una rápida vista (no debería ser necesario si "Automatic Preview" está habilitado)

    <img src="https://github.com/enable-medellin/El-Medallo-Bionic-Arm/blob/master/wiki_images/Documentation-FilePreperation-OpenSCAD4.jpg"> 
   
Deberías ver una previsualización de la falma en la ventana principal como se ve a continuación:

<img src="https://github.com/enable-medellin/El-Medallo-Bionic-Arm/blob/master/wiki_images/Documentation-FilePreperation-OpenSCAD5.jpg"> 

Si el objeto es muy grande o pequeño, presiona el botón "View all"

<img src="https://github.com/enable-medellin/El-Medallo-Bionic-Arm/blob/master/wiki_images/Documentation-FilePreperation-OpenSCAD6.jpg"> 

Ahora estás listo para establecer todos los parámetros de dimensión y escalado. Una vez los hayas configurado requieres renderizar cada pieza y guardarla en un archivo STL.

# Parámetros de dimensión

Ingresa las medidas del beneficiario como parámetros varios en la barra lateral en "Customizer Parameters".

<img src="https://github.com/enable-medellin/El-Medallo-Bionic-Arm/blob/master/wiki_images/Documentation-FilePreperation-OpenSCAD7.jpg" height="500"> 

### Pieza
Solo una parte puede ser previsualizada, y/o renderizada a la vez

### Izquierdo o derecho
(Left Right) Selecciona cuál brazo vas a hacer, izquierdo o derecho.

### Longitud del brazo, circunferencia del antebrazo y circunferencia del bícep:
(Arm Length, Forearm Circumference, Bicep Circumference) Todas son directamente de las medidas de la sección anterior. Aunque estas opciones pueden tener cualquier número, es preferible que las cuatro barras deslizables estén un poco alineadas verticalmente. Si estas no se alinean verticalmente, es probable que el brazo tenga una forma no natural. Esto quiere decir que vas a tener la mano de un niño con el brazo de un adulto o viceversa. La longitud del brazo no debe ser mayor a 255 para que todos los componentes se ajusten adecuadamente.

### Espesor del relleno
(Padding thickness) Selecciona un espesor para el relleno que va a ser usado apra alinear el brazalete (cuff) al antebrazo. Este espesor va a contribuir a la circunferencia en general del antebrazo y el brazalete.
> Para El Medallo hemos encontrado que para hacer encajar el muñón y los electrónicos al socket tuvimos que alargar la circunferencia del antebrazo e incrementar la el espesor del relleno. Para compensar esta configuración, escala la mano entre un 80% - 90% para hacer que la mano luzca normal.

###  Escala adicional de la mano
Este parámetro permite escalar la mano por encima o por debajo de la escala normal del brazo. Esto a veces es necesario si el beneficiario tiene un brazo particularmente más grande, o lo contrario, un brazo pequeño con manos más grandes. Si se deja el brazo al 100% va a tener una transición cómoda hacia la mano. Si esta escala es menor al 100% va a haber un borde en la muñeca ya que esta va a ser más grande que la mano. Si está por encima del 100% va a haber un borde pronunciado dado que la mano es más grande que el brazo.

### Partes de la mano
(Arm pieces) El antebrazo puede imprimirse en una o dos piezas. Si es impresa en más de una pieza vas a requerir pega para unir las piezas como epoxy o super pegante. La única razón para usar más de una pieza es para que se ajuste al tamaño de la cama de tu impresora. Para tener una idea si la parte va a caber en tu impresora, puedes previsualizarla específicamente para esta.

Si vas a escoger una vista ortogonal <img src="https://github.com/enable-medellin/El-Medallo-Bionic-Arm/blob/master/wiki_images/Documentation-FilePreperation-OpenSCADicon1.jpg"> markings in the arm. and view from the front, <img src="https://github.com/enable-medellin/El-Medallo-Bionic-Arm/blob/master/wiki_images/Documentation-FilePreperation-OpenSCADicon2.jpg"> puedes obtener las medidas.

Si eliges "Arm Pieces 1" y previsualizas la parte "Arm1", vas a obtener una vista donde puedes estimar que este brazo va a requerir una cama de 31 centímetros para imprimir.

<img src="https://github.com/enable-medellin/El-Medallo-Bionic-Arm/blob/master/wiki_images/Documentation-FilePreperation-OpenSCAD8.jpg" height="350"> 

### Diametro del tornillo de la palma
(Palm Bolt Diameter) Escoge el tamaño de la rosca para los tornillos que sostienen a la palma. Todos los enroscados están renderizados con une métrica estándar ISO, de manera que puedes usar tornillos manufacturados que puedes comprar en una ferretería en vez de lo impresos.

Para escoger el tamaño del tornillo, selecciona "Palm" como parte de la previsualización. Si el orificio se ve muy grande, ajustalo a un tamaño de tornillo diferente.

<img src="https://github.com/enable-medellin/El-Medallo-Bionic-Arm/blob/master/wiki_images/Documentation-FilePreperation-OpenSCAD9.jpg">

### Diametro del tornillo de codo
(Elbow Bolt Diameter) Elige el tamaño del enroscado que une al brazo con el antebrazo. Esto se decide mejor mientras vez el brazalete desde una vista superior o inferior.

<img src="https://github.com/enable-medellin/El-Medallo-Bionic-Arm/blob/master/wiki_images/Documentation-FilePreperation-OpenSCAD10.jpg"> 

### Portalápiz
(Pencil holder) Si es elige, un corte se hace en la palma para permitir un portalápiz

<img src="https://github.com/enable-medellin/El-Medallo-Bionic-Arm/blob/master/wiki_images/Documentation-FilePreperation-OpenSCAD11.jpg"

### Aumento del brazalete
(Cuff Heighten) Esto hace que el brazalete encaje mucho mejor si la circunferencia del bicep es mucho más pequeña que la circunferencia del antebrazo.

# Renderiza y guarda los archivos STL

Tienes que seleccionar cada pieza para previsualizarla y luego presionar "Render", cuando termine el proceso debes dar clic en el botón "Save STL".

<img src="https://github.com/enable-medellin/El-Medallo-Bionic-Arm/blob/master/wiki_images/Documentation-FilePreperation-OpenSCAD12.jpg"> 
<img src="https://github.com/enable-medellin/El-Medallo-Bionic-Arm/blob/master/wiki_images/Documentation-FilePreperation-OpenSCAD13.jpg"> 

> Nota: el botón de render puede tomar un largo tiempo para algunas partes (20 minutos o más).

Las partes contenidas en la carpeta "ready_for_print" no necesitan ser renderizadas en OpenSCAD, estos archivos pueden colocarse directamente a imprimir, vas a necesitar una copia de cada una de estas para ensambla el brazo.

# Exportación de archivos para la preparación de la inserción ajustada a la forma 
Si estás haciendo una inserción personalizada para el beneficiario, renderiza y exporta la pieza "Arm2Interior", **no imprimas el archivo**, es un modelo. La parte "Arm2" renderizada exportada ( o si estás imprimiendo un brazo completo, la pieza "Arm" renderizada) también debe ser modificada en el proceso para hacer la inserción.

Si estás creando la inserción, ve al siguiente [capitulo](https://github.com/enable-medellin/RoboticArmV2Espanol/wiki/Inserci%C3%B3n-ajustada-a-la-forma)