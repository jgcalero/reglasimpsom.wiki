# Programación Funcional y Reactiva
## Higher Order Funtions

*Función de Simpson*
*La función de Simpson es una función matemática que se utiliza para aproximar el valor de una integral definida. La función recibe como entrada la función a integrar, los límites de integración y el número de subintervalos.

La función de Simpson se basa en la aproximación de la función a integrar por un polinomio de segundo grado. El polinomio se construye a partir de los valores de la función en los extremos de cada subintervalo.*

*Objetivos*:
- Aplicar los conocimientos sobre funciones de orden superior.
- Enviar una función como parámetro.
### Descripción:
**Uno de los métodos de integración numérica se denomina como Simpson 1/3. Ese
método estable lo siguiente:**

![image](https://github.com/jgcalero/reglasimpsom/assets/132386033/be7a2277-bf82-469d-9d79-603623915bc3)

En donde:
![image](https://github.com/jgcalero/reglasimpsom/assets/132386033/4393e0d3-c439-43df-8f71-28098d9ab1db)

Un ejemplo de aproximación es el siguiente:
![image](https://github.com/jgcalero/reglasimpsom/assets/132386033/710a344b-2dae-4d3c-ba30-0e11bf6f2d85)

Utilizando los conceptos expuestos anteriormente debe:
1. Crear una función con nombre (integracion) que use el método de Simpson para
   calcular el valor aproximado de cualquier función . Se recomienda analizar lo
   siguiente:
   - *El tipo de dato que devolverá la función integracion*
La función devuelve un tipo de dato double
   
   - *¿Cuáles son los parámetros que recibe la función?*
La función integración recibe tres parametros: una función de tipo double que devuelve un double, y dos enteros (a,b).
   
 
### Creación de la función con nombre (integracion) que use el método de Simpson para calcular el valor aproximado de cualquier función.

### Calcula el error que se presenta en cada aproximación
El error es igual al valor absoluto de la resta entre el valor esperado y el valor obtenido, así:
   math
   |valorEsperado -valorObtenido|
   
   Para calcular el error, debes elaborar una función que haga el cálculo respectivo.

### Código
```scala
/*Metodo de integración númerica Simpson*/

//Función de tipo Double que devuelve un double
def integracion(f:Double => Double, a:Int, b:Int): Double = {
    val h =(a+b)/2
    (b-a)*(f(a)+ (4*f(h))+ f(b))/6
}

//función math.pow es para obtener la potencia
//función math.exp es para obtener la función de e
//función math.sqrt es para obtener la raíz cuadrada
val funcion1: (Double)=> Double =(x:Double) => -math.pow(x,2)+(8*x)-12
val funcion2: (Double)=> Double=(x:Double) => 3*math.pow(x,2)
val funcion3: (Double)=> Double=(x:Double) => x + (2*math.pow(x,2))-math.pow(x,3)+ (5*math.pow(x,4))
val funcion4: (Double)=> Double=(x:Double) => ((2*x)+1)/(math.pow(x,2)+x)
val funcion5: (Double)=> Double=(x:Double) => math.exp(x)
val funcion6: (Double)=> Double=(x:Double) => 1 / math.sqrt(x-1)
val funcion7: (Double)=> Double=(x:Double) => 1/ (1+math.pow(x,2))

val valor_f1 = integracion(funcion1,3,5)
val valor_f2 = integracion(funcion2,0,2)
val valor_f3 = integracion(funcion3,-1,1)
val valor_f4 = integracion(funcion4,1,2)
val valor_f5 = integracion(funcion5,0,1)
val valor_f6 = integracion(funcion6,2,3)
val valor_f7 = integracion(funcion7,0,1)

//función math.abs sirve para obtener el valor absoluto
def error_aproximacion(v_esperado: Double, x: Double): Double = math.abs(v_esperado - x)

error_aproximacion(v_esperado = 7.33,valor_f1)
error_aproximacion(v_esperado = 8.0,valor_f2)
error_aproximacion(v_esperado = 3.333,valor_f3)
error_aproximacion(v_esperado = 1.09861,valor_f4)
error_aproximacion(v_esperado = 1.71828,valor_f5)
error_aproximacion(v_esperado = 0.828427,valor_f6)
error_aproximacion(v_esperado = 0.785398,valor_f7)
