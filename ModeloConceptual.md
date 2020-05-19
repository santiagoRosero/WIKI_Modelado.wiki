## Creación del modelo conceptual 

Para comenzar a estructurar una base de datos, es importante entender el problema que se plantea pues de ese problema es de donde se va a desarrollar la base de datos. Como la mayoría de problemas están escritos en lenguaje natural y en ellos no se especifíca las etnidades y relaciones de manera explícita, se deben extraer de el problema los elementos necesarios que componen el modelo conceptual como lo son: Las entidades y las relaciones entre las mismas.

### Entidades
Es importante primero identificar dentro del conexto del problema las entidades como esos sustantivos de los cuales se desea o se debe almacenar algún tipo de información y que además, cada uno de estos sustantivos tenga un identificador único para ser una entidad fuerte o que dependa de otras para ser una entidad débil. En el ejemplo planteado al principio acerca de la cínica veterinaria, tenenmos:

1. Usuario. Tomamos a usuario como una entidad pues tiene un identificador único y otros atributos que se desean almacenar en al base de datos.

2. Cita. Tiene un identificador único además de otros atributos y se desea almacenar dicha información en la base de datos.

3. Veterinario. Tiene como identificador único su cédula, y es importante almacenar su información para la asignación de las citas.

4. Poliza. Tiene un identificador único, otros atributos y se quiere almacenar para tener reporte de las polizas que tiene cada usuario de la clínica veterinaria.

5. Mascota. Seleccionamos mascota pues de ella dicen que se quiere almacenar su nombre y la especie. Al no tener un identificador único podemos pensar que esta entidad depende de otra; Es de cir es un aentidad débil. Como un usuario puede tener una o varias mascotas, entonces la entidad mascota es una entidad débil asociada a la entidad fuerte usuario.


### Relaciones
Para en contrar las relaciones entre entidades es muy útil buscar en la definición del problema los verbos y su vez ver que estos relacinan a dos más entidades que ya las tenemos identificadas.

1. Programa: La primera relación entre entidades que encontramos es que un usuario puede programar una o varias citas para sus mascotas. Aquí vemos que el verbo programar relaciona a las entidades usuario y cita; Por lo tanto programa es nuestra primera relación.

2. Atendida por: Escogemos esta relación pues en el enunciado del principio se dice que una cita es atendida por un veterinario. Ahí tenemos relacionadas las entidades cita y veterinario por el verbo atender.

3. Adopta: En el enunciado del problema podemos encontrar una parte en donde dice que un usuario puede adoptar una o muchas mascotas; Por lo anterior vemos que el verbo adoptar relaciona las entidades usuario y mascota. De este modo encontramos la relación adopta.

4. Compra: Por último encontramos que el verbo comrpar relaciona dos entidades de nuestro ejemplo cuando dice que un usario puede comprar una o varias polizas de seguros. Así encontramos esta última relación de nuestro modelo.

### Nota:
*Para el modelo conceptual de la base datos de un problema no es necesario escribir los atributos y llaves de cada una de las entidades y los atributos que pueden o no tener las entidades.*


Una forma más visual de identificar las entidades y sus relaciones es hacer una tabla con los sustantivos encontrados en las primeras fila y columna y empezar a relacionarlas con los verbos tambén extraidos del enunciado del problema; Así:

| \ | Usuario | Cita | Veterinario | Mascota |
| -- | -- | -- | -- | -- |
| **Usuario** | - | Programa | - | Adopta |
| **Cita** | Es progrmada por | - | Es atendida por | - |
| **Veterinario** | - | Atiende | - | - |
| **Mascota** | Es adoptada por | - | - | - |


Finalmente podemos constriur el modelo conceptual que nos pernitirá de una forma muy visual entender las entidades y como se relacionan entre sí. EL modelo conceptual sencillo donde se muestran las entidades y sus relaciones de forma básica queda así:

![Modelo Conceptual](images/ModeloConceptual.jpg)

Este modelo conceptual nos sirve de guía para desaroolar los modelos posteriores del diseño ya completo de nuestra base de datos.