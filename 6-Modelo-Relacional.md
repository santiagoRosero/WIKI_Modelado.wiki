# Modelo relacional
En un modelo relacional los datos se representan en filas y columnas, donde las filas son los registros y las columnas son los campos o atributos, de esta forma el usuario percibe las bases de datos como un conjunto de tablas, sin fijarse de la lógica que tiene internamente; ya que esta puede variar de acuerdo con el tipo de base de datos a implementar.

Ahora bien, los elementos que atribuyen a un modelo relacional son:
 
#### Relación:
Una tupla es una fila de la relación la cual corresponden a los registros.En resumen, cada fila es una n-tupla, donde n es el número de columnas que tiene la tabla.

##### Propiedades de una relación:
- Cada relación en una base de datos tiene un nombre único.
- Los atributos tienen nombres únicos.
- Los valores de los atributos pertenecen al mismo dominio.
- No hay tuplas duplicadas.
- El orden de las tuplas y de los atributos es conmutativo. 


#### Atributo:
Cada columna representa a los atributos,entonces cada columna contiene valores de un solo atributo.Ademas, pueden aparecer en cualquier orden en la relación.
#### Dominio:
Es el conjunto de valores permitidos para uno o más atributos. Este es muy importante, ya mitiga el indice de error al momento en que el usuario decide realizar una consulta u operaciones dentro de la base de datos.

#### Tupla:
Una tupla es una fila de una relación, cuyo orden es conmutativo y cada tupla es unica en la tabla.
#### Grado:
El grado de una relación es el número de atributos o columnas que tiene.
#### Cardinalidad:
Es el número de tuplas que contiene la relación.
#### Base de datos relacional:
Es una colección de relaciones que estan estructuradas correctamente y cumplen ciertas propiedades conocidas como normalización.


### Reglas de integridad.

Para diseñar el modelo relacional debemos tener encuenta algunas condiciones que deben cumplirse en la base de datos, denominadas reglas de integridad.

##### Integridad de la entidad
La clave primaria debe ser unica para las n-tuplas que estan en la tabla y no pueden ser nulo.

##### Integridad referencial
- Las claves extranjeras deben coincidir con un valor de la clave primaria de la tabla referenciada o primaria.

- En la tabla secundaria solo se podrá insertar una fila con una clave externa si ese valor existe en una tabla primaria.

- Si el valor cambia en la tabla padre, entonces en las filas de las tablas hijas deben eliminar o actualizar los registros que corrensponde a esta llave.


¿ Como se representa una base de datos en el modelo relacional ?

Una base de datos en el modelo relacional se establece de la siguiente forma.
 **Recopilar información:** Aquí se debe escoger el caso de estudio y elegir que datos son necesarios para almacenarlos en la base de datos.
En este caso seguiremos con el caso de estudio de la clinica veterinaria.

 **Definir los dominios**: Se establecen el alcance que deben tener los atributos en la base de datos.

  ![Dominios](images/Dominios.png)

 **Definir relación de integridad de la entidad:** Esto lo definimos con la integridad de la entidad. Como la entidades: cita, veterinario, usuario y poliza; tiene un valor único para cada fila de sus respectivas tablas y  ademas ningun atributo de estas claves primarias son nulos, entonces la entidad es integra.

**Definir relación de integridad referencial:**
  Debido a que asegura la integridad entre las llaves foráneas (hijo) y primarias (padre), tenemos que:                         
  
**1)**  La llave foránea coincide con la llave primaria del padre o en su efecto la clave foranea es nula. Tenemos que las llaves foraneas en las siguientes entidades cumplen que:
   - **Entidad Cita:**
      - La llave foranea cedulaVeterinario corrensponde a su entidad padre Veterinario.
      - La llave foranea idUsuario corrensponde a la entidad padre Usuario.
  - **Póliza:**
      - La llave foranea idUsuario corrensponde a la entidad padre Usuario.
   
   **2)** Si una fila padre que tiene una o más hijos se suprime, las filas hijos tambien se elimaran inmeditamente.
-   Si se elimina la tupla con la cedulaVeterinario en la clase veterinario todas las tuplas que esten en otras tablas y contengan esta clave seran eliminadas. 
   
**3)** Si se actualiza la llave primaria de la clase padre, la llave foranea sera actualizada en las tablas que referenciadas.

-   Si se actualiza la llave primaria de la entidad usuario, todas las tablas que dependan de el seran actualizadas.

Como los anteriores apartados se cumplen, entonces las referencias son integras.

**Definir las relaciones entre tablas: **
Luego de definir las relaciones entre tablas queda de la siguiente manera:

  ![Dominios](images/modeloER_Veterinaria.png)

Luego de realizar todo esto se proceden a crear las tablas respectando todos los pasos dichos con anterioridad.

  ![Cita](images/Table_Cita.JPG)
  ![Usuario](images/Table_Usuario.JPG)
  ![Poliza](images/Table_Poliza.JPG)
  ![Veterinario](images/Table_Veterinario.JPG)


  Por tanto, todas estas tablas son el resultado de realizar proceso del modelo relacional.





