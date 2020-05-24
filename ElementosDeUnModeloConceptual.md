# Elementos de un modelo conceptual.

A lo largo de esta sección explicaremos cuales son los elementos de un modelo conceptual y su extandares de nombrado.  

## Dominios.
En una base de datos relacional, establecer un dominio permite describir un conjunto de posibles valores para cierto atributo de acuerdo al tipo de dato que establecido. Ademas de esto, permite definir las restrinciones de los valores de los atributos. 

![Dominios](images/Dominios.png)

Se puede apreciar en la imagen, la forma en que se establecen los dominios, donde las casillas de color gris representan las entidades fuertes y las de color amarillo las entidades debiles. Por otro lado, tenemos las llaves foraneas de color azul para diferenciarlos de los atributos propios de la relación y por último representamos en la tabla de dominio la llave primaria con un un subrayado.

## Entidades.
Una entidad es un objeto que contiene un conjunto de atributos. Por tanto, un objeto representa alguna entidad de la vida real,como el caso de estudio de la clinica veterinaria, donde las entidades son: cita, veterinario, usuario, poliza,cada una tiene su identificador unico y sus repesctivos atributos que la representan. Por otra parte, tenemos las entidades debiles, cuya caracteristica es que no tienen una llave unica que lo representen como la entidad "mascota", por ello deben depender de una entidad fuerte, en este caso usuario. Ahora bien, el estandar de nombrado de estas entidades son:

| Entidad fuerte| Entidad debil |
| -- | -- |
|![Entidad fuerte](images/EntidadFuerteUsuario.jpg) | ![Entidad debil](images/EntidadDebilMascota.JPG) |
| Una entidad fuerte se representa por medio de un retangulo | Una entidad debil es el mismo rectangulo pero con un marco o borde. |

## Atributos.
Un atributo una propiedad particular que describe a la entidad. Ademas de esto, exiten atributos simples y compuestos, el primero se consideran atomicos porque no se pueden separar, como la edad de una persona, en cambio los compuestos, si se pueden dividir en pequeñas partes por ejemplo el atributo dirección puede ser divido en: domicilio, ciudad, país y código postal.
Por ende, los estos atributos representan el conjunto de datos que se alamacenan en la base de datos. El extander de nombrado un atributo es:
![Atributos](images/Atributos.jpg)
 
El extandar de nombrado de un atributo es un ovalo que contiene en su interior el nombre del atributo, en este caso el nombre y el apellido de un usuario

## Relaciones.
Las relaciones de bases de datos son asociaciones entre tablas que sirven para recuperar información, en el modelo de MER de Chen se establece de la siguiente manera:
![Relaciones](images/Relaciones.jpg)

## Cardinalidad de una entidad en una relación.
Dado dos conjuntos A y B que contienen registros, existen varios tipos de cardinalidades:
### Uno a Uno (1:1):
 Un registro de una entidad A se relaciona con solo un registro en una entidad B.
### 1 a N: Uno a N (1: N): 
 Un registro de una entidad A se relaciona con muchos registros de la entidad B.
### N a M: 
 Varios registros de una entidad A se relaciona con varios registros de la entidad B. En las tablas estas relaciones se ven reflejadas como una nueva tabla. la cual contiene la llave primaria de los dos conjuntos que se están relacionando.

## Roles.
Los roles en una base de datos los roles representan el papel que juega una entidad en una determinada relación, los cuales se representan mediante etiquetas en las líneas que unen rombos con Rectángulos y en este linea de relación se indican los roles. Este tipo de relación se llama recursiva. Por ejemplo, supongos que el tema de estudio de la clinica veterinaria en el conjunto de veterinario existiera un veterinario jefe al cual tuvieran que rendirle cuenta las personas que el tuviera a cargo.
![Roles](images/Roles.jpg)

## Relación de una entidad en una relación.
La relación de una entidad en una relación se reprentan en tabla por medio de las llaves foraneas, las cuales muestran a que entidad esta relacionada, esto se puede observar en la imagen del dominio al inicio de esta sección que esta representada por un color azul y en la siguiente tabla.
![Relaciones](images/Tabla.jpg)

## Tablas.
Aquí se guardan los datos recogidos en forma de tabla para su facil acceso e interpretacción. En una tabla las columnas representan los atributos y las filas, el conjunto de datos (n-tuplas).

## Llaves primarias.
La llave primaria nos permite tomar un registro de la base de datos como unico, esto se puede observar en la imagen de la tabla de la entidad cita que esta arriba, Por tanto, en una tabla se puede buscar un unico registro con solo saber su llave primaria. El estándar de nombrado se muestra de la siguiente manera.

![Modelado de MER de Chen](images/PK.jpg)

## Llaves foráneas.
A diferencia de la llave primaria, la llave foranea se usan para unir tablas, en otras palabras sirven para relacionar lo registros de una tabla con los de los otra, esto se logra observar en la tabla de la cita con la columna cedula que corresponde a la llave primaria del veterinario y el idUsuario que corrensponde a la llave primaria de la entidad usuario (Estan de color azul).
## Campos.
Los campos son los elementos que toman los atributos y un conjunto de ellos conforman un registro. Esto se observa en la tabla de la entidad Cita con la 6-tuplas: 
(1,22/10/2020,5:00,"Calle1","100233","123")
(2,23/11/2020,5:30,"Calle1","213040","1234")
(3,23/12/2020,6:00,"Calle1","3132012","1235")
## Restricciones.

Las restrinciones establece que valores pueden tomar los atributos de una entidad. Por ejemplo en la primera imagen que corresponde a los dominios de la clinica veterinaria, la casilla de color amarrilo hace referencia a la restrinción del atributo precio de la entidad póliza, por ello el campo precio no puede tomar un valor por fuera del rango de [100.000 a 500.000].



 