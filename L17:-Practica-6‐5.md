![](https://github.com/myTeachingURJC/2019-20-LAB-AO/blob/master/wiki/L13/Portada/Portada.svg)

# L17: Biblioteca stdio: Salida a alto nivel

* **Objetivos de la sesión**: 
  * 🚧 TODO 🚧

# Contenido

* [Introducción](#introducci%C3%B3n)  
* [Depuración](#depuraci%C3%B3n)  
  * [Encendido de un LED](#encendido-de-un-led)  
  * [Encendido de varios LEDs](#encendido-de-varios-leds-n%C3%BAmeros-en-binario)  
  * [Depuración mediante consola](#depuraci%C3%B3n-mediante-consola)  
* [Función puts(): Imprimiendo cadenas](#funci%C3%B3n-puts-imprimiendo-cadenas)  
  * [Ejemplo 1: Hola mundo](#ejemplo-1-hola-mundo)  
  * [Fichero stdio.h: Macros](#fichero-stdioh-macros)  
  * [Ejemplo 2: Imprimirnedo cadenas con macros](#ejemplo-2-imprimiendo-cadenas-con-macros)  
* [Imprimiendo en memoria](#imprimiendo-en-memoria)  
  * [Función sputs_char(buffer, char)](#funci%C3%B3n-sputs_charbuffer-char)  
    * [Ejemplo 3: Imprimiendo caracteres en memoria](#ejemplo-3-imprimiendo-caracteres-en-memoria)  
    * [Macros](#macros)  
    * [Ejemplo 4: Imprimiendo caracteres en memoria usando macros](#ejemplo-4-imprimiendo-caracteres-en-memoria-usando-macros)  
    * [Pruebas unitarias](#pruebas-unitarias)  
  * [Función sputs(buffer,char)](#funci%C3%B3n-sputsbuffer-char)  
    * [Ejemplo 5: Concatenando cadenas](#ejemplo-5-concatenando-cadenas)  
    * [Macros](#macros-1)  
    * [Ejemplo 6: Concatenando cadenas con macros](#ejemplo-6-concatenando-cadenas-con-macros)  
    * [Pruebas unitarias](#pruebas-unitarias-1)  
* [Codificación BCD](#codificaci%C3%B3n-bcd)  
  * [BCD desempaquetado](#bcd-desempaquetado)  


🚧 TODO 🚧

# Introducción

En la [sesión anterior](https://github.com/myTeachingURJC/2019-20-LAB-AO/wiki/L15:-Practica-6%E2%80%903) vimos cómo funciona la entrada/salida a **bajo nivel**, a través de una **UART**, y cómo al final nos proporciona dos funciones de interfaz: *putchar()* y *getchar()* para realizar la entrada/salida de un carácter. Los **caracteres** son la base de la comunicación hombre-máquina

También vimos cómo implementar la función *puts()*, de **alto nivel**, para imprimir una cadena de caracteres en la pantalla. Esta función la situamos en una biblioteca denominada **stdio.s**

En esta sesión ampliaremos la **biblioteca stdio.s** para imprimir **números** en diferentes bases: unario, binario, octal, decimal y hexadecimal. Todas estas funciones son de alto nivel y en última instancia tienen que llamar a *putchar()*. Nos centraremos únicamente en **la salida**

Nuestra misión es **implementar desde cero** todo el software para convertir un computador RISCV en una herramienta útil. Cuando trabajos en **sistemas reales**, todos las bibliotecas de entrada/salidas nos las proporciona el **fabricante**. Nuestro interés es **crearlas nosotros mismos**, desde cero, para comprenderlas perfectamente

# Depuración

Supongamos que estamos programando un **sistema desde cero**, basado en el RISCV, por ejemplo una **raspberry pi pico 2**. Una de las primeras cosas que hay que implementar es la comunicación mínima con el exterior para indicar que **estamos vivos**. Necesitamos una confirmación de que nuestro software se está ejecutando, y que, por tanto, el hardware está funcionando. Esto típicamente se realiza mediante **el encendido de un LED**

## Encendido de un LED

Esta es la forma más básica de **depuración**. Una vez que somos capaces de encender un LED, ya podemos saber qué parte de nuestro código se ha ejecutado, y cuáles no. También podemos hacer que parpadee a diferentes frecuencas para indicas diferentes situaciones. Para encender un LED ya sabemos que basta con conocer la dirección del puerto se salida y escribir un valor en ella

## Encendido de varios LEDs: Números en binario

Sin embargo, con un LED nuestra **capacidad de depuración** es todavía **muy limitada**. Si queremos saber el valor de un registro, o de una variable, necesitamos **varios LEDs**. Típicamente los LEDs se conectan a un **puerto de salida de 8 bits**, por lo que podemos conocer el valor de un **byte** en **binario**

## Depuración mediante consola

Utilizar 8 LEDs es todavía muy limitado. Sólo podemos observar valores de 8 bits en binario. Tanto los registros como las direcciones son de 32-bits, por lo que se queda corto. Podríamos conectar 32 LEDs. Sin embargo en la mayoría de sistemas empotrados no hay suficientes pines libres para esto

La siguiente opción de depuración es utilizar **la consola** a través de la **UART**. Si somos capaces de transmistir **un carácter** (un byte), entonces ya podemos construir **mensajes de texto**, lo que nos ayudará mucho con la tarea de depuración

Las consolas son de caracteres. Nos permiten mostrar caracteres fácilmente... sin embargo, **¿Cómo podemos mostrar números?** ¿Cómo podemos mostrar en la consola el valor de un registro?. Esto **NO es trivial**. Internamente, la información está almacenada en binario. Necesitamos **convertir** estos números binarios en **caracteres**. Así por ejemplo, supongamos que una determinada variable de memoria tiene almacenado el valor `200`. En realidad se trata de 1 byte, que está en binario `11001000`

![](https://github.com/myTeachingURJC/2019-20-LAB-AO/blob/master/wiki/L17/Intro-01-numeros-consola.svg)  

Para mostrárselo al usuario, hay que convertir este byte en sus diferentes **dígitos**. Esto depende de cómo lo queramos representar en la consola. Si se hace, por ejemplo, en el sistema decinal, necesitaremos **3 dígitos**, es decir, **3 caracteres**: El `2`, el `0` y el `0`. Si lo queremos mostrar en binario, nececitaremos **8 caracteres**

En esta sesión veremos cómo se implementan las funciones para lograr esta **conversión de binario a cadena**

# Función puts(): Imprimiendo cadenas  

Comenzamos la **implementación de stdio.s** por donde lo habíamos dejado. La primera función (que ya está implementada) es **puts()** que permite imprimir una cadena. Para la impresión de los caracteres se llama a la función de bajo nivel **putchar()**. De las dos implementaciones que teníamos en la sesión anterior, vamos a usar la más cómoda: **io_rars_os.s**. Así veremos la salida en la consola integrada del RARs y **NO** hay que activar la herramienta **Keyboard and Display MMIO Simulator**

## Ejemplo 1: Hola mundo

Los ejemplos que mostraremos utilizan 3 ficheros: Uno es el **programa principal**, que en este ejemplo se llama **Ej01-hola-mundo.s**. El otro es la propia biblioteca **stdio.s**, donde iremos colocando las funciones que vayamos desarrollando. Y el último es el **módulo de entrada/salida de bajo nivel**. En esta sesión utilizaremos **io_rars_so.s**: Es decir, que para imprimir un carácter se llama directamente al servicio del sistema operativo

Si bien vimos en la sesión anterior que para trabajar de manera multiplataforma hay que llamar primero a la función **io_init()** y al terminar a **io_close()**, en estos ejemplos lo vamos a omitir, ya que no es realmente necesario si estamos usando el sistema operativo del RARs. Y así hacemos el código más corto. Sin embargo, si lo queremos hacer multiplataforma sería necesario incluirlos

* **Fichero**: Ej01-hola-mundo.s

```asm

	.include "so.h"

	  .data
msg:  .string "Hola Mundo!\n"

	.text
	
	#-- Imprimir mensaje
	la a0, msg
	jal puts
	
	#-- Terminar
	EXIT
```

Para probarlo abrimos en 3 perstaños los ficheros mencionados anteriormente:

![](https://github.com/myTeachingURJC/2019-20-LAB-AO/blob/master/wiki/L17/Ej01-01-hola-mundo.png)  

Lo ensamblamos y lo ejecutamos. Comprobamos que se obteiene el mensaje `Hola Mundo!` en la consola

![](https://github.com/myTeachingURJC/2019-20-LAB-AO/blob/master/wiki/L17/Ej01-02-hola-mundo.png)  

¡Ya tenemos el entorno listo!

## Fichero stdio.h: Macros

Para simplificar la programación y llamar de manera más sencillas a las funciones de la **bilioteca stdio**, vamos a crear **macros** en el fichero **stdio.h**. Utilizaremos la notación de usar el **nombre de la función EN MAYÚSCULAS** seguido del sufijo I, R ó L para indicar que el parámetro pasado es una **L**iteral, **R**egistro o **L**abel (Etiqueta)

Para acceder a la función **puts()** definimos estas macros:

```asm
#------------------------ PUTS ---------------------------
#------------------------------------------------
#-- Imprimir cadena cuya direccion esta indicada
#-- en el registro proporcionado
#------------------------------------------------
.macro PUTSR(%reg)
  mv a0, %reg
  jal puts
.end_macro

#----------------------------------------
#-- Se pasa como parametro la etiqueta
#----------------------------------------
.macro PUTSL(%label)
  la a0, %label
  jal puts
.end_macro

#-----------------------------------------------
#-- Se pasa como paramtro una cadena LITERAL  
#-----------------------------------------------
.macro PUTSI(%str)
	 .data
msg: .string %str

	.text
	la a0, msg
	jal puts
.end_macro
```

## Ejemplo 2: Imprimiendo cadenas con macros

En este ejemplo se imprimen 3 cadenas de texto utilizando las 3 macros asociadas a la función puts(): **PUTSL**, **PUTSR** y **PUTSI**

* **Ficheros**: Ej02-mensajes-macros.s

```asm
#-- Acceso a puts() mediante macros

	.include "so.h"
	.include "stdio.h"

	  .data
msg1:  .string "Mensaje-1\n"
msg2:  .string "Mensaje-2\n"

	.text
	
	#-- Imprimir mensaje pasando como parametro la etiqueta
	PUTSL(msg1)
	
	#-- Imprimir mensaje pasando la cadena por el registro t0
	la t0, msg2
	PUTSR(t0)
	
	#-- Imprimir mensaje mediante cadena INMEDIATA
	PUTSI("Mensaje-3\n")
	
	#-- Terminar
	EXIT
```

Este es el resultado:

![](https://github.com/myTeachingURJC/2019-20-LAB-AO/blob/master/wiki/L17/Ej02-01-puts-macros.png)  

# Imprimiendo en memoria

Todas las funciones de stdio que vamos a implementar **NO IMPRIMEN DIRECTAMENTE en la consola**, sino que usaremos otro enfoque: **imprimir en la memoria**. Es decir, que las cadenas de caracteres que se tienen que generar, para representar los dígitos de los números, se almacenarán en un **buffer** de memoria. Luego, este buffer se imprime en la consola mediante **puts()**. Lo que hacemos es **dividir** el proceso de impresión en dos partes: una es la **generación** de la cadena de caracteres, y el segundo es su **impresión en la consola**

Por un lado, este enfoque es **más flexible** y permite que los programas puedan generar mensajes en los que se **combinan textos con números**. Basta con ir "imprimiendo en memoria" las distintas partes del mensajes (textos, números...) para obtener la cadena final. Esto simplifica mucho la creación de aplicaciones que usan la consola extensivamente (como por ejemplo el volcado de una zona de memoria)

PERO por otro este enfoque nos permite utilizar **TESTS UNITARIOS** para **verificar** que las funciones **se comportan correctamente**. Basta con **chequear** que **las cadenas generadas en memoria son correctas**. Si se imprimen directamente en la consola, no tenemos forma, desde el RARs, de comprobar si el texto sacado es válido o no

Las funciones que imprimen en memoria comienzan con el prefijo `s` de **string**, precisamente para indicar que su salida es una impresión en memoria en vez de en consola. Así, por ejemplo la función *sputs()* imprime una cadena en memoria, en vez de en la consola

## Función sputs_char(buffer, char)

Esta función permite imprimir un carácter en un buffer de memoria. Este buffer, posteriormente, se puede imprimir usando **puts()**. 
Una de los objetivos de las funciones de impresión en memoria es que se puedan **encadenar** fácilmente. Por ello, la función devuelve el puntero al final de la cadena. De esta forma se puede volver a llamar a la función *sputs_char* sin tener que asignar el puntero al buffer en a0

* Función sputs_char(buffer, char)

```asm
#------------ sputs_char(buffer, car) ------------------------
sputs_char:
	#-------------------------------------------------------------
	#-- sputs_char(buffer, car): Imprimir un caracter en un buffer
	#--
	#-- ENTRADA:
	#--   - a0 (buffer): Puntero al buffer donde escribir el caracter
	#--   - a1 (car): Caracter a escribir
	#-- SALIDA:
	#--   - a0: Puntero al siguiente byte del buffer
	#-------------------------------------------------------------
	.global sputs_char

	#-- Escribir el caracter en el buffer
	sb a1, 0(a0)

	#-- Apuntar a la siguiente posicion
	addi a0, a0, 1

	#-- Escribir un \0
	sb zero, 0(a0)

	#-- Devolver la direccion del final del buffer
	ret
#-------------------------------------------------------------
``` 

### Ejemplo 3: Imprimiendo caracteres en memoria

Este es un ejemplo de utilización de la función *sputs_char()*, en la que se imprime la cadena "HOLA" en memoria, carácter a carácter. Luego se llama a *puts()* para mostrarla en la consola

* Fichero: **Ej03-sputs.s**

```asm
# --
# -- Ejemplo de uso de la funcion sputs_char()
# -- Imprimir en memoria la palabra "HOLA", caracter a caracter

	.include "so.h"
	.include "stdio.h"

	# -- Tamaño maximo del buffer
	.eqv MAX_BUFFER 255

	.data

	# -- Buffer donde realizar las impresiones
buffer:  .space MAX_BUFFER


	.text
	
	#-- s0: Puntero al buffer de impresion
	la s0, buffer
	
	#-- Imprimir caracteres en el buffer
	mv a0, s0
	li a1, 'H'
	jal sputs_char
	
	li a1, 'O'
	jal sputs_char
	
	li a1, 'L'
	jal sputs_char
	
	li a1, 'A'
	jal sputs_char
	
	# -- Imprimir el buffer
	mv a0, s0
	jal puts
	
	#-- Terminar
	EXIT
```

Este es el resultado:

![](https://github.com/myTeachingURJC/2019-20-LAB-AO/blob/master/wiki/L17/Ej03-01-sputs_char-hola.png)  

### Macros

Estas son las dos macros para imprimir un carácter en memoria. La primera toma los mismos dos parámetros de *sputs_char()*: el buffer y el carácter. Sin embargo, la segunda sólo toma un carácter. Es la que permite encadenar varias llamadas

```asm
#---------------------- SPUTS_CHAR ----------------------
.macro SPUTS_CHARI(%buffer, %char)
  la a0, %buffer
  li a1, %char
  jal sputs_char
.end_macro

.macro SPUTS_CHARI(%char)
  li a1, %char
  jal sputs_char
.end_macro
```

### Ejemplo 4: Imprimiendo caracteres en memoria usando macros

Este es el mismo ejemplo anterior, que imprime "HOLA" en memoria carácter a carácter, pero usando las MACROS

* Fichero: **Ej04-sputs-macros.s**

```asm
	.include "so.h"
	.include "stdio.h"

	# -- Tamaño maximo del buffer
	.eqv MAX_BUFFER 255

	.data

	# -- Buffer donde realizar las impresiones
buffer:  .space MAX_BUFFER


	.text
	
	# -- Imprimir caracter en el buffer
	SPUTS_CHARI(buffer, 'H')
	
	#-- Imprimir resto de caracteres en el buffer
	SPUTS_CHARI('O')
	SPUTS_CHARI('L')
	SPUTS_CHARI('A')
	
	#-- Imprimir buffer en la consola
	PUTSL(buffer)
	
	#-- Terminar
	EXIT
```

Este es el resultado:

![](https://github.com/myTeachingURJC/2019-20-LAB-AO/blob/master/wiki/L17/Ej04-01-sputs_char-macro-hola.png)  

### Pruebas unitarias

Estas son las pruebas unitarias, alojadas en el fichero *test-studio.s**

```asm
#----------------------
unittest_sputs_char:
  #-------------------------------------------
  #-- Pruebas unitarias de sputs_char()
  #-------------------------------------------

	STACK16

	TEST_TITTLE("----- sputs_char()--------\n")

	#------- Impresion de un caracter
	TEST_NAME("1")
	SPUTS_CHARI(buffer, 'A')
	ASSERT_STR_EQUAL(buffer, "A")

	#--------- Impresion de dos caracteres
	TEST_NAME("2")
	SPUTS_CHARI(buffer, 'X')
	SPUTS_CHARI('Y')
	ASSERT_STR_EQUAL(buffer, "XY")

	#---- Impresion de tres caracteres
	TEST_NAME("3")
	SPUTS_CHARI(buffer, '1')
	SPUTS_CHARI('2')
	SPUTS_CHARI('3')
	ASSERT_STR_EQUAL(buffer, "123")

	UNSTACK16
	ret
#----------------------
```

Este es el resultado:

```bash
obijuan@JANEL:~/Develop/MyTeachingURJC/2019-20-LAB-AO/wiki/L17/Examples$ ./unittests.sh 
RARS 1.6  Copyright 2003-2019 Pete Sanderson and Kenneth Vollmar

----- sputs_char()--------
> TEST 1....OK!
> TEST 2....OK!
> TEST 3....OK!
obijuan@JANEL:~/Develop/MyTeachingURJC/2019-20-LAB-AO/wiki/L17/Examples$ 
```

## Función sputs(buffer, char)

Esta es la versión de *puts()* pero que escribe una cadena en un buffer de memoria. Devuelve un puntero al final de la cadena para poder encadenarla fácilmente con otras funciones de impresión en el buffer

* Función: sputs(buffer, char)

```asm
#------------ sputs(buffer, cad) -----------------------------
sputs:
	#-----------------------------------------------------------------
	#-- sputs(buffer, cad): Imprimir una cadena en un buffer
	#-----------------------------------------------------------------
	#-- ENTRADA:
	#--   - a0 (buffer): Puntero al buffer donde escribir la cadena
	#--   - a1 (cad): Puntero a la cadena a escribir
	#-- SALIDA:
	#--   - a0: Puntero al siguiente byte del buffer
	#-----------------------------------------------------------------
	.global sputs

	STACK16
	PUSH1(s1)

	#-- Guardar a1
	mv s1, a1

  sputs_loop:

	#-- Leer caracter actual
	lb a1, 0(s1)

	#-- Si es el caracter final, terminar
	beq a1, zero, sputs_end

	#-- Imprimir el caracter actual en el buffer
	#-- Tambien se imprime el \0 final
	jal sputs_char

	#-- Apuntar al siguiente caracter de la cadena
	addi s1, s1, 1

	#-- Repetir
	j sputs_loop

  sputs_end:

	#-- Terinar con \0
	sb zero, 0(a0)

	POP1(s1)
	UNSTACK16
	ret
#-------------------------------------------------------------
```

### Ejemplo 5: Concatenando cadenas

En este ejemplo se concatenan 3 mensajes, imprimiéndolos en el buffer primero y luego mandando el resultado a la consola 

* Fichero: Ej05-sputs-cadenas.s

```asm
#-- Ejemplo de prueba de la funcion sputs()
#-- Concatenacion de cadenas
 
	.include "so.h"
	.include "stdio.h"

	# -- Tamaño maximo del buffer
	.eqv MAX_BUFFER 255

	.data

	# -- Buffer donde realizar las impresiones
buffer:  .space MAX_BUFFER
msg1:    .string "Mensaje1-"
msg2:    .string "Mensaje2-"
msg3:    .string "Mensaje3\n"

	.text
	
	#-- Imprimir mensaje 1
	la a0, buffer
	la a1, msg1
	jal sputs
	
	#-- Concatenar Mensaje 2
	la a1, msg2
	jal sputs
	
	#-- Concatenar mensaje 3
	la a1, msg3
	jal sputs
	
	#-- Imprimir buffer en la consola
	la a0, buffer
	jal puts
	
	#-- Terminar
	EXIT
```

Este es el resultado:

![](https://github.com/myTeachingURJC/2019-20-LAB-AO/blob/master/wiki/L17/Ej05-01-sputs_concat.png)

### Macros

Estas son las dos macros para imprimir una cadena en memoria. La primera toma los mismos dos parámetros de *sputs()*: el buffer y la cadena. Sin embargo, la segunda sólo toma la cdena. Es la que permite encadenar varias llamadas

```asm
#---------------------- SPUTS ----------------------
.macro SPUTSI(%buffer, %str)
  .data
msg: .string %str
  .text
  la a0, %buffer
  la a1, msg
  jal sputs
.end_macro

.macro SPUTSI(%str)
  .data
msg: .string %str
  .text
  la a1, msg
  jal sputs
.end_macro
```

### Ejemplo 6: Concatenando cadenas con macros

Este es el mismo ejemplo que el 5, pero utilizando macros para concatenar las cadenas

* Fichero: Ej06-sputs-concat.s

```asm
	.include "so.h"
	.include "stdio.h"

	# -- Tamaño maximo del buffer
	.eqv MAX_BUFFER 255

	.data

	# -- Buffer donde realizar las impresiones
buffer:  .space MAX_BUFFER

	.text
	
	# -- Imprimir primer mensaje en el buffer
	SPUTSI(buffer, "Mensaje1-")
	
	# -- Imprimir mensaje 2
	SPUTSI("Mensaje2-")
	
	# -- Imprimir mensaje 3
	SPUTSI("Mensaje3\n")
	
	#-- Imprimir buffer en la consola
	PUTSL(buffer)
	
	#-- Terminar
	EXIT
```

Este es el resultado al ejecutarlo:

![](https://github.com/myTeachingURJC/2019-20-LAB-AO/blob/master/wiki/L17/Ej06-01-sputs_concat-macro.png)

### Pruebas unitarias

Estas son las pruebas unitarias, alojadas en el fichero test-studio.s*

```asm
#----------------------
unittest_sputs:
	#-------------------------------------------
	#-- Pruebas unitarias de sputs()
	#-------------------------------------------
	STACK16

	TEST_TITTLE("----- sputs()--------\n")

	#-- Imprimir una cadena vacia
	TEST_NAME("1")
	SPUTSI(buffer, "")
	ASSERT_STR_EQUAL(buffer, "")

	#-- Imprimir una cadena de un caracter
	TEST_NAME("2")
	SPUTSI(buffer, "A")
	ASSERT_STR_EQUAL(buffer, "A")

	#-- Imprimir una cadena de varios caracteres
	TEST_NAME("3")
	SPUTSI(buffer, "Hola Mundo!")
	ASSERT_STR_EQUAL(buffer, "Hola Mundo!")

	#-- Concatenar dos cadenas
	TEST_NAME("4")
	SPUTSI(buffer, "A")
	SPUTSI("B")
	ASSERT_STR_EQUAL(buffer, "AB")

	#-- Concatenar dos cadenas
	TEST_NAME("5")
	SPUTSI(buffer, "Test1-")
	SPUTSI("Test2")
	ASSERT_STR_EQUAL(buffer, "Test1-Test2")

	#-- Concatenar caracter + cadena
	TEST_NAME("6")
	SPUTS_CHARI(buffer, '*')
	SPUTSI("HOLA")
	ASSERT_STR_EQUAL(buffer, "*HOLA")

	#-- Concatenar cadena + caracter
	TEST_NAME("7")
	SPUTSI(buffer, "HOLA")
	SPUTS_CHARI('*')
	ASSERT_STR_EQUAL(buffer, "HOLA*")

	UNSTACK16
	ret
#----------------------
```

Este es el resultado:

```bash
obijuan@JANEL:~/Develop/MyTeachingURJC/2019-20-LAB-AO/wiki/L17/Examples$ ./unittests.sh 
RARS 1.6  Copyright 2003-2019 Pete Sanderson and Kenneth Vollmar

----- sputs()--------
> TEST 1....OK!
> TEST 2....OK!
> TEST 3....OK!
> TEST 4....OK!
> TEST 5....OK!
> TEST 6....OK!
> TEST 7....OK!
obijuan@JANEL:~/Develop/MyTeachingURJC/2019-20-LAB-AO/wiki/L17/Examples$ 
```

# Codificación BCD

Para realizar la **conversión** de un número a una **cadena de caracteres ASCII** lo primero es obtener los **dígitos** de manera individual. Así por ejemplo, si en un registro de la cpu tenemos almacenado el número '73', hay que obtener los dígitos '7' y '3', y con ellos construir la cadena ascii "73", que es la que se imprime en la consola

Como paso intermedio, los dígitos los representaremos usando el **código BCD natural**, en el que se usan **4 bits** para cada dígito, y el sistema binario. Como se usan 4 bits, podemos representar un total de **16 dígitos**. En el sistema decimal (base 10) sólo usamos 10 dígitos (del 0 al 9) pero en el hexadecimal 16. Por ello, la codificación BCD nos permite representar los dígitos de los números de base 2 (binarios) hasta base 16 (hexadecimales)

| Código BCD | Dígito |
|------------|--------|
|  0000      |  0     |
|  0001      |  1     |
|  0010      |  2     |
|  0011      |  3     |
|  0100      |  4     |
|  0101      |  5     |
|  0110      |  6     |
|  0111      |  7     |
|  1000      |  8     |
|  1001      |  9     |
|  1010      |  A     |
|  1011      |  B     |
|  1100      |  C     |
|  1101      |  D     |
|  1110      |  E     |
|  1111      |  F     |

Para representar números de más de 1 dígito se agrupan estos grupos de 4 bits de diferentes maneras, dando lugar a 2 tipos de códigos: El **BCD empaquetado** (packed BCD) y el **BCD desempaquetado** (unpacked BCD)

## BCD desempaquetado



🚧 TODO 🚧
* Conversion numero --> string. Paso intermedio BCD

🚧 TODO 🚧
* Codificación de hasta 16 símbolos
* Explicación del código BCD, y de la nomeclatura
  * BCD empaquedado: packed BCD
  * BCD desempaquetado: unpacked BCD
* Función BCD_to_ascii(): Convertir un digito bcd (4-bits) en su caracter ascii correspondiente
* Ejemplo 7: Uso de BCD_to_ascii --> Tabla de conversion: 0,1,2...'A'..'F'


🚧 TODO 🚧
* valor --> BCD -->  cadena
* Tamaño del BCD es variable
  - binario: 1
  - octal: 3
  - decimal: 4
  - hexa: 4
* BCD_get_digit(value, pos, size): Obtener el digito BCD situado en la posicion pos. Los digitos bcd son de tamaño size
  - BCD_get_digit(0x1F, 0, 4) = 0xF. Digito hexa de la posicion 0
  - BCD_get_digit(0xCAFEBACA, 7, 4) = 0xC. Digito hexa de la posicion 7
  - BCD_get_digit(0b10011001, 3, 1) = 1. Digito binario de la posicion 3
  - BCD_get_digit(0b10011001, 4, 1) = 1. Digito binario de la posicion 4
  - BCD_get_digit(0b10011001, 7, 1) = 1. Digito binario de la posicion 7
  - BCD_get_digit(0o764, 2, 3) = 7. Digito octal de la posicion 2

🚧 TODO 🚧

* https://obijuan.github.io/book_arquitectura_y_sistemas_operativos/Apendices/Apendice-A/index.html


