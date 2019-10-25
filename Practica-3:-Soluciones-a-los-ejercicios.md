![](https://github.com/myTeachingURJC/2019-20-LAB-AO/raw/master/wiki/Soluciones-ejercicios/Portada/Portada-P3.png)

# Práctica 2: Soluciones a los ejercicios

**Soluciones** comentadas a los **ejercicios propuestos** en las **sesiones de la práctica 3**. Antes de ver las soluciones es importante que hayas **intentado hacer** los ejercicios por tu cuenta
  
## Contenido

* [Práctica 3](https://github.com/myTeachingURJC/2019-20-LAB-AO/wiki/Practica-3:-Soluciones-a-los-ejercicios#pr%C3%A1ctica-3)  
  * [Sesión 7](https://github.com/myTeachingURJC/2019-20-LAB-AO/wiki/Practica-3:-Soluciones-a-los-ejercicios#sesi%C3%B3n-7)  
    * [Ejercicio 1](#ejercicio-1)  
    * [Ejercicio 2](#ejercicio-2)  
    * [Ejercicio 3](#ejercicio-3)  

* TODO
* [Autores](#autores)
* [Licencia](#licencia)
* [Enlaces](#enlaces)

## Práctica 3

### Sesión 7

Solución a los ejercicios de la [Sesión de laboratorio L7:3-1](https://github.com/myTeachingURJC/2019-20-LAB-AO/wiki/L7:-Practica-3)

#### Ejercicio 1

La **comparación** de dos números introducidos por el usuario se puede hacer de muchas formas. Sin embargo, en este ejercicio nos piden explícitamente que usemos **beq**. Siguiendo las prácticas de buena programación, en este programa hay un **único punto de entrada** y un **único punto de salida**

```asm
#-- Solucion Ejercicio 1
#-- Pedir dos numeros al usuario y comprobar si son iguales

	.include "servicios.asm"
	
	.data
	
	         #-- Mensajes a sacar por la consola
msg_iguales:    .string "IGUALES"
msg_no_iguales: .string "DIFERENTES"
msg_num:	.string "Introduce un numero: "

	.text
	
	#-- Pedir los dos numeros al usuario y guardarlos en los
	#-- registros t0 y t1
	
	#-- Print "Introduce un numero"
	la a0, msg_num
	li a7, PRINT_STRING
	ecall
	
	#-- Leer primer entero (t0)
	li a7, READ_INT
	ecall
	mv t0, a0
	
	#-- Print "Introduce un numero"
	la a0, msg_num
	li a7, PRINT_STRING
	ecall
	
	#-- Leer primer entero (t1)
	li a7, READ_INT
	ecall
	mv t1, a0
	
	#----- Realizar la comparacion
	beq t0, t1, iguales
	
	#-- NO son iguales
	la a0, msg_no_iguales
	li a7, PRINT_STRING
	ecall
	
	b fin

	#-- Son iguales
iguales:
	la a0, msg_iguales
	li a7, PRINT_STRING
	ecall	
	
	
	#--- PUNTO DE SALIDA
fin:	li a7, EXIT
	ecall
```

#### Ejercicio 2

Ahora nos piden **explícitamente** que implementemos la misma comparación, pero usando la condición de **NO igualdad** (bne)

```asm
#-- Solucion Ejercicio 2
#-- Pedir dos numeros al usuario y comprobar si son iguales
#-- Hay que usar la instruccion bne

	.include "servicios.asm"
	
	.data
	
	         #-- Mensajes a sacar por la consola
msg_iguales:    .string "IGUALES"
msg_no_iguales: .string "DIFERENTES"
msg_num:	.string "Introduce un numero: "

	.text
	
	#-- Pedir los dos numeros al usuario y guardarlos en los
	#-- registros t0 y t1
	
	#-- Print "Introduce un numero"
	la a0, msg_num
	li a7, PRINT_STRING
	ecall
	
	#-- Leer primer entero (t0)
	li a7, READ_INT
	ecall
	mv t0, a0
	
	#-- Print "Introduce un numero"
	la a0, msg_num
	li a7, PRINT_STRING
	ecall
	
	#-- Leer primer entero (t1)
	li a7, READ_INT
	ecall
	mv t1, a0
	
	#----- Realizar la comparacion
	bne t0, t1, diferentes
	
	#-- Son iguales
	la a0, msg_iguales
	li a7, PRINT_STRING
	ecall
	
	b fin

	#-- Son diferentes
diferentes:
	la a0, msg_no_iguales
	li a7, PRINT_STRING
	ecall	
	
	
	#--- PUNTO DE SALIDA
fin:	li a7, EXIT
	ecall
```

#### Ejercicio 3

TODO

# Autores

* [Katia Leal Algara](https://gsyc.urjc.es/~katia/)
* [Juan González-Gómez](https://github.com/Obijuan) (Obijuan)

![](https://raw.githubusercontent.com/myTeachingURJC/2019-20-LAB-AO/master/wiki/Portada/logos-urjc-gsyc-peloto.png)

# Licencia

![](https://github.com/Obijuan/digital-electronics-with-open-FPGAs-tutorial/raw/master/wiki/portada/attribution-share-alike-creative-commons-license.png)

# Enlaces

* [Simulador RARS, en github](https://github.com/TheThirdOne/rars)
* [Universidad Rey Juan Carlos de Madrid](https://www.urjc.es/)
* [Escuela Técnica Superior de Ingeniería de Telecomunicaciones (URJC)](https://www.urjc.es/universidad/facultades/escuela-tecnica-superior-de-ingenieria-de-las-telecomunicaciones/content/etsit-escuela-tecnica-superior-de-ingenieria-de-telecomunicacion)