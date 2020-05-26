
# Buenas Prácticas para el diseño de una base de datos

Finalmente en ésta sección se mostrarán una serie de aspectos o pautas para tener en cuenta al momento de diseñar nuestra base de datos. Las siguientes pautas permiten diseñar una base de datos siguiendo unos estándares que aunque muchos de ellos no son de obligatorio cumplimiento si se recomienda utilizarlos para que no existan posibles confusiones cuando otras personas quieran realizar modificaciones en la base de datos o simplemente quieran revisarla.

Al aplicar las indicaciones que se preserntarán a continuación, le será más fácil realizar mantenimiento a la base de datos y realizar un correcta implementación de la misma.

## Recomendaciones

1. Usar los nombres de las tablas en singular. En nuestro ejemplo de la veterinaria notará que todas las entidades están nombradas en singular: Usuario, Mascota, Cita, Veterinarioy Poliza.

2. Los nombres de las tablas no deben poseer espacios entre las palabras. Si la entidad necesita más de dos palabras, es recomendable poner dichas palabras sin espacio ó separarlas por símbolos como usualmente el guion bajo '_'; Por ejemplo: Mascota_Adoptada ó MascotaAdoptada.

3. La regla número dos también aplica para los nombres de los atributos de una entidad.

4. Cada entidad de be tener un id que va a ser la llave primaria de dicha entidad. (Exsite la posibilidad de que una entidad no tenga llave primaria pero ésta entidad débil debe estar asociada a una entidad fuerte).

5. Todo registro de cada tabla debe tener un id único que viene dado por el atributo llave primaria de cada entidad.

6. Preferiblemente utilizar valores enteros como los identificadores únicos.

7. Es importante al momento de diseñar una base de datos realizar todas las restricciones necesarias antes de empezar a codificarla. Esto evita la pérdida de tiempo y la detección temprana de errores.

8. Por lo general los nombres de la relaciones son o empiezan por un verbo. Por ejemplo en la tineda veterinaria tenemos: Adopta, Programa, Compra, Es atendida por.


### Importante:
*Invertir tiempo para diseñar la base de datos, será tiempo que gana en la implementación del sistema, (mínimos cambios en versiones superiores y facilidad de escalamiento).*