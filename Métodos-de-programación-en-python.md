# Metodos
Los métodos describen el comportamiento de los objetos de una clase. Estos representan las operaciones que se pueden realizar con los objetos de la clase,

La ejecución de un método puede conducir a cambiar el estado del objeto.

Se definen de la misma forma que las funciones normales pero deben declararse dentro de la clase y su primer argumento siempre referencia a la instancia que la llama, de esta forma se afirma que los métodos son **funciones**, adjuntadas a **objectos**.

Usted puede encontrar ejemplos en las funciones de **cadena de caracteres**, **listas**, **diccionarios**, etc.

# Ámbito de los métodos

Los métodos cuentan con un espacio de nombres propio. En caso de no encontrar un nombre en su ámbito local, buscará en el ámbito superior hasta encontrar alguna coincidencia.

Los métodos pueden acceder y crear atributos dentro del objeto al que pertenecen, anteponiendo la palabra **self** y el operador de atributo `"."` antes del nombre del atributo en cuestión.

# Métodos especiales

Las clases en Python cuentan con múltiples métodos especiales, los cuales se encuentran entre dobles guiones bajos `____metodo__()`.

Los métodos especiales más utilizados son **`__init__()`**, **`__str__()`** y **`__del__()`**.

* El método **`__str__()`** es un método especial, el cual se ejecuta al momento en el cual un objeto se manda a mostrar, es decir es una cadena representativa de la clase, la cual puede incluir formatos personalizados de presentación del mismo.

  def `___str__(self)`:**`"Devuelve una cadena representativa de Persona"`**
        
* El método **`__del__()`** es un método especial, el cual se ejecuta al momento en el cual un objeto es descartado por el intérprete. El comportamiento de **`__del__()`** es muy similar a los `“destructores”` en otros lenguajes.

# Métodos de clase

En ocasiones es necesario contar con métodos que interactúen con elementos de la clase de la cual el objeto es instanciado. Python permite definir métodos de clase para esto.

Los métodos de clase son aquellos que están ligados directamente con los atributos definidos en la clase que los contiene. Para definir un método de clase se utiliza el decorador **@classmethod** y por convención se utiliza **cls** como argumento inicial en lugar de **self**.

Del mismo modo, los métodos de clase utilizan el prefijo **cls** para referirse a los atributos de la clase.

**`class (<Clase>)(object):`**

``...``   
``...``

**@classmethod**

**`def <metodo>(cls, <argumentos>):`**

``...``   
``...``

# Métodos estáticos

Los métodos estáticos hacen referencia a las instancias y métodos de una clase. Para definir un método estático se utiliza el decorador **@staticmethod** y no utiliza ningún argumento inicial.

Al no utilizar **self**, los métodos estáticos no pueden interactuar con los atributos y métodos de la instancia.

Para referirse a los elementos de la clase, se debe utilizar el nombre de la clase como prefijo.

**`class <Clase>(object):`**

``...``   
``...``

**@staticmethod**   

**``def <metodo>(<argumentos>):``**       
``...``   
``...``