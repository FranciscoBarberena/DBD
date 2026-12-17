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

# Lenguajes de consulta

## Tipos

### Procedurales

* Se dice en la consulta qué se quiere obtener, y cómo hacerlo.
* **Ejemplo:** Álgebra Relacional (AR)

### No procedurales

* Se dice en la consulta simplemente qué se quiere obtener.
* **Ejemplos:** Cálculo Relacional de Tuplas (CRT), Cálculo Relacional de Dominios (CRD)

## SQL

### DDL (Data Definition Language)

* 3 operaciones básicas para modificar la definición de la BD:
    * `CREATE (DATABASE o TABLE)`: crea BD o tabla.
    * `DROP (TABLE)`: borra tabla.
    * `ALTER (TABLE)`: modifica las características de una tabla, por ejemplo, hacer que un campo ahora pueda ser *null* o cambiar el tipo de dato.

### DML (Data Modification Language)

### Consultas

* Son las vistas en la práctica (usan SELECT, FROM, WHERE, GROUP BY, HAVING, funciones de agregación, etc).

### Altas, bajas y modificaciones

* `INSERT INTO tabla (at1,at2,at3) VALUES (valor1, valor2, valor3)`
* `DELETE FROM tabla WHERE condición`
* `UPDATE tabla SET atributo1 = valor1 WHERE condición`
    * **Ejemplo:** `UPDATE carreras SET duracion_años = 5 WHERE nombre = "Contador"`

### Vistas

* Una vista de una BD es un resultado de una consulta SQL que puede involucrar una o varias tablas. Las vistas tienen la misma estructura que una tabla: tuplas y atributos y son el resultado de guardar en forma temporaria el resultado de una consulta SQL. La única diferencia es que sólo se almacena de ellas la definición de la consulta, no los datos. Cada vez que la vista es utilizada, la consulta almacenada es “recalculada” para obtener una imagen actual de la BD.

# Optimización de consultas

* Un optimizador de consultas es un proceso del DBMS, encargado de encontrar una consulta equivalente a la generada por el usuario, que sea óptima en términos de *performance* para obtener el resultado deseado.

## Secuencia de pasos para optimizar

* Una vez tomada la expresión generada por el usuario, el optimizador del DBMS realiza la siguiente secuencia de pasos:

1. Un analizador sintáctico (parser) genera una expresión manipulable por el optimizador de consultas. El análisis sintáctico convierte al texto de entrada –en este caso, la consulta del usuario– en una estructura tipo árbol, que resulta más útil para su análisis.
2. A partir de la expresión interna, el optimizador obtiene una consulta equivalente más eficiente.
3. Por último, el proceso de optimización considera el estado actual de la BD y los índices definidos, para resolver la consulta que se tiene hasta el momento, con el menor acceso a disco posible.

* Para poder realizar el paso 2, es necesario que el DBMS pueda comparar la eficiencia de distintas consultas. Esto lo hace midiendo el costo de cada una.
* El optimizador dispone de estadísticas de la BD, que se mantienen parcialmente actualizadas. Tiene información relacionada a la cantidad de tuplas de las tablas y la distribución de valores para los atributos, que se usan para estimar el costo de las operaciones como se detalla en el siguiente apartado.

## Cálculo de costo

* Sean:
    * `CT_tabla = cantidad de tuplas de la tabla`
    * `CB_tabla = tamaño en bytes de cada tupla de la tabla`
    * `CV (at, tabla) = cantidad de valores distintos que toma el atributo at en la tabla`

### Selección

* Estimación del costo en bytes que genera una selección `σ(atributo = valor) (tabla1)`:
    * `[CT_tabla1 / CV (atributo, tabla1)] * CB_tabla1`
    * La división asume una distribución uniforme. Es decir, que si la tabla tiene 100 tuplas, y el atributo toma 20 valores distintos, entonces cada valor aparece repetido 5 veces.

### Proyección

* Una proyección `πatributo (tabla1)` genera tantas tuplas como tuplas tiene la tabla, pero el tamaño en bytes se reduce al espacio que requiere el dominio del atributo proyectado.
* El costo es `CB_atributo * CT_tabla1`

### Producto cartesiano

* Un producto cartesiano `tabla1 x tabla2` genera `CT_tabla1 * CT_tabla2` tuplas de tamaño `CB_tabla1 + CB_tabla2`.
* El costo en bytes entonces sería `(CT_tabla1 * CT_tabla2) * (CB_tabla1 + CB_tabla2)`

### Producto natural

* Un producto natural `tabla1 |x| tabla2`.
    * **No es conmutativo en cuanto a *performance***
* Si ambas tablas no tienen atributos en común, el costo es igual al producto cartesiano.
* Si tienen at1 en común, y at1 es clave primaria en tabla1 y clave foránea en tabla2:
    * Es mejor poner primero la tabla que tiene como clave foránea al atributo en común (en este caso tabla2).
    * Esto es porque, con la operación `tabla2 |x| tabla1`, se recorre tabla2 fila por fila, imaginemos que la primera tupla tiene at1 con valor `pepe`. Ahora se debe buscar la tupla de `tabla1` que también tiene el valor `pepe`. Como el atributo que estamos buscando es clave primaria en `tabla1`, la búsqueda será más eficiente que si la operación se hiciera al revés.
* Si tienen at1 en común y at1 no es clave primaria en ninguna de las tablas
    * Se pone última la tabla que tiene más apariciones de valores distintos para el atributo en común.
    * Imaginemos que la tabla1 tiene 50 apariciones de valores distintos para at1, mientras que la tabla2 tiene 100.
        * `tabla1 |x| tabla2`
        * ¿Cuántas tuplas de tabla2 se relacionan con tabla1?
        * Estimación: `CT_tabla2 / CV (at1, tabla2)`. Asume distribución uniforme
        * En este ejemplo: `CV (at1, tabla2)` sería 100.
        * Cantidad de tuplas: `CT_tabla1 * (CT_tabla2 / 100)`
        * Si fuera al revés (`tabla2 |x| tabla1`), la cantidad de tuplas sería: `CT_tabla2 * (CT_tabla1 / 50)`
        * El primer ejemplo divide al costo por 100, mientras que el segundo por 50. El primero tiene, entonces, un costo menor.

## Optimización de operaciones

### Selección

* Como la operación de selección filtra tuplas, es conveniente hacerla lo antes posible, ya que las siguientes operaciones se realizarán sobre un conjunto menor de tuplas.
* Si se hacen 2 selecciones, se hace primero la que más tuplas descarta por el mismo motivo.

### Proyección

* La proyección reduce el tamaño de las tuplas con las que se trabaja. La idea de optimizar la operación es trabajar con las tuplas con menor tamaño posible.

### Producto natural

* Expresiones del tipo `t1 |x| t2 |x| t3` se deben resolver en pasos. En este caso, primero se haría `t1 |x| t2` y luego el producto natural de la tabla resultante con t3. 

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

* Un modelo está en 5NF si está en 4NF y no existen relaciones con dependencias de combinación.
* Una dependencia de combinación es una propiedad de la descomposición que garantiza que no se generen tuplas espurias al volver a combinar las relaciones mediante una operación del álgebra relacional.

# Consultas (TO-DO)

# Transacciones monousuario

## Definición

* Una transacción es un conjunto de instrucciones que actúa como unidad lógica de trabajo. Esto es, una transacción se completa cuando se ejecutaron todas las instrucciones que la componen. En caso de no poder ejecutar todas las instrucciones, ninguna de ellas debe llevarse a cabo.

## Propiedades ACID

### Atomicidad

* Garantiza que todas las instrucciones de una transacción se ejecutan sobre la BD, o ninguna de ellas se lleva a cabo.

### Consistencia

* La ejecución completa de una transacción lleva a la BD de un estado consistente a otro estado de consistencia. Para esto, la transacción debe estar escrita correctamente.

### *Isolation* (aislamiento)

* Cada transacción actúa como única en el sistema. Esto significa que la ejecución de una transacción, T1, no debe afectar la ejecución simultánea de otra transacción, T2.
    * *Nota:* esta propiedad se obtiene automáticamente en entornos monousuario, ya que no se ejecutan transacciones concurrentemente.

### Durabilidad
 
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

* No hace falta guardar el valor viejo del dato. Se guarda directamente `<T0, dato1, valor nuevo>`
* No usa UNDO.
* Aplaza todas las escrituras en disco al final de la transacción.
* Una transacción podría verse así:
```
<Ti comienza>
<Ti, cuentacliente, 4350>
<Ti, cuentaprestatario, 1234650>
<Ti finaliza>
** Escritura en disco de cuentacliente **
** Escritura en disco de cuentaprestario **
```
* Si se produce un fallo antes de que se ejecute `<Ti finaliza>`, nunca se modificó la BD, así que queda consistente. Se puede ignorar la transacción.
* Si se produce un fallo luego de la finalización, la BD podría quedar inconsistente (ya que se pueden haber bajado a disco algunos datos, y otros no). La solución es que, al recuperarse del fallo, aplica REDO a la transacción. Esto es posible de detectar porque la bitácora tiene tanto un comienza como un finaliza. El algoritmo detecta que se ejecutó la transacción, y la vuelve a realizar en caso de que haya quedado en estado inconsistente.

### Bitácora con modificación inmediata

* Usa UNDO y REDO
* Permite escribir en disco antes del *commit*.
* Una transacción podría verse así:
```
<Ti comienza>
<Ti, cuentacliente, 4500, 4350>
<Ti, cuentaprestatario, 1234500, 1234650>
<Ti finaliza>
```
* Si se detecta que la transacción no hizo el *commit* (no finalizó), se deben deshacer todos los cambios registrados en la bitácora, volviendo al valor viejo guardado. Luego se aborta la transacción.
* Si ocurre un fallo luego del commit, no es posible saber si se bajaron a disco las modificaciones necesarias. Por las dudas se hace un REDO.

### Checkpoints

* ¿Luego de recuperarse de un fallo, hasta qué punto rehago las transacciones finalizadas?
* En la bitácora se registran checkpoints, que indican que, desde ese punto para atrás, todas las transacciones finalizaron correctamente, dejando la base de datos consistente.
* **Frecuencia de checkpoints:** colocarlos “muy cerca” significa tener que rehacer poco trabajo en el caso de producirse un fallo, pero agrega una sobrecarga a la escritura de la bitácora de la BD. Por el contrario, puntos de verificación “lejanos” entre sí significan menos sobrecarga de escrituras en bitácora, pero generan la necesidad de rehacer mayor cantidad de trabajo ante un fallo.

## Doble paginación

* Es una alternativa a la bitácora.
* Se divide la BD en páginas que contienen los datos de la misma.
* Existen 2 tablas con puntero a las páginas de la BD.
* **Tabla actual de páginas:** cada entrada tiene un puntero a una página de la BD
* **Tabla sombra de páginas:** inicialmente es una copia exacta de la otra tabla.

### Comportamiento

* Imaginemos que se quiere escribir en la BD.
* Primero se obtiene la página de la BD que debería modificarse.
    * Se modifica en RAM, y se vuelcan en el disco pero en una nueva página. La página con los datos viejos queda intacta. Se actualiza también la tabla actual de páginas, para que ahora apunte a la nueva página. La tabla sombra queda apuntando a la página vieja.
* Si todo salió correctamente, se modifica el puntero de la tabla sombra para que apunte al nuevo nodo.
* Se libera el nodo viejo.

### Ante un fallo

* Si ocurrió un fallo luego de obtener la página que se quiere modificar, se deshecha la página nueva, y se toma como válida a la página sombra.
* La tabla sombra siempre tiene información consistente.

### Ventajas

* No requiere mantener un archivo adicional (*log*).
* Recuperación más rápida ante un fallo, ya que la tabla sombra ya es consistente sin necesidad de UNDO o REDO.

### Desventajas

* Requiere dividir la BD en páginas, aumentando la complejidad.
* Genera sobrecarga en entornos concurrentes.
* Puede generar nodos ocupados no referenciados, requiriendo de un *garbage collector* que los libere.

# Transacciones concurrentes

## Entornos concurrentes

* Son entornos que  permiten que varios usuarios ejecuten simultáneamente consultas, inserciones, bajas o modificaciones sobre la BD.
* Requiere asegurarse de que se cumpla la propiedad ACID de *Isolation*, que en entorno monousuario se obtiene automáticamente.
* **Recordatorio:** la propiedad de *Isolation* asegura que cada transacción "actúa como" si fuese la única en el sistema. La ejecución de otra transacción no debe afectarla.

## Planificación en serie

* Una planificación en serie de 2 transacciones t1 y t2, sería ejecutarlas una después de la otra. Es decir, primero se hace t1, y luego se hace t2.
* En general, un entorno concurrente con N transacciones en ejecución puede generar N! planificaciones en serie diferentes.

## Planificación concurrente

* Una planificación concurrente consiste en hacer, por ejemplo:
```
Parte1 t1
Parte1 t2
Parte2 t1
Parte2 t2
```
* Instrucciones conflictivas: son aquellas instrucciones en las que alguna de las 2 instrucciones escribe un registro, y la otra lee o escribe el mismo registro.
* Para que una planificación concurrente sea correcta, se debe poder llegar a una planificación equivalente a la planificación en serie intercambiando instrucciones no conflictivas de lugar. Se dice que la planificación es, entonces, **serializable**.

## Control de bloqueo

* Para que el DBMS se pueda dar cuenta qué planificación es serializable, se necesita alguna implementación más allá de la definición dada. Estos métodos son los siguientes:

### Protocolo de bloqueo

* El método de bloqueo se basa en que una transacción debe solicitar el registro con el cual desea operar, y tenerlo en su poder hasta que no lo necesite más.
* **Bloqueo exclusivo:** quiero escribir al registro, así que nadie puede leerlo ni escribirlo.
* **Bloqueo compartido:** quiero leer al registro, nadie puede escribirlo, pero todos pueden leerlo.
* Cuando una transacción pide un bloqueo y no se lo conceden se puede:
    * Esperar hasta que se libere el registro
    * Abortar la transacción y empezar otra
* Como lo que se bloquea/desbloquea son registros, se dice que la granularidad es de 1 registro. Podría aplicarse una granularidad de 1 tabla, o incluso de toda la BD
* Nota: todos los bloqueos se hacen al principio y todas las liberaciones se realizan al final. Esto se llama protocolo de 2 fases. No se puede hacer en una transacción:
```
bloqueo(x)
libero(x)
bloqueo(y)
libero(y)
```
* Se tendrían que hacer todos los bloqueos al principio y luego todas las liberaciones.

#### Deadlock

* Puede suceder que dos transacciones estén usando 2 registros distintos, y ambas soliciten bloqueo del registro que está usando la otra. Como ninguna de las 2 puede continuar su ejecución, se produce un **deadlock**.
* La solución es que una de las transacciones aborte y se reemplace por una nueva transacción.

### Protocolo basado en hora de entrada

* Cada registro sabe la última transacción `T-r` que lo leyó, y la última transacción `T-w` que lo escribió.
* Las transacciones están numeradas según se generaron: t1, t2, t3, etc. El número sería la "hora de entrada"
* Una transacción no puede leer un registro que fue modificado por otra transacción posterior a ella.
    * **Ejemplo:** t9 intenta leer un registro que fue modificado por última vez por T10. Como 10>9, se niega el acceso, y se ejecuta una transacción idéntica a t9, pero con una nueva hora de entrada posterior.
* Una transacción no puede escribir un registro que fue leído por otra transacción posterior a ella.
    * **Ejemplo:** t4 intenta escribir un registro que fue leído por última vez por t5. Como 5>4, se niega el acceso, y se ejecuta una transacción idéntica a t4, pero con una nueva hora de entrada posterior.
* Una transacción no puede escribir un registro que fue escrito por última vez por otra transacción posterior a ella.
    * **Ejemplo:** t4 intenta escribir un registro que fue escrito por última vez por t5. Como 5>4, se niega el acceso, y se ejecuta una transacción idéntica a t4, pero con una nueva hora de entrada posterior.
* Este protocolo no produce *deadlock*

## Otras operaciones concurrentes

* Operaciones de SQL como delete e insert también requieren controles concurrentes (ya sean bloqueos u hora de entrada).

## Bitácora en entornos concurrentes

* Funciona de manera similar a entornos monousuario.

### Checkpoints

* En entornos concurrentes, es difícil encontrar un punto en el que no haya ninguna transacción en curso, por lo que se dificulta la decisión de donde poner un checkpoint.
* La solución es que el checkpoint incluye una lista de las transacciones que aún no terminaron su ejecución (no hicieron commit). Por ejemplo, si se guarda `<checkpoint, t1>`, indica que todas las transacciones anteriores al checkpoint se ejecutaron correctamente sin inconsistencias, excepto t1, que aún no terminó.

### Retroceso en cascada

* Si se están ejecutando las transacciones t1, t2 y t3 concurrentemente, y estas son conflictivas, esto hace que cambie la manera de recuperarse ante un fallo.
* Si falla una transacción, por ejemplo t1, se deben deshacer todos los cambios a la BD que hayan llegado a hacer t1, t2 y t3. Todas las transacciones fallan y se tendrían que volver a ejecutar.