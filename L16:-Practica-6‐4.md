![](https://github.com/myTeachingURJC/2019-20-LAB-AO/blob/master/wiki/L13/Portada/Portada.svg)

# L16: Multiplicaciones/Divisiones. Unit TESTS  

* **Objetivos de la sesión**: 
  * 🚧 TODO 🚧

# Contenido

* [Introducción](#introducci%C3%B3n)  
* [Multiplicación: Algoritmo básico](#multiplicaci%C3%B3n-algoritmo-b%C3%A1sico)  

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

i. Si $$a < b, n=a, v=b$$  
ii. En caso contrario, $$n=b, v=a$$  
iii. Continuar por el paso 1 del algoritmo  

Esta multiplicación se implementa en la función **mul_basic** dentro del fichero **math.s**

```asm
    .text
mul_basic:
 #----------------------------------------------------------------
 #-- mul_basic(a,b): Multiplicación de numeros enteros
 #--
 #--   * si --> Single Integer (32 bits)
 #--   * 3 --> Un total de 3 operandos: 2 entradas + resultado
 #--
 #--  ENTRADA:
 #--    - a0 (a): Operador 1
 #--    - a1 (b): Operador 2
 #--
 #--  SALIDA:
 #--    - a0: Resultado (truncado a 32 bits)
 #--
 #-- Algoritmo basico de multiplicacion
 #----------------------------------------------------------------
    .global mul_basic

    #-- Implementacion 1: Basado en la definicion de multiplicacion
    #-- a.b = b + b +...+ b (a veces) = a + a +...+ a + a (b veces)

    #-- De forma generica lo ponemos asi:
    #--  n: Numero de repeticiones
    #--  v: Valor a sumar
    #-- n.v = v + v + v + ... + v (n veces)

    #-- Como la multiplicacion es conmutativa, elegimos la expresión
    #-- en la que hay que realizar menos sumas
    #-- Usamos n como el min(a,b)

    #-- Algoritmo:
    #-- Si a < b, n = a, v = b
    blt a0, a1, caso1

    #-- else
    #-- caso 2:
    #-- t0 = n = b
    mv t0, a1
    #-- t1 = v = a
    mv t1, a0
    j mul_basic_cont

 caso1:
 
    #-- caso 1:
    #-- t0 = n = a
    mv t0, a0
    #-- t1 = v = b
    mv t1, a1

 mul_basic_cont:

    #-- Resultado parcial = 0
    li t2, 0

    #--- Bucle principal
 mul_basic_loop:

    #-- Si n es 0, hemos terminado
    beq t0, zero, mul_basic_end

    #-- resultado = resultado + v
    add t2, t2, t1

    #-- n = n - 1
    addi t0, t0, -1

    #-- Repetir
    j mul_basic_loop

 mul_basic_end:

    #-- Devolver resultado
    mv a0, t2
    ret
```

## Ejemplo 1: Tabla de multiplicación del 9

Como ejemplo para probar la multiplicación vamos a hacer un programa que implemente la tabla de multplicar del 9

* **Fichero**: Ej01-tabla-del-9.s

```asm
#-- Ejemplo de prueba de multiplicacion
#-- Implementacion de la tabla del 9

	.include "so.h"
	.include "stdio.h"
	
	.text
	
	#-- Inicializar contador
	li s0, 0
	
	PRINT_STRINGI("Tabla del 9\n")
	PRINT_STRINGI("-----------\n")
	
bucle:
	#-- Multiplicar 9 * n
	li a0, 9
	mv a1, s0
	jal mul_basic
	mv t0, a0
	
	PRINT_INTI(9)
	PRINT_STRINGI(" * ")
	PRINT_INTR(s0)
	PRINT_STRINGI(" = ")
	PRINT_INTR(t0)
	PRINT_CHARI('\n')
	
	#-- Si n==10, terminar
	li t0, 10
	beq s0, t0, fin
	
	#-- n = n + 1
	addi s0, s0, 1
	
	#-- Repetir
	j bucle
	
fin:
	
	EXIT
```

Este es el resultado:

![](https://github.com/myTeachingURJC/2019-20-LAB-AO/blob/master/wiki/L16/Ej01-mul-basic-1.png)  


🚧 TODO 🚧

* Multiplicacion: Algoritmo mejorado
* Divisiones mediantes restas sucesivas
* Diviciones: Algoritmo mejorado
* Tests unitarios
* Fichero: unittest.s

