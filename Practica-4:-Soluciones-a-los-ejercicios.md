# Práctica 4: Soluciones a los ejercicios

**Soluciones** comentadas a los **ejercicios propuestos** en las **sesiones de la práctica 4**. Antes de ver las soluciones es importante que hayas **intentado hacer** los ejercicios por tu cuenta
  
## Contenido

* [Práctica 4](#pr%C3%A1ctica-4)  
  * [Sesión 9](#sesi%C3%B3n-9)
    * [Ejercicio 1](#ejercicio-1)  
    * [Ejercicio 2](#ejercicio-2)  
    * [Ejercicio 3](#ejercicio-3)  
    * [Ejercicio 4](#ejercicio-4)  
* TODO
* [Autores](#autores)
* [Licencia](#licencia)
* [Enlaces](#enlaces)

## Práctica 4

### Sesión 9

Solución a los ejercicios de la [Sesión de laboratorio L9:4-1](https://github.com/myTeachingURJC/2019-20-LAB-AO/wiki/L9:-Practica-4)

#### Ejercicio 1

1. La **función** a implementar **NO tiene parámetros** de entrada ni de salida. Su nomblre es *saludar* por lo que usaremos una etiqueta con ese mismo nombre para definir su **punto de entrada**. Para llamar a la función desde el programa principal usaremos *jal saludar*

```asm
#-- Solución al ejercicio 1-1

	.include "servicios.asm"
	
	    .data
msg_main:   .string "Comienza el programa principal\n"
msg_saludo: .string "Hola!\n"	
	
	.text
	
	#----- PROGRAMA PRINCIPAL ----------------
	
	#-- Imprimir mensaje desde programa principal
	la a0, msg_main
	li a7, PRINT_STRING
	ecall
	
	#-- Llamar a la subrutina
	jal saludar
	
	#-- Terminar (Punto de salida)
	li a7, EXIT
	ecall
	#-----------------------------------------
	
#-------------------------------------------------------------------	
#------ SUBRUTINA: saludar
#------   * Parametros de entrada: Ninguno
#------   * Parametros de salida: Ninguno
#-------------------------------------------------------------------
saludar:  #-- Punto de entrada

	 #-- Saludar
	la a0, msg_saludo
	li a7, PRINT_STRING
	ecall
	
	#-- Retornar (Punto de salida)
	ret
```

Los **datos** de la cadena de saludo están almacenados en el **segmento de datos**, junto a los datos usados por el programa principal. Sin embargo, es más conveniente situar **los datos de la subrutina junto su código**. De esta forma, el p**rograma principal** tendrá su **código** y **sus datos**, y los mismo la **subrutina**: su **código** y sus **datos**.  Es el **enlazador** del simulador el que luego lo junta todo y sitúa todo el código en el segmento de código y todos los datos en el segmento de datos.

El programa es igual, pero ahora también incluimos las **directivas .data** y **.text** para la subrutina:

```asm
#-- Solución al ejercicio 1-1
#-- La subrutina tiene su propio segmento de 
#-- datos y código

	.include "servicios.asm"
	
	    .data
msg_main:   .string "Comienza el programa principal\n"	
	
	.text
	
	#----- PROGRAMA PRINCIPAL ----------------
	
	#-- Imprimir mensaje desde programa principal
	la a0, msg_main
	li a7, PRINT_STRING
	ecall
	
	#-- Llamar a la subrutina
	jal saludar
	
	#-- Terminar (Punto de salida)
	li a7, EXIT
	ecall
	#-----------------------------------------
	
#-------------------------------------------------------------------	
#------ SUBRUTINA: saludar
#------   * Parametros de entrada: Ninguno
#------   * Parametros de salida: Ninguno
#-------------------------------------------------------------------

	     #--- Datos usados sólo por la subrutina
	     .data
msg_saludo: .string "Hola!\n"


	#-- Código de la subrutina
	.text
saludar:  #-- Punto de entrada

	 #-- Saludar
	la a0, msg_saludo
	li a7, PRINT_STRING
	ecall
	
	#-- Retornar (Punto de salida)
	ret
```

2. Ahora nos piden lo mismo, pero **separado en dos ficheros**: Ej1-main1.s y saludar.s

* Fichero con el programa principal: **Ej1-main1.s**

```asm
#-- Solución al ejercicio 1-2

	.include "servicios.asm"
	
	    .data
msg_main:   .string "Comienza el programa principal\n"	
	
	.text
	
	#----- PROGRAMA PRINCIPAL ----------------
	
	#-- Imprimir mensaje desde programa principal
	la a0, msg_main
	li a7, PRINT_STRING
	ecall
	
	#-- Llamar a la subrutina
	jal saludar
	
	#-- Terminar (Punto de salida)
	li a7, EXIT
	ecall
	#-----------------------------------------
```

* Fichero con la subrutina: **saludar.s**

```asm
#-------------------------------------------------------------------	
#------ SUBRUTINA: saludar
#------   * Parametros de entrada: Ninguno
#------   * Parametros de salida: Ninguno
#-------------------------------------------------------------------

	.include "servicios.asm"

	#-- Punto de entrada de la subrutina
	.globl saludar

	     #--- Datos usados sólo por la subrutina
	     .data
msg_saludo: .string "Hola!\n"


	#-- Código de la subrutina
	.text
saludar:  #-- Punto de entrada

	 #-- Saludar
	la a0, msg_saludo
	li a7, PRINT_STRING
	ecall
	
	#-- Retornar (Punto de salida)
	ret
```

Para ejecutarlo deben estar **abiertos ambos ficheros** en las pestañas del editor, y la opción **settings/assemble all files currently open** también activada

3. El fichero con la subrutina NO hay que cambiarlo: es el mismo. Sólo hay editar el programa principal para realizar una segunda llamada a la función saludar:

```asm
#-- Solución al ejercicio 1-3
#-- Se invoca dos veces a la subrutina
#-- de saludo

	.include "servicios.asm"
	
	    .data
msg_main:   .string "Comienza el programa principal\n"	
	
	.text
	
	#----- PROGRAMA PRINCIPAL ----------------
	
	#-- Imprimir mensaje desde programa principal
	la a0, msg_main
	li a7, PRINT_STRING
	ecall
	
	#-- Llamar a la subrutina
	jal saludar
	
	#-- Llamar a la subrutina otra vez
	jal saludar
	
	#-- Terminar (Punto de salida)
	li a7, EXIT
	ecall
	#-----------------------------------------
```

#### Ejercicio 2

Empezamos analizando la **subrutina** (función) que nos piden. Su nombre es *línea*, y tiene sólo un **único parámetro de entrada**. Su **punto de entrada** lo definimos con una **etiqueta** que tenga el **nombre de la función**: linea, y como está en un fichero separado, se debe añadir la directiva **.globl linea**, para indicar al ensamblador que *línea* es una **etiqueta global**, accesible desde otros ficheros

Así, la subrutina es esta, almacenada en su propio fichero:

```asm
#-----------------------------------------------------
#-- SUBRUTINA LINEA
#---  * Entrada: a0: numero de asteriscos a imprimir
#---  * Salida: Ninguna
#-----------------------------------------------------

	.include "servicios.asm"
	
	.globl linea
	
	.text

linea:  #-- PUNTO DE ENTRADA	
	#--- Estamos dentro de una subrutina
	#--- usamos SIEMPRE registros temporales
	#-- t0: contador. Inicializado a 0
	li t0, 0
	
	#-- a0 contiene el numero de asteriscos
	#-- Lo guardamos en t1 para no perderlo
	mv t1, a0
	
bucle:

	#-- Si t0 > t1 --> Terminar
	bge t0, t1, fin

	#-- Imprimir un asterisco
	li a0, '*'
	li a7, PRINT_CHAR
	ecall
	
	#-- Incrementar contador de asteriscos
	addi t0, t0, 1
	
	#-- Repetir bucle
	b bucle
			
	
fin:	
	#-- Retornar
	ret
```

El **programa principal** se muestra a continuación, almacenado en otro **fichero separado**. Se pide al usuario la cantidad de caracters, se invoca a la subrutina línea y se termina

```asm
#-- Solución al ejercicio 2

#-------------------------------------------------------
#-- PROGRAMA PRINCIPAL
#-------------------------------------------------------

	.include "servicios.asm"
	
	.data
msg1:	.string "Introduce el numero de asteriscos: "
	
	.text
	
	#-- Imprimir mensaje 1
	la a0, msg1
	li a7, PRINT_STRING
	ecall
	
	#-- Pedir el numero de asteriscos
	li a7, READ_INT
	ecall
	
	#-- a0 contiene el numero de asteriscos
	
	#-- Llamar a la funcion linea(a0)
	jal linea
	
	#-- Terminar
	li a7, EXIT
	ecall

#--------------------------------------------------------
```

#### Ejercicio 3  

Modificamos primero la **subrutina**. En la **definición de la función** el **primer parámetro** es el **carácter** a usar, y el **segundo parámero** es el **número de caracteres** a imprimir. Por tanto, **hay** que usar el **registro a0** para pasar el carácter y el **registro a1** para el número (y es la única asignación posible. Cualquier otra sería incorrecta)

```asm
#-----------------------------------------------------
#-- SUBRUTINA LINEA
#---  * Entradas:
#---     * a0: Carácter a usar 
#---     * a1: numero de caracteres a imprimir
#---  * Salida: Ninguna
#-----------------------------------------------------

	.include "servicios.asm"
	
	.globl linea
	
	.text

linea:  #-- PUNTO DE ENTRADA	
	#--- Estamos dentro de una subrutina
	#--- usamos SIEMPRE registros temporales
	#-- t0: contador. Inicializado a 0
	li t2, 0
	
	#-- Meter en t0 el carácter
	mv t0, a0
	
	#-- Meter en t1 la cantidad
	mv t1, a1
	
bucle:

	#-- Si t2 > t1 --> Terminar
	bge t2, t1, fin

	#-- Imprimir el caracter
	mv a0, t0
	li a7, PRINT_CHAR
	ecall
	
	#-- Incrementar contador de asteriscos
	addi t2, t2, 1
	
	#-- Repetir bucle
	b bucle
			
	
fin:	
	#-- Retornar
	ret
```

Y este es el nuevo **programa principal**:

```asm
#-- Solución al ejercicio 2

#-------------------------------------------------------
#-- PROGRAMA PRINCIPAL
#-------------------------------------------------------

	.include "servicios.asm"
	
	.data
msg1:   .string "\nIntroduce el caracter: "	
msg2:	.string "\nIntroduce la cantidad: "
	
	.text
	
	#-- Imprimir mensaje 1
	la a0, msg1
	li a7, PRINT_STRING
	ecall
	
	#-- Pedir el caracter
	li a7, READ_CHAR
	ecall
	
	#-- t0 contiene el caracter
	mv t0, a0
	
	#-- Imprimir mensaje 2
	la a0, msg2
	li a7, PRINT_STRING
	ecall
	
	#-- Pedir la cantidad
	li a7, READ_INT
	ecall
	
	#-- t1 contiee el numero de caracteres a imprimir
	mv t1, a0
	
	
	
	#-- Llamar a la funcion linea(car, x)
	mv a0, t0
	mv a1, t1
	jal linea
	
	#-- Terminar
	li a7, EXIT
	ecall

#--------------------------------------------------------
```

#### Ejercicio 4  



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