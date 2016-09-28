# Mejora de la clase Fraction

***

En cuanto a la clase Fraction se requiere que se amplíe su funcionalidad para permitir sumar la fracción con un entero, sumar la fracción con otra fracción y restar la fracción por un entero.

Para ampliar la funcionalidad se han definido los métodos:
* sumInt(int number) --> Permite sumar un entero a la fracción.
* sumFraction(Fraction fraction) --> Permite sumar dos fracciones.
* restarInt(int number) --> Permite restar un entero a la fracción.

Ninguno de los anteriores métodos devuelve nada porque las funciones simplemente se encargarán de actualizar el nuevo valor de la suma o la resta en los atributos "numerator" y "denominator".

Para facilitar la implementación no se requiere simplificar la fracción, es decir, da igual que el resultado de la operación sea 2/10 que 1/5.

Una vez realizada la implementación de las funciones se deberán ejecutar las pruebas unitarias para comprobar que las nuevas mejoras tienen el funcionamiento esperado.

Para la implementación de esta mejora se deberá crear la rama Feature#04 a partir de la rama develop, y cada programador deberá crearse su propia rama a partir de Feature#04 denominandola Feature#04-X.X, donde las X son las iniciales de cada programador, en mi caso sería Feature#04-D.C. Una vez que el programador haya finalizado su mejora deberá hacer un merge de su rama propia con la rama Feature#04.

El merge de la rama Feature#04 con la develop lo hará el arquitecto del proyecto.

***

Para más información consultar la página principal de la [wiki del proyecto](https://github.com/dchiva/IWVG.SwC.DChiva/wiki/Pr%C3%A1ctica-de-software-colaborativo)