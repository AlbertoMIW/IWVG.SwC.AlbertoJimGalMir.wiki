# Proyecto IWVG.SwC.AlbertoJimGalMir

Se parte de un proyecto ya desarrollado llamado "IWVG.SwC.AlbertoJimGalMir", y se pretende realizar una ampliación del mismo.

En la actualidad, el proyecto consta de cuatro clases:

* **Point.java** - maneja coordenadas de dos dimensiones, ofreciendo diversas funcionalidades
* **User.java** - almacena un identificador, el nombre y apellido, controlando el formato del mismo y mostrando diferentes representaciones
* **DecimalCollection.java** - maneja una colección de valores decimales de tipo double
* **Fraction.java** - maneja fracciones matemáticas

Las mejoras consistiran en:

Apmliacion de las clases Point, User y DecimalCollection, y TRES ampliaciones para Fraction, una para cada programador. Cada ampliación de clase debe ir acompañada con sus ampliaciones de test y su explicación en la wiki.

## Feature01

En la clase **Point.java**, se pretende añadir un nuevo método llamado "fusion", el cual suma las dos coordenadas del punto y retorna el resultado.

> De tal manera, que si tenemos por ejemplo, el Punto P=(1,2), el resultado de la fusion es 1+2=3.

## Feature02

En la clase **User.java**, se pretende añadir un nuevo método llamado "getNombreMayusculas", el cual devuelve como String el nombre de un usuario en mayusculas.

> De tal manera, que si tenemos por ejemplo, como nombre de usuario "Pedro", el resultado de "getNombreMayusculas" retornara "PEDRO".

## Feature03

En la clase **DecimalCollection.java**, se pretende realizar un cambio de estructura de datos. 
El atributo de la clase DecimalCollection.java  esta declarado como List, una clase genérica. A su vez el constructor de dicha clase construye un "ArrayList".

Se pretende cambiar la estructura de datos empleado en el constructor para que ahora se genere una LinkedList en lugar de un ArrayList.

## Feature04

En la clase **Fraction.java**, se pretende añadir un nuevo método llamado "invertirFraccion", el cual devuelve una nueva fraccion que tiene como numerador el denominador y como denominador el numerador del objeto fracción que la ejecuta. 

> De tal manera, que si tenemos por ejemplo, la fraccion F1=(1/4), el resultado de "invertirFraccion" es F2=(4/1). Recalcar que el objeto F2 es uno nuevo y no una modificacion de F1.

## Feature05

En la clase **Fraction.java**, se pretende añadir un nuevo método llamado "suma1Numerador", el cual suma +1 al numerador.

> De tal manera, que si tenemos por ejemplo, la fraccion F1=(1/4), el resultado de "suma1Numerador" es F1=(2/4).

## Feature06

En la clase **Fraction.java**, se pretende añadir un nuevo método llamado "resta1Numerador", el cual resta -1 al numerador.

> De tal manera, que si tenemos por ejemplo, la fraccion F1=(1/4), el resultado de "resta1Numerador" es F1=(0/4).

