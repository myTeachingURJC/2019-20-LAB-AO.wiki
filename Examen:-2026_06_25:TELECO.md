![](https://github.com/myTeachingURJC/2019-20-LAB-AO/raw/master/wiki/Examenes/2019-12-11-Examen-practicas-ASA2/Portada/Portada.png)

# Examen convocatoria extraordinaria: 2026-06-25. TELECO

* Asignatura: Arquitectura de computadores
* Grado: Teleco
* Tiempo: 2h
* Ficheros a entregar:
  * Del ejercicio 1:
    - **main1.s**
  * Del ejercicio 2:
    - **polinomio.s**
    - **main2.s**
* Utiliza la plantilla que se proporciona: [Plantilla.zip](https://github.com/myTeachingURJC/2019-20-LAB-AO/raw/refs/heads/master/wiki/Examenes/2026-06-25-Extra-Teleco/Plantilla/Plantilla.zip)
* Utiliza el fichero so.s proporcionado para las constantes de los servicios del sistema operativo

## Contenido

* [Ejercicio 1 (5 ptos)](#ejercicio-1-5-ptos)
* [Ejercicio 2 (5 ptos)](#ejercicio-2-5-ptos)
* [Evaluación](#evaluaci%C3%B3n)  
  * [Errata en el enunciado](#errata-en-el-enunciado)  
  * [Test automático](#test-autom%C3%A1tico)  
* [Autores](#autores)
* [Licencia](#licencia)
* [Enlaces](#enlaces)

# Ejercicio 1 (5 ptos)

Estamos desarrollando un proyecto software para un procesador RV32I, que NO incluye la instrucción de multiplicación. Para poder realizar multiplicaciones nuestro jefe de proyecto nos proporciona la funcion `mul2u(a,b)`, que realiza la multiplicación de dos operandos sin signo, y devuelve el resultado. Por ejemplo, `mul2u(2,3)` devuelve `6`

El jefe de proyecto necesita que implementemos **un programa principal** para comprobar si `mul2u(a,b)`  funciona correctamente. Este programa de prueba debe funcionar siguiendo este algoritmo:

1. Pedir un numero al usuario (a)
2. Si `a` es un número negativo, saltar al punto 8
3. Pedir un segundo número al usuario (b)
4. Si `b` es un número negativo, saltar al punto 8
5. Realizar la multiplicacion: `res = mul2u(a,b)`
6. Mostrar el mensaje `a * b = res` en la consola
7. Repetir desde el punto 1
8. Terminar

En este pantallazo se muestra un ejemplo de funcionamiento de este programa, cuando el usuario realiza las operaciones `2 * 3`, `8 * 4` y luego introduce `-1` para terminar

![](https://github.com/myTeachingURJC/2019-20-LAB-AO/blob/master/wiki/Examenes/2026-06-25-Extra-Teleco/Ej1.png)

Se pide:

**a)** (5 ptos) Implementar el programa principal de prueba en el fichero `main1.s`

# Ejercicio 2 (5 ptos)

Ahora que ya sabemos que `mul2u(a,b)` funciona, nuestro jefe de proyecto necesita que implementemos la función `polinomio(x)` que evalúa el polinomio x² + x + 1 y devuelve el resultado. Así, polinomio(1) = 3 y polinomio(2) = 7. La función `poliniomio(x)` se debe implementar llamando a la función `mul2u(a,b)`

Para comprobar que `polinomio(x)` funciona, se necesita un programa principal de prueba que evalúe el polinomio para los valores desde `x=0` hasta `x=5`. La salida en la consola de este programa debe ser como se indica en este pantallazo:

![](https://github.com/myTeachingURJC/2019-20-LAB-AO/blob/master/wiki/Examenes/2026-06-25-Extra-Teleco/Ej2.png)

Se pide:

**a)** (3 ptos) Implementar la funcion para evaluar el polinomio (`polinomio`) en el fichero `polinomio.s`

**b)** (2 ptos) Implementar el programa de pruebas para evaluar el polinomio en el fichero `main2.s`

# SOLUCIONES

## Ejercicio 1

* **Fichero**: `main1.s`

```asm

	#-- Servicios del sistema operativo
	.include "so.s"

		.data
msg1:	.string "\nIntroduzca numero a: "
msg2:   .string "Introduzca numero b: "
msg3:   .string " * "
msg4:   .string " = "

	.text

bucle:
	# -------- Pedir numero a
	la a0, msg1
	li a7, PRINT_STRING
	ecall

	# -- Lectura del numero
	li a7, READ_INT
	ecall

	# -- s0: Primero numero
	mv s0, a0

	# --- Si a < 0, terminar
	blt s0, zero, fin


	# ------- Pedir numero b
	la a0, msg2
	li a7, PRINT_STRING
	ecall

	# -- Lectura del numero
	li a7, READ_INT
	ecall

	# -- s1: Segundo numero
	mv s1, a0

	# --- Si b < 0, terminar
	blt s1, zero, fin

	# -- Llamar a mul(a,b)
	mv a0, s0
	mv a1, s1
	jal mul2u

	# -- Guardar resultado en s2
	mv s2, a0

	# -- Imprimir el operando a
	mv a0, s0
	li a7, PRINT_INT
	ecall

	# -- Imprimir el simbolo de multiplicacion
	la a0, msg3
	li a7, PRINT_STRING
	ecall

	# -- Imprimir el operando b
	mv a0, s1
	li a7, PRINT_INT
	ecall

	# -- Imprimir el simbolo de igualdad
	la a0, msg4
	li a7, PRINT_STRING
	ecall

	# -- Imprimir el resultado
	mv a0, s2
	li a7, PRINT_INT
	ecall

	# -- Repetir
	j bucle

	#-- Terminar
fin:
	li a7, EXIT
	ecall
```

## Ejercicio 2

* **Fichero**: `polinomio.s`
```asm

	.globl polinomio

	.text
# --------------------------------------------
# -- polinomio. Funcion para evaluar el polinomio 
# --  p(x) = x² + x + 1
# --
# -- ENTRADAS:
# --  a0: x
# -- SALIDAS:
# --- a0: p(x)
polinomio:

	# -- Se trata de una funcion intermdia
	# -- Hay que crear la pila y guardar la direccion de retorno
	addi sp, sp, -16
	sw ra, 12(sp)

	# -- Calcular p = x² + x + 1
	# --          t1  t0  s0
	#-- a0 = x
	
	# -- s0: x
	mv s0, a0
	
	#-- t0 = x²
	mv a1, a0
	jal mul2u
	
	#-- t1 guarda el resultado parcial
	# -- t1 = x² + x
	add t1, a0, s0
	
	#-- Resultado final
	addi t1, t1, 1
	
	# -- Devolver resultado
	mv a0, t1
	
	# -- Recuerar direccion de retorno
	# -- y liberar la pila
	lw ra, 12(sp)
	addi sp, sp, 16
	
	ret
```

* **Fichero**: `main2.s`
```asm
	#-- Servicios del sistema operativo
	.include "so.s"

	.eqv MAX 5

		.data
msg1:	.string "\nEvaluando polinomio para x="
msg2:   .string " ---> P(x)="

	.text


	# -- Contador
	li s0, 0

bucle:
	# -- Imprimir mensaje
	li a7, PRINT_STRING
	la a0, msg1
	ecall
	
	# -- Imprimir el contador
	mv a0, s0
	li a7, PRINT_INT
	ecall

	# -- Imprimir mensaje del resultado
	la a0, msg2
	li a7, PRINT_STRING
	ecall

	# --- Calcular P(2)
	mv a0, s0
	jal polinomio
	
	#-- Imprimir resultado
	li a7, PRINT_INT
	ecall
	
	# -- Comprobar si hemos llegado al valor maximo
	# -- de x
	li t0, MAX
	beq s0, t0, fin
	
	# -- Incrementar contador
	addi s0, s0, 1
	
	#-- Repetir
	j bucle


	#-- Terminar
fin:
	li a7, EXIT
	ecall
```