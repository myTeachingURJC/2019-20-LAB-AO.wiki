![](https://github.com/myTeachingURJC/2019-20-LAB-AO/blob/master/wiki/L13/Portada/Portada.svg)

# L16: Biblioteca stdio: Salida a alto nivel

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
* [Macros de acceso a la pila: stack.h](#macros-de-acceso-a-la-pila-stackh)   
  * [Creación de la pila](#creaci%C3%B3n-de-la-pila)  
  * [Liberación de la pila](#liberaci%C3%B3n-de-la-pila)  
  * [Almacenamiento y recuperación en pila de 16 bytes](#almacenamiento-y-recuperaci%C3%B3n-en-pila-de-16-bytes)  
  * [Almacenamiento y recuperación en pila de 32 bytes](#almacenamiento-y-recuperaci%C3%B3n-en-pila-de-32-bytes)  
* [Tests unitarios](#tests-unaritarios)  
  * [Biblioteca unittest.s](#biblioteca-unittests)  
  * [Macros de pruebas: unittest.h](#macros-de-pruebas-unittesth)  
* [Dígitos BCD](#d%C3%ADgitos-bcd)  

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

![](https://github.com/myTeachingURJC/2019-20-LAB-AO/blob/master/wiki/L16/Intro-01-numeros-consola.svg)  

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

![](https://github.com/myTeachingURJC/2019-20-LAB-AO/blob/master/wiki/L16/Ej01-01-hola-mundo.png)  

Lo ensamblamos y lo ejecutamos. Comprobamos que se obteiene el mensaje `Hola Mundo!` en la consola

![](https://github.com/myTeachingURJC/2019-20-LAB-AO/blob/master/wiki/L16/Ej01-02-hola-mundo.png)  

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

![](https://github.com/myTeachingURJC/2019-20-LAB-AO/blob/master/wiki/L16/Ej02-01-puts-macros.png)  

# Imprimiendo en memoria

Todas las funciones de stdio que vamos a implementar **NO IMPRIMEN DIRECTAMENTE en la consola**, sino que usaremos otro enfoque: **imprimir en la memoria**. Es decir, que las cadenas de caracteres que se tienen que generar, para representar los dígitos de los números, se almacenarán en un **buffer** de memoria. Luego, este buffer se imprime en la consola mediante **puts()**. Lo que hacemos es **dividir** el proceso de impresión en dos partes: una es la **generación** de la cadena de caracteres, y el segundo es su **impresión en la consola**

Por un lado, este enfoque es **más flexible** y permite que los programas puedan generar mensajes en los que se **combinan textos con números**. Basta con ir "imprimiendo en memoria" las distintas partes del mensajes (textos, números...) para obtener la cadena final. Esto simplifica mucho la creación de aplicaciones que usan la consola extensivamente (como por ejemplo el volcado de una zona de memoria)

PERO por otro este enfoque nos permite utilizar **TESTS UNITARIOS** para **verificar** que las funciones **se comportan correctamente**. Basta con **chequear** que **las cadenas generadas en memoria son correctas**. Si se imprimen directamente en la consola, no tenemos forma, desde el RARs, de comprobar si el texto sacado es válido o no

Las funciones que imprimen en memoria comienzan con el prefijo `s` de **string**, precisamente para indicar que su salida es una impresión en memoria en vez de en consola. Así, por ejemplo la función *sputs()* imprime una cadena en memoria, en vez de en la consola

# Macros de acceso a la pila: stack.h

Todas las **funciones intermedias** que necesitamos tienen que **crear la pila** para guardar la dirección de retorno, y luego **recupearla** y **liberar** la pila. Es decir, que esta operación de crear y liberar la pila la tenemos que hacer con mucha frecuencia. Por ello, resulta muy cómodo llevarlo a macros

Este es el objetivo del fichero [stack.h](https://github.com/myTeachingURJC/2019-20-LAB-AO/blob/master/wiki/L16/Examples/stack.h?raw=true): contener todas las macros relacionadas con el acceso a la pila. La utilización de macros **es opcional**. Como estamos programando directamente en ensamblador y es una operación a realizar con mucha frecuencia, es preferible usar las macros. Pero se podría perfectamente implementar las funciones sin estas macros

## Creación de la pila

El tamaño de la pila depende de la cantida de información que necesitemos guardar (incluida la dirección de retorno: registro ra). Típicamente hemos usados dos tamaños, pilas de 16 (4 palabras) y 32 (8 palabras). En ambas hay que guardar la dirección de retorno en los offsets 12 y 28 respectivamente. Estas operaciones las hacemos con las macros **STACK16** y **STACK32**:

```asm
#-------------------------------------------------------
#-- Crear una pila de 16 bytes
#-- Espacio para 4 registros (offsets 0 - 8)
#-- La direccion de retorno se guarda en el offset 12
#-------------------------------------------------------
.macro STACK16
  addi sp, sp, -16
  sw ra, 12(sp)
.end_macro

#-------------------------------------------------------
#-- Crear una pila de 32 bytes
#-- Espacio para 8 registros (offsets 0 - 24)
#-- La direccion de retorno se guarda en el offset 28
#-------------------------------------------------------
.macro STACK32
  addi sp, sp, -32
  sw ra, 28(sp)
.end_macro
```

## Liberación de la pila

Para realizar la operación inversa: recuperar la dirección de retorno y liberar la pila, utilizamos las macros **UNSTACK16** y **UNSTACK32**:

```asm
#----------------------------------------
#-- Liberar la pila de 16 bytes
#-- Recuperar la direccion de retorno
#-- RETORNAR DE LA FUNCION!
#----------------------------------------
.macro UNSTACK16
  lw ra, 12(sp)
  addi sp, sp, 16
  ret
.end_macro

#----------------------------------------
#-- Liberar la pila de 32 bytes
#-- Recuperar la direccion de retorno
#-- RETORNAR DE LA FUNCION!
#----------------------------------------
.macro UNSTACK32
  lw ra, 28(sp)
  addi sp, sp, 32
  ret
.end_macro
```
## Almacenamiento y recuperación en pila de 16 bytes

En las pilas de 16 bytes tenemos espacio sólo para 3 palabras, que se deben situar en los offsets 0, 4 y 8. Para simplificar el depósito de reigostros en esas posiciones, utilizamos las macros PUSH1, PUSH2 y PUSH3. La primera se usa cuando sólo guardamos 1 registros. La segunda si hay que guardar 2. Y la tercera 3. Para recuperar los registros usamos POP1, POP2 y POP3

Estas son las definiciones:

```asm
#-----------------------------------
#-- Meter en la pila SOLO 1 registro
#--   Se gudarda en offset 0
#-----------------------------------
.macro PUSH1(%reg)
  sw %reg, 0(sp)
.end_macro

#------------------------------------------
#-- Recuperar de la pila SOLO 1 registro
#--   Se recupera del offset 0
#------------------------------------------
.macro POP1(%reg)
  lw %reg, 0(sp)
.end_macro

#----------------------------------------
#-- Meter en la pila 2 registros
#--   Offsets 0 y 4
#----------------------------------------
.macro PUSH2(%reg0, %reg1)
  sw %reg0, 0(sp)
  sw %reg1, 4(sp)
.end_macro

#-----------------------------------------
#-- Sacar de la pila 2 registros
#-- Offsets 0 y 4
#-----------------------------------------
.macro POP2(%reg0, %reg1)
  lw %reg0, 0(sp)
  lw %reg1, 4(sp)
.end_macro

#----------------------------------------
#-- Meter en la pila 3 registros
#--   Offsets 0, 4 y 8
#----------------------------------------
.macro PUSH3(%reg0, %reg1, %reg2)
  sw %reg0, 0(sp)
  sw %reg1, 4(sp)
  sw %reg2, 8(sp)
.end_macro

#-----------------------------------------
#-- Sacar de la pila 3 registros
#-- Offsets 0, 4 y 8
#-----------------------------------------
.macro POP3(%reg0, %reg1, %reg2)
  lw %reg0, 0(sp)
  lw %reg1, 4(sp)
  lw %reg2, 8(sp)
.end_macro
``` 

## Almacenamiento y recuperación en pila de 32 bytes

Para el caso de una pila de 32 bytes podemos almacenar hasta 7 registros. Según el número de registros a guardar también usamos, PUSH1/POP1, PUSH2/POP2 y PUSH3/POP3. Pero a partir de 4 registros colocamos el prefijo STACK32 para poner de manifiesto que es OBLIGATORIO crear una pila de 32 (y si tenemos una creada de 16 entonces se podroducirán errores!!). Así tenemos estas macros:  STACK32_PUSH4/STACK32_POP4, STACK32_PUSH5/STACK32_POP5...

```asm
#----------------------------------------
#-- Meter en la pila 4 registros
#--   Offsets 0, 4, 8 y 12
#-- WARNING: Solo es compatible STACK32!
#----------------------------------------
.macro STACK32_PUSH4(%reg0, %reg1, %reg2, %reg3)
  sw %reg0, 0(sp)
  sw %reg1, 4(sp)
  sw %reg2, 8(sp)
  sw %reg3, 12(sp)
.end_macro

#-----------------------------------------
#-- Sacar de la pila 4 registros
#-- Offsets 0, 4, 8 y 12
#-- WARNING: Solo es compatible con STACK32!
#-----------------------------------------
.macro STACK32_POP4(%reg0, %reg1, %reg2, %reg3)
  lw %reg0, 0(sp)
  lw %reg1, 4(sp)
  lw %reg2, 8(sp)
  lw %reg3, 12(sp)
.end_macro

#----------------------------------------
#-- Meter en la pila 5 registros
#--   Offsets 0, 4, 8, 12, 16
#-- WARNING: Solo es compatible STACK32!
#----------------------------------------
.macro STACK32_PUSH5(%reg0, %reg1, %reg2, %reg3, %reg4)
  sw %reg0, 0(sp)
  sw %reg1, 4(sp)
  sw %reg2, 8(sp)
  sw %reg3, 12(sp)
  sw %reg4, 16(sp)
.end_macro

#-----------------------------------------
#-- Sacar de la pila 5 registros
#-- Offsets 0, 4, 8, 12, 16
#-- WARNING: Solo es compatible con STACK32!
#-----------------------------------------
.macro STACK32_POP5(%reg0, %reg1, %reg2, %reg3, %reg4)
  lw %reg0, 0(sp)
  lw %reg1, 4(sp)
  lw %reg2, 8(sp)
  lw %reg3, 12(sp)
  lw %reg4, 16(sp)
.end_macro

#----------------------------------------
#-- Meter en la pila 6 registros
#--   Offsets 0, 4, 8, 12, 16, 20
#-- WARNING: Solo es compatible STACK32!
#----------------------------------------
.macro STACK32_PUSH6(%reg0, %reg1, %reg2, %reg3, %reg4, %reg5)
  sw %reg0, 0(sp)
  sw %reg1, 4(sp)
  sw %reg2, 8(sp)
  sw %reg3, 12(sp)
  sw %reg4, 16(sp)
  sw %reg5, 20(sp)
.end_macro

#-----------------------------------------
#-- Sacar de la pila 6 registros
#-- Offsets 0, 4, 8, 12, 16, 20
#-- WARNING: Solo es compatible con STACK32!
#-----------------------------------------
.macro STACK32_POP6(%reg0, %reg1, %reg2, %reg3, %reg4, %reg5)
  lw %reg0, 0(sp)
  lw %reg1, 4(sp)
  lw %reg2, 8(sp)
  lw %reg3, 12(sp)
  lw %reg4, 16(sp)
  lw %reg5, 20(sp)
.end_macro
```

# Tests unaritarios

Siempre que construimos funciones necesitamos un **procedimiento** para garantizar que **funcionan correctamente**. Lo que hacemos es crear una o varias **funciones nuevas**, que llamamos **funciones de test** o **tests unitarios**, que llamen a la función original y comprueben si los resultados devueltos son correctos

Por ejemplo, para comprobar la función que imprime un número en binario, sabemos que si la aplicamos al valor 255, lo que se obtiene es "11111111". Esta sería una prueba a realizar. Si no se obtiene ese resultado, la prueba falla, y sabemos que hay algo mal en la función. Típicamente se suelen probar 4 ó 5 casos. Si bien esto no garantiza al 100% que la función es correcta, nos da una seguridad bastante alta

Si en el futuro hacemos un cambio en la función, basta con pasar los test para comprobar si hemos roto algo o no

Para realizar **las pruebas unitarias** de las funciones de la biblioteca **stdio.s** necesitamos comprobar si la cadena devuelta por ellas (recordemos que vamos a imprimir en memoria) es la esperada. Creamos la función **assert_str_equal(str_result, str_expected)** donde se le pasan dos cadenas: la **devuelta por la función** que estamos probando, y la **cadena esperada** (la correcta). Esta función simplemente las compara, y si son diferentes, es que ha ocurrido un error

## Biblioteca unittest.s

Las funciones para comprobar los resultados de las pruebas las agrupamos dentro del fichero [unittest.s](https://github.com/myTeachingURJC/2019-20-LAB-AO/blob/master/wiki/L16/Examples/unittest.s?raw=true)  

De momento, para comprobar las funciones de **stdio.s** lo que necesitamos es la función de **comparar cadenas**:

* **assert_str_equal(str1, str2)**: Comprobar que la **cadena devuelta** por la función es igual a la **cadena esperada**

En este fichero iremos añadiendo, en el futuro, nuevas funciones para realizar las comprobaciones

## Macros de pruebas: unittest.h

Para facilitar la **creación de los test unitarios**, definimos la macro **ASSERT_STR_EQUAL(label, string)** donde le pasamos como parámetros las dos cadenas: la devuelta y la esperada. La esperada se identifica mediante su etiqueta, mientras que la esperada es una cadena litera. Así por ejemplo, para verificar que la conversión de 255 a binario da lugar a `"11111111"`, escribimos `ASSERT_STR_EQUAL(buffer, "11111111")

De momento es la única macro definida en [unittest.h](https://github.com/myTeachingURJC/2019-20-LAB-AO/blob/master/wiki/L16/Examples/unittest.h?raw=true)  

* **Fichero**: unittest.h

```asm
#-----------------------------------------
#-- Comparar que dos cadenas son iguales
#-- La cadena izquierda es una etiqueta
#-- La cadena derecha es un literal
#-----------------------------------------
.macro ASSERT_STR_EQUAL(%buffer, %str)
	.data
 result: .string %str

	.text
	la a0, %buffer
	la a1, result
	jal assert_str_equal
.end_macro
```

# Dígitos BCD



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




