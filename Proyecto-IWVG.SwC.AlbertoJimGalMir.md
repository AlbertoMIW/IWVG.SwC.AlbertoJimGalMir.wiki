# Proyecto IWVG.SwC.AlbertoJimGalMir

Se parte de un proyecto ya desarrollado llamado "IWVG.SwC.AlbertoJimGalMir", y se pretende realizar una ampliación del mismo.

En la actualidad, el proyecto consta de cuatro clases:

* **Point.java** - maneja coordenadas de dos dimensiones, ofreciendo diversas funcionalidades
* **User.java** - almacena un identificador, el nombre y apellido, controlando el formato del mismo y mostrando diferentes representaciones
* **DecimalCollection.java** - maneja una colección de valores decimales de tipo double
* **Fraction.java** - maneja fracciones matemáticas

Las mejoras consistiran en:

Apmliacion de las clases Point, User y DecimalCollection, y TRES ampliaciones para Fraction, una para cada programador. Cada ampliación de clase debe ir acompañada con sus ampliaciones de test.

## Importante antes de empezar
Una vez que termines tu mejora, deberás pasar los test, y si no hay errores, realizar la fusión con la rama develop. Finalmente hay que cerrar el ticket en la plataforma GitHub.

### Nomenclatura a seguir en las RAMAS

Para cada mejora que se realice se debe crear una rama nueva en eclipse, la cual debe partir desde la rama develop en su versión más actualizada en el repositorio remoto.

El nombre de la rama debe comenzar con la palabra "feature#", seguida del número de la mejora, si este es menor a diez (10) se debe colocar un 0 antes.
> Ejemplo: feature#11 o feature#02

### Como crear RAMAS

1. Actualizar el proyecto mediante FECTH 
2. CHECKOUT en la rama develop 
3. MERGE con la rama "origin/develop" del repositorio remoto para partir del ultimo codigo actualizado.
4. Creacion de uan nueva rama, Ejempo: "feature#01" y CHECKOUT en ella.
5. Se hacen los cambios que queramos en el codigo 
6. Comprobamos los test de JUnit con respecto a los rcambios realizados y vemos que estan todos OK.
7. COMMIT del proyecto
8. PUSH del proyecto
9. CHECKOUT ahora sobre la rama develop (comprobamos que estemos en el mismo nivel que origin/develop si no hay conflictos)
10. En la ventana, "GIT Repositories" de Eclipse, click derecho sobre la rama develop (recordamos que es la activa), y click en MERGE. 
11. Seleccionamos la nueva rama de mejora, "feature#03" y marcamos la opcion de forzar un nuevo commit.
12. PUSH del proyecto


## Feature01

En la clase **Point.java**, se pretende añadir un nuevo método llamado "fusion", el cual suma las dos coordenadas del punto y retorna el resultado.

> De tal manera, que si tenemos por ejemplo, el Punto P=(1,2), el resultado de la fusion es 1+2=3.

**_Recuerda que debes generar tambien el/los metodo/s de prueba con JUnit que prueben las nuevas modificaciones._**

## Feature02

En la clase **User.java**, se pretende añadir un nuevo método llamado "getNameUpperCase", el cual devuelve como String el nombre de un usuario en mayusculas.

> De tal manera, que si tenemos por ejemplo, como nombre de usuario "Pedro", el resultado de "getNombreMayusculas" retornara "PEDRO".

**_Recuerda que debes generar tambien el/los metodo/s de prueba con JUnit que prueben las nuevas modificaciones._**

## Feature03

En la clase **DecimalCollection.java**, se pretende añadir un nuevo método llamado "getPrimeraPosicion". El metodo solo consigue la primera posicion de la coleccion y la devuelve.

> De tal manera, que si tenemos C = [44,22,11,33], el metodo nos retornara "44".

**_Recuerda que debes generar tambien el/los metodo/s de prueba con JUnit que prueben las nuevas modificaciones._**

## Feature04

En la clase **Fraction.java**, se pretende añadir un nuevo método llamado "invertirFraccion", el cual devuelve una nueva fraccion que tiene como numerador el denominador y como denominador el numerador del objeto fracción que la ejecuta. 

> De tal manera, que si tenemos por ejemplo, la fraccion F1=(1/4), el resultado de "invertirFraccion" es F2=(4/1). Recalcar que el objeto F2 es uno nuevo y no una modificacion de F1.

**_Recuerda que debes generar tambien el/los metodo/s de prueba con JUnit que prueben las nuevas modificaciones._**

## Feature05

En la clase **Fraction.java**, se pretende añadir un nuevo método llamado "addOneToNumerator", el cual suma +1 al numerador.

> De tal manera, que si tenemos por ejemplo, la fraccion F1=(1/4), el resultado de "addOneToNumerator" es F1=(2/4).

**_Recuerda que debes generar tambien el/los metodo/s de prueba con JUnit que prueben las nuevas modificaciones._**

## Feature06

En la clase **Fraction.java**, se pretende añadir un nuevo método llamado "resta1Numerador", el cual resta -1 al numerador.

> De tal manera, que si tenemos por ejemplo, la fraccion F1=(1/4), el resultado de "resta1Numerador" es F1=(0/4).

**_Recuerda que debes generar tambien el/los metodo/s de prueba con JUnit que prueben las nuevas modificaciones._**

