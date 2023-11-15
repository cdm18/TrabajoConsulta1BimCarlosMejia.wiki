## Método de Simpson 1/3 para integración mediante aproximación numérica
### Por Carlos Mejia en 14 de Noviembre de 2023

El método de Simpson 1/3 es un método de integración numérica que se utiliza para aproximar el valor de integrales definidas. Se basa en aproximar la función a integrar mediante un polinomio de segundo grado entre cada par de puntos, y luego calcular el área bajo ese polinomio.

Específicamente, dado un intervalo [a,b] y una función f(x), el método divide el intervalo en un número par de subintervalos, calcula el valor de f(x) en los extremos y en el punto medio de cada subintervalo, y luego usa la siguiente fórmula para aproximar la integral:

![image](https://github.com/cdm18/TrabajoConsulta1BimCarlosMejia/assets/115649470/dfd6d2eb-397e-4ccb-b56a-65a3d7ed4c3b)


Donde a, b, y  X̅ (un valor intermedio de a y de b)  son los puntos medios de cada subintervalo, donde X̅ está definida de esta forma:
![image](https://github.com/cdm18/TrabajoConsulta1BimCarlosMejia/assets/115649470/76ca6d66-9eff-48d0-9aa6-cef0472e82a3)


En el código fuente proporcionado, se implementa este método en la función "integracion". Se calcula el punto medio del intervalo y se aplica la fórmula de Simpson con solo 2 subintervalos (dado que el intervalo se divide en 2). Recibiendo una funcion como parámetro, y los intervalos a y  b de tipo Double.

Luego se utiliza esta función para aproximar diversas integrales definidas. Y se calcula el error mediante una funcion sencilla que recibe dos valores, el valor que se haya esperado obtener y el valor aproximado (obtenido en el proceso previo, es decir la integración) comparando con el valor real esperado de cada integral mediante esta fórmula:

![image](https://github.com/cdm18/TrabajoConsulta1BimCarlosMejia/assets/115649470/c398cce2-902a-4f61-8efe-caeaa94f65fd)

Así que en recapitulación, el código implementa el método de Simpson 1/3 para realizar integración numérica y calcular errores de forma más precisa haciendo uso de funciones que son de tipo Double, que reciben valores respectivos para poder realizar de forma mucho más optima el algoritmo.



