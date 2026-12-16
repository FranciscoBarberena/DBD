# DBD

# Modelo conceptual

## Características del modelo conceptual

* **Expresividad**, es decir, capturar y presentar de la mejor forma posible la semántica de los datos del problema a resolver.
* **Formalidad**, que requiere que cada elemento representado en el modelo sea preciso y bien definido, con una sola interpretación posible. Esta formalidad es comparable a la formalidad matemática.
* **Minimalidad**, característica que establece que cada elemento del modelo conceptual tiene una única forma de representación posible
y no puede expresarse mediante otros conceptos.
* **Simplicidad**, que establece que el modelo debe ser fácil de entender por el cliente/usuario y el desarrollador.
* Entre las propiedades definidas es posible analizar que algunas de ellas son opuestas. Por ejemplo, un modelo expresivo (rico en conceptos) puede no ser simple; es decir, en pos de expresar mejor los datos de un problema se puede perder simpleza.

## Revisión del modelo conceptual

### Decisiones que se toman

* ¿Conviene generar una entidad con un concepto nuevo? ¿O agregar un atributo a una entidad existente?
    * Por ejemplo, el campo "ciudad" en una persona, ¿conviene que sea una entidad o un atributo?
    * Una ventaja directa de que sea una entidad es que, si se quiere saber cuántas personas son originarias de la ciudad de La Plata, bastará con contar las relaciones existentes entre empleados y la ciudad de La Plata. Si se hubiese escrito como un atributo, el valor obtenido dependería de la forma de escritura. 
* ¿Cuándo conviene generar una jerarquía, y cuándo conviene dejar una sola entidad con un atributo que identifique el tipo?
    * Por ejemplo, si se quiere definir en el modelo de datos solamente el sexo de una persona, la solución se obtiene agregando un atributo a la entidad persona. Sin embargo, si hubiera características propias para los hombres y para las mujeres, sería conveniente generar una jerarquía.
    * Si vemos que las entidades hijas son entidades colgada (sin atributos y sin relaciones), podemos inferir que no se debería haber usado una jerarquía.
* Respecto a los atributos compuestos, se deberían utilizar y luego, cuando se evolucione en el modelo lógico o físico, decidir cómo actuar.
* Se revisan las características del modelo conceptual: minimalidad, expresividad, autoexplicación, extensibilidad, legibilidad.
* Se revisa completitud (se cubren todos los requerimientos) y corrección.
* Se buscan errores
    * Sintácticos: conceptos E-R se usan correctamente.
    * Semánticos: conceptos se usan según su definición.

### Transformaciones para la minimalidad

### Atributos derivados o calculados

* Un atributo derivado es aquel que se puede calcular en base a otros atributos o relaciones. Por ejemplo, si un Alumno tiene una relación "cursa" con Materia, la cantidad de materias que cursa se puede calcular contando la cantidad de relaciones del alumno con Materia. Sin embargo, también se puede dejar explícito como un atributo derivado en Alumno, llamado `cantidad_de_materias_cursadas`.
* Todo atributo derivado atenta contra la minimalidad por definición. La decisión final sobre qué hacer con él se hace en el pasaje al modelo lógico.

### Ciclos de relaciones

* Los ciclos de relaciones entre entidades pueden, o no, atentar contra la minimalidad.
* Un ciclo atenta contra la minimalidad cuando una de las relaciones existentes puede ser quitada del esquema, y aun en esas condiciones, el modelo sigue representando la misma información.
* Esto también se resuelve en el pasaje al modelo lógico.

## Transformaciones para la expresividad y autoexplicación

* Se analiza si hay jerarquías con entidades colgadas (sin atributos ni relaciones).
* **Ejemplo del libro:** Suponga que los productos que vende cierta compañía se dividen en productos para el hogar, para el auto y para la oficina. Cuando se plantea el esquema conceptual, se establece una generalización de productos (con todos los atributos pertinentes) y especializaciones para productos para el hogar, el auto y la oficina, respectivamente. Pero estas especializaciones no tienen ningún atributo que las conforme. Claramente, se está definiendo en el esquema una clasificación como si fuese una jerarquía, y esto es una solución no deseada.

# Modelo lógico

* Para pasar al modelo lógico, se debe saber qué tipo de DBMS se va a usar (relacional, OO, jerárquico o de red). En esta materia siempre se asume que se va a usar un DBMS relacional.

## Atributos derivados

* Al pasar al modelo lógico, se decide si se mantienen o no los atributos derivados.
* La pauta sobre los atributos derivados es dejar en el modelo a todos aquellos que son muy utilizados, y quitar los que necesitan ser recalculados con frecuencia. Se puede observar que, ante un atributo derivado muy utilizado y con mucho recálculo, no es sencillo establecer una pauta. En dichas situaciones, la decisión queda a criterio del analista.

## Ciclos de relaciones

* Al pasar al modelo lógico, se decide si se mantienen los ciclos que atentan contra la minimalidad.
* Mantenerlos implica menor tiempo de procesamiento, pero atenta contra la minimalidad del sistema. La decisión queda a criterio del analista.

## Atributos polivalentes

* Ningún DBMS relacional permite que un atributo contenga valores múltiples determinados dinámicamente. Es decir, se puede tener un atributo con múltiples valores, pero la cantidad máxima debe ser previamente determinada (no se puede tener un máximo de N).
* Si la cantidad máxima de posibles valores es muy grande, se genera fragmentación interna. Si la cantidad máxima no es suficiente, no se puede almacenar toda la información.
* La solución es quitar todos los atributos polivalentes (pasar a 1NF).

## Atributos compuestos

* Al pasar al modelo lógico, se deben quitar los atributos compuestos.
* Las soluciones son las vistas en la práctica (dejarlo como un atributo simple string, o dejar todos los subatributos en la entidad directamente),
* También se agrega la posible solución de crear una entidad con el atributo. Por ejemplo, si dirección es un atributo compuesto, podría crearse una entidad `Dirección`, relacionada con `Persona`.

## Jerarquías

* Al pasar al modelo lógico se deben quitar las jerarquías.
* Las posibles soluciones son las vistas en la práctica.
    * Matar al padre
    * Matar a los hijos
    * Dejar todo, con relaciones `es_un`

# Modelo físico o relacional

## Vocabulario

* Cada tabla se denomina "relación".
* Cada fila de una tabla se denomina "tupla"
* **NO EXISTEN ENTIDADES NI IDENTIFICADORES EN EL MODELO FÍSICO. SON TABLAS/RELACIONES Y CLAVES RESPECTIVAMENTE**

## Elección de claves

* Si hay múltiples identificadores en el modelo lógico, se debe elegir uno como clave primaria, según los siguientes criterios:
    * Entre un identificador simple y uno compuesto, debería tomarse el simple, dado que así es más fácil de tratar y/o usar.
    * Entre dos identificadores simples, se debe optar por aquel de menor tamaño físico.
    * Entre dos identificadores compuestos, se debería optar por aquel que tenga menor tamaño en bytes. De ese modo, al construir un índice utilizando un árbol B como estructura, es posible almacenar mayor cantidad de claves por nodo.
* Se puede definir una clave autoincremental como clave primaria. Esta clave no es parte del modelo conceptual ni lógico.
* Todos los identificadores unívocos que no se seleccionaron como clave primaria, serán claves candidatas.
* Las soluciones que generan claves foráneas nulas se consideran "no recomendadas"
* Las claves foráneas funcionan también como clave secundaria.

# Integridad referencial

## Definición

* Es una propiedad deseable de las BD relacionales. Esta propiedad asegura que un valor que aparece para un atributo en una tabla aparezca además en otra tabla para el mismo atributo. La IR plantea restricciones entre tablas y sirve para mantener la consistencia entre las tuplas de dichas tablas.
* Para que exista IR entre dos tablas, necesariamente debe existir un atributo común. En general, el atributo común es clave foránea en una tabla y clave primaria en la otra tabla, aunque pueden presentarse excepciones a esta regla.

## Tipos de integridad referencial

* Ante una modificación o baja de un elemento protegido por integridad referencial, existen diferentes modos de acción que puede tomar la base de datos:

### Restringir la operación

* Si se intenta borrar o modificar una tupla que tiene IR con otra, la operación se restringe, y no se puede llevar a cabo.

### Realizar la operación “en cascada”

* Si se intenta borrar o modificar una tupla sobre la tabla donde está definida la clave primaria de la IR, la operación se realiza en cadena sobre todas las tuplas de la tabla que tiene definida la clave foránea.

### Establecer la clave foránea en nulo

* Si se borra o modifica el valor del atributo que es clave primaria, sobre la clave foránea se establece valor nulo. Esto no se usa mucho hoy en día

### No hacer nada

* Auto-explicativo. Equivale a no definir IR.

# Normalización

## Definición

* La normalización es un mecanismo que permite que un conjunto de tablas (que integran una BD) cumpla una serie de propiedades
deseables. Estas propiedades consisten en evitar:
    * Redundancia de datos.
    * Anomalías de actualización.
    * Pérdida de integridad de datos.

## Dependencias funcionales

* Abreviadas como DF
* Una dependencia funcional sucede cuando, a partir del valor de un atributo en una tupla, podemos inferir el valor de otro atributo.
* Por ejemplo, en una tabla `Persona = (DNI (pk), nombre)`:
    * A partir del valor del DNI, podemos saber el valor de nombre. Esta dependencia se expresa como:
        * DNI → nombre
        * DNI es el **determinante** y nombre es el **consecuente**.
    * Y se pueden leer como:
        * `DNI` determina `nombre`
        * `nombre` depende funcionalmente de `DNI`

### Dependencias funcionales parciales

* Son relevantes para la 2NF
* Sucede cuando se dan las siguientes 2 condiciones:
    * **Condición 1:** a partir de un conjunto de atributos, podemos determinar el valor de otro
    * **Condición 2:** a partir de una parte del conjunto de atributos (no el conjunto completo), podemos determinar el valor de otro.
* Ejemplo:
    * `Persona = ([DNI, carrera_que_estudia] (pk), facultad_en_la_que_estudia)`
    * **Condición 1**: a partir del conjunto de atributos que forman la pk, podemos determinar el valor de todos los otros.
    * **Condición 2:** a partir de únicamente el atributo `carrera_que_estudia`, que forma parte del conjunto de la condición 1, también podemos determinar el valor de `facultad_en_la_que_estudia`
    * Ambas condiciones son verdaderas, por lo que existe una dependencia funcional parcial en la tabla que sería la siguiente: `carrera_que_estudia --> facultad_en_la_que_estudia `
* Problemas que genera:
    * Imaginemos la siguiente persona: `([44.512.450, "Lic. en Sistemas"], "Facultad de Informática")`
    * **Anomalías de modificación:** si modificamos el atributo `facultad_en_la_que_estudia`, y le asignamos el valor "Facultad de Derecho", estamos generando un estado inconsistente en la BD. Es imposible que la persona estudie "Lic. en Sistemas" en la Facultad de Derecho.
    * **Anomalías de inserción:** si queremos insertar la carrera "Ciencia de Datos", pero todavía no existen alumnos que la estudien, no podemos porque no existe un valor asociado al DNI, que es parte de la clave primaria.
    * **Anomalías de borrado:** si queremos borrar a la persona del ejemplo, y él era la única persona que estudiaba "Lic. en Sistemas", estamos borrando también de la BD a la carrera, que no era lo deseado, ya que solo queríamos borrar al alumno.

### Dependencias funcionales transitivas

* Una dependencia funcional transitiva ocurre cuando, en una tabla, un atributo A determina B, y el atributo B determina C. Se dice que C depende transitivamente de A.
* Ejemplo: `Persona = (DNI (pk), nombre, apellido, idCarrera, nombreCarrera)`
* Es verdad que:
    * `DNI → idCarrera`
    * `idCarrera → nombreCarrera`
    * Hay una dependa funcional transitiva `DNI → nombreCarrera`
    * El problema es que `idCarrera`, que no forma parte de una clave candidata, determina otro atributo no clave `nombreCarrera`.

### Dependencia funcional de Boyce-Codd

* Una dependencia funcional de Boyce-Codd ocurre cuando, a partir de un atributo que no es una clave unívoca, se puede determinar un atributo que es una clave unívoca o parte de ella.

### Dependencias multivaluadas

* Son relevantes para 4NF
* Una dependencia multivaluada sucede cuando, a partir de un atributo X, podemos determinar varios valores posibles para Y.
* Por ejemplo, imaginemos una tabla `Persona = (DNI, idioma_que_habla)`. Se puede decir que el DNI multidetermina el idioma, ya que "idioma" puede tomar distintos valores para el mismo DNI.
* Esto no genera problemas de por sí, pero puede hacerlo en casos descritos más adelante.

## Formas normales

### Primera forma normal (1NF)

* Un modelo está en primera forma normal (1NF) si todos los atributos que conforman las tablas del modelo son atributos monovalentes.

### Segunda forma normal (2NF)

* Para definir esta forma, y las siguientes, es necesario ver el apartado de dependencias funcionales previamente explicado.
* Un modelo está en segunda forma normal (2NF) si está en 1NF y, además, no existe en ninguna tabla del modelo una DF parcial.

### Tercera forma normal (3NF)

* Un modelo está en tercera forma normal (3NF) si está en 2NF y, además, no existe en ninguna tabla del modelo una DF transitiva.

### Forma normal de Boyce-Codd (BCNF)

* Un modelo está en forma normal de Boyce-Codd (BCNF) si está en 3NF y, además, no existe en ninguna tabla del modelo una DF de Boyce-Codd.
* Cuando un modelo está en BCNF, todos los determinantes de las dependencias funcionales son claves unívocas.

### Cuarta forma normal (4NF)

* Un modelo se encuentra en 4NF si está en BCNF y las dependencias multivaluadas que se puedan encontrar son triviales.
* Que una dependencia multivaluada sea trivial significa que no se puede mantener la dependencia si se quita algún atributo del antecedente.
* Ejemplo: en la parte de "Dependencias multivaluadas", se describe la situación no problemática de `Persona = ([DNI, idioma_que_habla] (pk))`.
    * Imaginemos que se agrega otra dependencia multivaluada independiente a esa, por ejemplo:
    * `Persona = ([DNI, idioma_que_habla, pais_que_visitó] (pk))`
    * Si una persona habla inglés y español, y Argentina es el único país que visitó, la BD se vería así:
|  DNI |  idioma_que_habla |  pais_que_visitó |
|---|---|---|
|  11 |  Español |  Argentina |
|  11 |  Inglés |  Argentina |
* Imaginemos que la persona ahora visita Perú. La BD se debería actualizar y se vería así:
|  DNI |  idioma_que_habla |  pais_que_visitó |
|---|---|---|
|  11 |  Español |  Argentina |
|  11 |  Español |  Perú |
|  11 |  Inglés |  Argentina |
|  11 |  Inglés |  Perú |

* En el ejemplo se ilustra la redundancia de datos de esta BD que no está en 4NF. Agregar un nuevo país asociado a la persona implicó agregar una tupla por cada idioma que la persona habla. Si la persona hubiese hablado 5 idiomas, se tendrían que haber agregado 5 tuplas, con todas teniendo el valor `Perú` en la columna `pais_que_visitó`.

### Quinta forma normal (5NF)

* Posta no entendí nada

# Consultas (TO-DO)

# Transacciones

## Definición

* Una transacción es un conjunto de instrucciones que actúa como unidad lógica de trabajo. Esto es, una transacción se completa cuando se ejecutaron todas las instrucciones que la componen. En caso de no poder ejecutar todas las instrucciones, ninguna de ellas debe llevarse a cabo.

## Propiedades ACID

### Atomicidad

* Garantiza que todas las instrucciones de una transacción se ejecutan sobre la BD, o ninguna de ellas se lleva a cabo.

### Consistencia

* La ejecución completa de una transacción lleva a la BD de un estado consistente a otro estado de consistencia. Para esto, la transacción debe estar escrita correctamente.

### *Isolation* (aislamiento)

* Cada transacción actúa como única en el sistema. Esto significa que la ejecución de una transacción, T1, no debe afectar la ejecución simultánea de otra transacción, T2.
    * *Nota:* esta propiedad no tiene mucho sentido en entornos monousuario, ya que no se ejecutan transacciones concurrentemente.

## Durabilidad
 
* Una vez finalizada una transacción, los efectos producidos en la BD son permanentes.

## Estados de una transacción

![estadosDeUnaTransaccion.png](./Imágenes/estadosDeUnaTransaccion.png)

1. **Activo**: este estado se tiene desde que comienza su ejecución y se mantiene hasta completar la última instrucción, o hasta que se produzca un fallo.
2. **Parcialmente finalizado/cometido**: este estado se alcanza en el momento posterior a que la transacción ejecuta su última instrucción
3. **Finalizado/cometido:** este estado se obtiene cuando la transacción finalizó su ejecución, y sus acciones fueron almacenadas correctamente en memoria secundaria.
4. **Fallado:** a este estado se arriba cuando la transacción no puede continuar con su ejecución normal.
5. **Abortado**: este estado garantiza que una transacción fallada no ha producido ningún cambio en la BD, manteniendo la integridad de la información allí contenida.

## Ejemplo de flujo de una transacción

* Imaginemos que se quiere realizar una transacción, restando 100 a A y luego sumando 100 a B.
* La transacción comienza en el estado activo
    * Si llega a sumarle 100 a B en RAM, pasa a parcialmente cometido.
        * Si se llegaron a bajar a disco todos los cambios, pasa a Finalizado
        * Si no se llegaron a bajar a disco todos los cambios, pasa a Fallado
            * Se deshacen los cambios ya hechos, y pasa a Abortado
    * Si no llega a sumarle 100 a B en RAM, pasa a Fallado,
        * Se deshacen los cambios ya hechos, y pasa a Abortado.

### ¿Qué hacer con las transacciones que produjeron fallos y se abortaron?

#### Reiniciar la transacción

* Esta acción se puede llevar a cabo cuando el error se produjo por el entorno y no por la transacción. En estos casos, para el usuario es posible volver a intentar realizar el pago. **Se genera una nueva transacción. La transacción anterior que falló ya terminó, su estado es abortada y por la propiedad de durabilidad no puede reiniciarse**.
* Es importante que se termine de abortar la transacción anterior para generar la nueva, porque sino se estaría partiendo de un estado inconsistente en la BD.

#### Cancelar definitivamente la transacción

* Esta acción se lleva a cabo cuando se detecta un error interno en la lógica de la transacción. Este error solamente puede ser salvado si la transacción es redefinida.
* Por ejemplo, esto sucedería si, de alguna manera, se ejecuta una transferencia que resta $100 a A, y le suma $200 a B. La transacción en sí tenía errores lógicos.

## Bitácora

* El método de bitácora consiste en registrar, en un archivo auxiliar y externo a la BD, todos los movimientos producidos por las transacciones **antes** de producir los cambios sobre la BD misma. De esta forma, en caso de producirse un error, se tiene constancia de todos los movimientos que se deberían haber realizado, permitiendo garantizar la consistencia.
* La manera en la que se almacena una transacción en la bitácora es así:
```
<T0 start>
<T0, dato1, valor viejo, valor nuevo>
<T0, dato2, valor viejo, valor nuevo>
<T0, daton, valor viejo, valor nuevo>
<T0 commit>
```
* Si la operación falla, se agrega una entrada `<T0 abort>`. Como puede suceder que el fallo impida escribir `<T0 abort>` (por ejemplo si se cortó la luz), se considera que una transacción con `start` y sin `commit` o `abort`, debe abortarse.

### Bitácora con modificación diferida

* 

