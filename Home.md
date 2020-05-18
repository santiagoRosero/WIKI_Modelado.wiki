## MODELADO DE SISTEMAS DE INFORMACIÓN

<div style "text-algin: justify">
En el siguiente documento se presentan diferentes conceptos y ejemplos que se deben tener en cuenta al momento de desarrollar una base de datos. Se presentará una serie de conceptos y, las reglas y restricciones que se deben cumplir para la creación de una base de datos. Asi también, las diferentes formas de representación para diseñar el modelo de la base de datos. Para la presentación de lo anteriormente mencionado trabajaremos en base a un ejemplo desde el que se explicarán los diferentes temas a desarrollar.
<div/>

## Ejemplo
### Clínica veterinaria

<div style "text-algin: justify"> 
Para una clinica veterinaria es importante desarrollar un base de datos que les permita el manejo y control sobre las citas y otros servicios que ésta presta a sus usuarios. Primero que todo para la veterinaria es importante que un usuario pueda programar una cita para que su mascota sea atendida por un veterinario. Dicha **cita** debe tener un código único, fecha, hora y dirección. Además, los **usuarios** de quienes se quiere almacenar identificación, nombre, apellido, teléfono y dirección, pueden adoptar una o muchas **mascotas** de las cúales se requiere tener almacenado un nombre y la especie de cada una de ellas. Otra tarea que puede realizar un usuario dentro de la veterinaria es la compra de una o muchas **polizas** de seguro de las cuales se desea almacenar una identificación para cada una, un tipo y un precio que depende del tipo de poliza. Por último es de suma importancia que para programar una cita se suministre a la veterinaria el nombre de la mascota que va a ser atendida. Para la veterinaria es importante también tener en su base de datos el control de que veterinario atendió cada cita registrada; Por ello, en la base de datos se debe guardar información como cédula, nombre, apellido y teléfono de cada **veterinario**.
<div/>

![Taken from: https://static.vecteezy.com/system/resources/previews/000/656/970/non_2x/vector-veterinarian-and-doctor-with-dog-and-cat-on-counter-in-vet-clinic.jpg](https://static.vecteezy.com/system/resources/previews/000/656/970/non_2x/vector-veterinarian-and-doctor-with-dog-and-cat-on-counter-in-vet-clinic.jpg "https://static.vecteezy.com/system/resources/previews/000/656/970/non_2x/vector-veterinarian-and-doctor-with-dog-and-cat-on-counter-in-vet-clinic.jpg")

A partir del ejemplo anterior se desarrollarán los siguientes ítems que se centrarán en el desaroolo de la base de datos de la veterinaria. 
