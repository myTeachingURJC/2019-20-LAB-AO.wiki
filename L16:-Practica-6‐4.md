![](https://github.com/myTeachingURJC/2019-20-LAB-AO/blob/master/wiki/L13/Portada/Portada.svg)

# L16: Multiplicaciones/Divisiones. Unit TESTS  

* **Objetivos de la sesión**: 
  * 🚧 TODO 🚧

# Contenido

* [Introducción](#introducci%C3%B3n)  
* [Multipicación: Algoritmo básico](#multiplicaci%C3%B3n-algoritmo-b%C3%A1sico)  

🚧 TODO 🚧

# Introducción

Para programar los **sistemas empotrados** desde **cero**, lo primero que necesitamos en un **sistema de entrada/salida de bajo nivel**, que nos permite enviar caracteres a la consola y recibir datos a través del teclado. Esto ya lo tenemos solucionado en la sesión anterior, y tenemos las funciones *puts()* y *gets()* en la biblioteca **stdio.s**

Para seguir ampliando esta biblioteca necesitamos primero implementar las operaciones de **multiplicación** y **división**. Si estamos trabajando con un RV32IM, disponemos de las instrucciones **mul** y **div**. PERO si tenemos un **RV32I**, no disponemos de ellas, y por tanto hay que implementarlas por software. Ese es el objetivo principal de esta sesión. Estas funciones, junto a alguna más, las situaremos en la biblioteca **math.s**

Aprovecharemos también para crear **funciones de verificación** de estas operaciones. Es lo que denominamos **tests unitarios**. Desarrollaremos la biblioteca **unittest.s** para este propósito

Por el camino introduciremos el fichero **stack.h** que incluye **macros** muy útiles para **trabajar con la pila** y las funciones intermedias. Nos será de mucha utilidad en las sesiones siguientes

# Multiplicación: Algoritmo básico

Vamos a realizar una primera implementación de la multiplicación basada en la **definición. La expresión *n.v*, donde *n* y *v* son dos números enteros de 32 bits, significa que hay que sumar *v* consigo mismo *n* veces. Es decir, que $$nv=v+v+...+v$$ (n veces). Como la multiplicación es **conmutativa**, esa misma definición es válida para *vn*

Por tanto, para hacer la multiplicación basta con hacer un bucle que se repite *n* veces donde en cada pasada se agrege *v* al resultado parcial. Este es el algoritmo:

1. Inicializar el resultado parcial: $$m = 0$$
2. Si $$n == 0$$, saltar al paso 6
3. Actualizar el resultado parcial: $$m = m + v$$
4. Decrementar *n*: $$n = n - 1$$
5. Repetir desde el punto 2
6. El resultado de la multiplicación está en *m*

El bucle principal se repite *n* veces. Pero como la multiplicación es conmutativa, también podría repetirse *v* veces y en cada pasada sumar *n*. Nos interesa que este bucle tarde lo menos posible por lo que lo podemos mejorar si usamos como *n* el valor **mínimo** entre los dos operandos. Así, antes de realizar la multiplicación $$a.b$$ podemos hacer estos pasos:

0.1. Si $$a < b, n=a, v=b$$  
0.2. En caso contrario, $$n=b, v=a$$  
0.3. Continuar por el paso 1 del algoritmo  


🚧 TODO 🚧

* Multiplicacion: Algoritmo mejorado
* Divisiones mediantes restas sucesivas
* Diviciones: Algoritmo mejorado
* Tests unitarios
* Fichero: unittest.s

