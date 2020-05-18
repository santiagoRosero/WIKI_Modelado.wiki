## Creación del modelo conceptual 

Para comenzar a estructurar una base de datos, es importante entender el problema que se plantea pues de ese problema es de donde se va a desarrollar la base de datos. Como la mayoría de problemas están escritos en lenguaje natural y en ellos no se especifíca las etnidades y relaciones de manera explícita, se deben extraer de el problema los elementos necesarios que componen el modelo conceptual como lo son: Las entidades y las relaciones entre las mismas.

Es importante primero identificar dentro del conexto del problema las entidades como esos sustantivos de los cuales se desea o se debe almacenar algún tipo de información y que además, cada uno de estos sustantivos tenga un identificador único para ser una entidad fuerte o que dependa de otras para ser una entidad débil. En el ejemplo planteado al principio acerca de la cínica veterinaria, tenenmos las siguientes entidades:

1. Usuario. Tomamos a usuario como una entidad pues tiene un identificador único y otros atributos que se desean almacenar en al base de datos.

2. Cita. Tiene un identificador único además de otros atributos y se desea almacenar dicha información en la base de datos.

3. Veterinario. Tiene como identificador único su cédula, y es importante almacenar su información para la asignación de las citas.

4. Poliza. Tiene un identificador único, otros atributos y se quiere almacenar para tener reporte de las polizas que tiene cada usuario de la clínica veterinaria.