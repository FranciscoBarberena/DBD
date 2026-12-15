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
* Se revisa completitud (se cubren todos los requerimientos) y corrección
* Se buscan errores
    * Sintácticos: conceptos E-R se usan correctamente
    * Semánticos: conceptos se usan según su definición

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
* Las soluciones son las vistas en la práctica (dejarlo como un atributo simple string, y dejar todos los subatributos en la entidad directamente),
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
* Se puede definir una clave autoincremental como clave primaria.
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
    * Ambas condiciones son verdaderas, por lo que existe una dependencia funcional parcial en la tabla que sería la siguiente: `carrera_que_estudia -> facultad_en_la_que_estudia `
* Problemas que genera:
    * Imaginemos la siguiente persona: `([44.512.450, "Lic. en Sistemas"], "Facultad de Informática")`
    * **Anomalías de modificación:** si modificamos el atributo `facultad_en_la_que_estudia`, y le asignamos el valor "Facultad de Derecho", estamos generando un estado inconsistente en la BD. Es imposible que la persona estudie "Lic. en Sistemas" en la Facultad de Derecho.
    * **Anomalías de inserción:** si queremos insertar la carrera "Ciencia de Datos", pero todavía no existen alumnos que la estudien, no podemos porque no existe un valor asociado al DNI, que es parte de la clave primaria.
    * **Anomalías de borrado:** si queremos borrar a la persona del ejemplo, y él era la única persona que estudiaba "Lic. en Sistemas", estamos borrando también de la BD a la carrera, que no era lo deseado, ya que solo queríamos borrar al alumno.

## Formas normales

### Primera forma normal (1NF)

* Un modelo está en primera forma normal (1NF) si todos los atributos que conforman las tablas del modelo son atributos monovalentes.

### Segunda forma normal (2NF)

* Para definir esta forma, y las siguientes, es necesario ver el apartado de dependencias funcionales previamente explicado.
* Un modelo está en segunda forma normal (2NF) si está en 1NF y, además, no existe en ninguna tabla del modelo una DF parcial.

### Tercera forma normal (3NF)

* 