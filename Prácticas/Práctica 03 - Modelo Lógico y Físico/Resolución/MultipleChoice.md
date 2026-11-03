# Ejercicio 8

* Los errores son: b, d, f
    * El atributo dirección se convierte en un atributo opcional.
    * El atributo CUIL deja de ser identificador.
    * La cardinalidad de la relación <posee> del lado de Persona es (0,N).
    * Qué pasa con la G (cardinalidad de posee del lado de Teléfono????)

# Ejercicio 9

* Revisar la F, igual que la G del 8
    * La cardinalidad de la relación <posee> del lado de Teléfono es (1,N).

# Ejercicio 10

* Los errores son: b
    * El legajo se mantiene como identificador.

# Ejercicio 11

## Inciso 11.1

* Las afirmaciones correctas son: a y b
    * La jerarquía de personas se puede resolver dejando todas las entidades que la forman.
    * La jerarquía de personas se puede resolver dejando a la entidad padre y matando a los hijos
  
## Inciso 11.2

* Las 2 serían correctas aunque en realidad es una o la otra??? En un examen multiple choice
* Las afirmaciones correctas son: b y d
    * El atributo compuesto dirección se resuelve mediante un atributo simple dirección en la entidad Persona.
    * El atributo compuesto dirección se resuelve bajando los 4 atributos a la entidad Persona.

## Inciso 11.3

* La afirmación correcta es: a
    * Se generan relaciones “es un” entre la entidad padre y cada hijo con cardinalidades (1,1) del lado de los
hijos y (0,1) del lado del padre.
    * La C es falsa porque solo DEBE bajarse a Docente
        * Revisar??
tipo
## Inciso 11.4

* La afirmación correcta es: b
    * Los atributos en las entidades hijas pasan a la entidad padre como opcionales.
    * El discriminador no haría falta porque se puede inferir del legajo

## Inciso 11.5

* Tanto la C como la D serían correctas?

# Ejercicio 12

## Inciso 12.1

* La A está mal porque falta la información de las relaciones es_un
* La B está mal porque guarda FK que podrían ser nulas
* La C está bien
* La D está mal porque la clave primaria no es compuesta en ningún caso

## Inciso 12.2

* Solo se pasan a tablas las relaciones de muchos a muchos. En este caso son la C, D y F: dicta, inscribe y tiene

## Inciso 12.3

* La A es incorrecta porque un docente podría dictar la misma materia en distintas fechas, por lo que el CUIL + cod_materia no alcanza para identificar la relación.
* La B es incorrecta por lo mismo, y además faltan los atributos de la relación
* La C es correcta
* La D es incorrecta. El atributo “hasta” no puede ser parte de la clave porque es opcional. Y aunque no lo fuera, si la clave lo incluyera, dejaría de ser mínima.

## Inciso 12.4
* La A es incorrecta. Una materia puede tener muchas cursadas, por lo que, para identificar a una cursada, no alcanza el código de la materia.
* La B es correcta
* La C es incorrecta. No tiene sentido que la clave de Cursada sea el año.

# Ejercicio 13

* La A y la B son incorrectas. La relación “posee” es de muchos a muchos, por lo que debe convertirse en tabla.
* La C es correcta
* La D está mal??? Marca a CUIL como clave primaria en Persona, pero luego usa DNI de (fk)
* Por qué dice que hay más de 1 correcta?

# Ejercicio 14

## Inciso 14.1

* Las afirmaciones correctas son: a, e, f
    * La clave primaria (PK) de Cliente es (tipoDoc, nroDoc).
    * La venta conoce al cliente asociado a través de una clave foránea (FK) que hace referencia al cliente al que se le realizó la venta
    * La clave primaria (PK) de venta es (tipoDoc, nroDoc, fechaHora).

## Inciso 14.2

* Cómo resolver se paga con?? Idealmente guardarías el ID de tarjeta en venta, pero en este caso quedaría una FK opcional. Es obligatoria la tabla entonces??

## Inciso 14.3

* Está mal cuando no escribe la clave foránea con todos sus detalles?? Como se escribe la fk de venta (en la a, b y c está de forma distinta)
* Cual es la clave primaria?? Creo que no tiene sentido agregar atributos como precio y cantidad a la clave, pero idVenta + idProducto no parece que alcance para identificarla (aunque idVenta incluye al cliente)
     