![](https://github.com/myTeachingURJC/2019-20-LAB-AO/raw/master/wiki/Examenes/2019-12-11-Examen-practicas-ASA2/Portada/Portada.png)

# Examen convocatoria extraordinaria: 2025-06-17. GISAM. TELECO

* **Tiempo**: Una hora y media 
* **Descripción**: Examen final de laboratorio. Grado de ISAM y TELECO
* **Fecha**: 2025/Junio/17
* **Comentarios**:
  * Acceso a Internet permitido
  * Entrega por Aula Virtual
  
## Contenido

* [Enunciado](#enunciado)  
  * [Ejercicio 1 (6 ptos)](#ejercicio-1-6-ptos)  
  * [Ejercicio 2 (4 ptos)](#ejercicio-2-4-ptos)  
* [Solución del examen](#soluci%C3%B3n-del-examen)  
  * [Solución al Programa 1](#soluci%C3%B3n-al-programa-1)  
  * [Solución al Programa 2](#soluci%C3%B3n-al-programa-2)  
* [Evaluación](#evaluaci%C3%B3n)  
  * [Test automático](#test-autom%C3%A1ticos)  
* [Autores](#autores)
* [Licencia](#licencia)
* [Enlaces](#enlaces)

## Enunciado

El examen se ha realizado a través de Aula virtual. Consta de **dos programas**

* Ficheros a entregar:
  * Del ejercicio 1:
    - **dump4.s**
    - **main1.s**
  * Del ejercicio 2:
    - **view_text.s**

Bájate el [fichero ZIP adjunto](https://github.com/myTeachingURJC/2019-20-LAB-AO/blob/master/wiki/Examenes/2025-06-17-Extra-GISAM/plantilla.zip), con los ficheros plantilla para hacer el examen  

# Ejercicio 1 (6 ptos)

Implementar la función **dump4(addr)** en ensamblador de un RV32I. Esta función realiza un **volcado de 4 palabras de memoria** a partir de la dirección *addr*, pasada como parámetro. La operación de volcado consiste en imprimir en la consola las **4 palabras** que hay a partir de la dirección *addr*, en formato **hexadecimal**. Para que en un futuro este programa sea ampliable, la impresión de estas 4 palabras se debe hacer mediante un **bucle**. Para imprimir un número en **hexadecimal** usa la llamada al sistema oportuna

La función tiene un único argumento de entrada *addr*, que es la dirección de la primera palabra a volcar. No tiene ningún argumento de salida

Para probar la función utilizamos un **programa principal** que define en el segmento de datos las siguientes 4 palabras de pruebas y llama a la función **dump4** para imprimirlas en la consola: 0xCAFEBACA, 0xBEBECAFE, 0x01234567, 0x89ABCDEF

En este pantallazo se muestra el resultado de la ejecución del programa principal. Asegúrate que tu programa principal produzca exactamente esta misma salida

![](https://github.com/myTeachingURJC/2019-20-LAB-AO/blob/master/wiki/Examenes/2025-06-17-Extra-GISAM/apartado-a.png)


Todas las constantes necesarias para acceder a los servicios del sistema operativo deben estar definidas en el fichero "so.s" (que se proporciona en la plantilla)

Se pide:

**a)** (4 ptos) Implementar la **función** *dump4(addr)* en el fichero `dump4.s`

**b)** (2 ptos) Implementar el **programa principal** en el fichero `main1.s`


# Ejercicio 2 (4 ptos)

Nuestro jefe de proyecto nos ha proporcionado dos funciones y un programa principal, situados en ficheros separados:

* Función dump16_bytes(addr): Realiza un volcado de un bloque de 16 bytes, como caracteres. Situado en el fichero `dump16_bytes.s`
* Función view_text(addr, n): Hacer un volcado de n bloques de 16 bytes. Situado en el fichero `view_text.s`
* Programa principal: Define unos bytes de prueba en la memoria y llama a view_text() para visualizarlos en la consola. Situado en el fichero `main2.s`

Tanto el **programa principal** como la función dump16_bytes() **funcionan correctamente**. Sin embargo, la función view_text() necesita que la modifiquemos, porque la versión actual hace que el programa se meta en un bucle infinito, y por tanto nunca termina

La salida del programa principal, con la función view_text() correcta, es la mostrada en esta figura:

![](https://github.com/myTeachingURJC/2019-20-LAB-AO/blob/master/wiki/Examenes/2025-06-17-Extra-GISAM/apartado-b.png)


Tu misión como ingeniero es arreglarlo, y lograr que funcione correctamente, cumpliendo con las especificaciondes dadas

Se pide:

* (4 ptos) Modifica la función view_text() para que el programa principal funcione correctamente. Sólo puedes añadir código en las zonas indicadas en los comentarios. No puedes modificar el CÓDIGO ORIGINAL. ¡OJO! Recuerda que si ejecutas el código tal cual está en la plantilla, provocarás un bucle infinito. Tomas las precauciones que consideres necesarias al probarlo para que no se te cuelgue el entorno de simulación (Rars)



## Solución del examen

### Solución al programa 1

* Fichero **trunc255.s**:

```asm
#---------------------------------------
#-- Funcion trunc(n)
#-- Truncar el valor positivo n a 255. Se devuelve el siguiente valor:
#--    * n, si n < 255
#--    * 255, si n >= 255
#--
#-- ENTRADA:
#--   a0: (n): Numero positivo a truncar
#-- SALIDA:
#--   a0: trunc255(n): Valor truncado
#--------------------------------------------------

	.globl trunc255

	.text

trunc255:

	#-- Meter en t0 el valor para truncar
	li t0, 255

	#-- Si el numero es menor a 255...
	#-- devolver el mismo numero (no hacer nada)
	blt a0, t0, fin

	#-- El numero es >= 255: hay que devolver 255
	mv a0, t0

	#-- Hemos acabado. Devolver lo que haya en a0
fin:
	ret
```

* Fichero **1_main.s**

```asm
#--------------------------------------
#-- Programa principal
#--
#-- Comprobar el funcionamiento de la  
#-- funcion trunc(n)
#----------------------------------------

	#-- Servicios del sistema operativo
	.eqv PRINT_STRING 4
	.eqv READ_INT  5
	.eqv PRINT_INT 1
	.eqv EXIT 10

	.data
msg1:	.string "\nIntroduce numero: "
msg2:   .string "Valor truncado: "


	.text

bucle:
	#-- Imprimir mensaje
	la a0, msg1
	li a7, PRINT_STRING
	ecall
	
	#-- Pedir entero al usuario
	li a7, READ_INT
	ecall
	
	#-- Si el numero introducido es 0 terminamos
	beq a0, zero, fin
	
	#-- Calcular valor truncado
	jal trunc255
	
	#-- a0 contiene el valor truncado
	mv t0, a0
	
	#-- Imprimir mensaje 2
	la a0, msg2
	li a7, PRINT_STRING
	ecall
	
	#-- Imprimir el valor truncado
	mv a0,t0
	li a7, PRINT_INT
	ecall
	
	#-- Repetir
	b bucle
	
fin:	
	#-- Terminar
	li a7, EXIT
	ecall
```

### Solución al programa 2

* Fichero **rect.s**:

```asm
#-----------------------------------------------------------
#-- rect: Dibujar un rectangulo de 5 lineas
#--
#-- ENTRADAS:
#--   Ninguna
#-- SALIDA:
#--   Ninguna
#----------------------------------------------------------

	.globl rect
	
	.eqv MAX 5    #-- Lineas del rectangulo
	.eqv WIDTH 20 #-- Anchura del rectangulo
	
	.text
	
rect:

	#-- Añade aquí lo que consideres necesario
	

	#-- Reservar espacio para la pila
	addi sp,sp,-16
	
	#-- Guardar la direccion de retorno
	sw ra, 12(sp)
	
	#-- Guardar el registro s0 en la pila para
	#-- respetar el convenio de uso de registros
	sw s0, 0(sp)
	
	#---------------------------------------
	#-- CODIGO ORIGINAL: NO CAMBIAR NADA
	#--------------------------------------

	#-- Inicializar contador de lineas
	li s0,1
	
bucle:	
	#-- Dibujar linea de WIDTH caracteres
	li a0, WIDTH
	jal linea
	
	#-- Incrementar contador de linea 
	addi s0,s0,1
	
	#-- Si hemos completado la cantidad de lineas: terminar
	li t0,MAX
	ble s0,t0,bucle
	
	#-- Fin.... Hemos terminado

	#--------------------------
	#--  FIN DEL CODIGO ORIGINAL
	#-------------------------
	
	
	#-- Añade aqui lo que consideres necesario
	
	#-- Recuperar s0
	lw s0, 0(sp)
	
	#-- Recuperar la direccion de retorno
	lw ra, 12(sp)
	
	#-- Liberar la pila
	addi sp,sp,16

	ret
```


* Fichero **2_main.s**:

```asm
#--------------------------
#-- Programa principal
#-- Imprimir dos rectangulos de asteriscos
#-- en la consola
#--------------------------

	.include "so.s"
	
	.text
	
	#-- Dibujar un rectangulo
	jal rect
	
	#-- Salto de linea
	li a0, '\n'
	li a7, PRINT_CHAR
	ecall
	
	#-- Salto de linea
	li a0, '\n'
	li a7, PRINT_CHAR
	ecall
	
	#-- Dibujar otro rectangulo
	jal rect

fin:
	#-- Terminar
	li a7, EXIT
	ecall
```


## Evaluación

La **evaluación** de cada apartado (2.5 ptos) de un programa se hace en **dos fases**:

* **Funcionalidad** (1 ptos): Se comprueba si el programa funciona, y si cumple con las especificaciones (Nombre del fichero correcto, ensablado sin errores, sin errores en tiempo de ejecución, resultado correcto, variables definidas en sus posiciones de memoria especificadas, etc). Esto se hace mediante un **script de test**, que automatiza el proceso  

* **Código** (1.5 ptos): Se inspecciona visualmente cómo está hecho el código: código limpio, claro, con comentarios, instrucciones correctas, fallos de programación, etc...

### TEST automáticos

La comprobación de las especificaciones se hace mediante **programas de test independientes**. Cada apartado se prueba de forma independiente. Si por ejemplo en un apartado me piden que implemente una función, esta se prueba contra un programa principal de prueba (NO el proporcionado por el estudiante). Y al revés, si se pide un programa principal, se prueba contra las funciones correctas (no las proporcionadas por el estudiante). Esto permite determiar si la interfaz implementada es al correcta, así como si se ha violado algún convenio

Para hacer ejecutar los scripts de prueba se deben descomprimir los ficheros test1.zip y test2.zip en el directorio donde están nuestros programas. La estrucutra de directorios será la siguiente:

```
> Mis programas.s
  +-- TEST1
  |   +-- Scripts de prueba para problema 1
  +-- TEST2
      +-- Scripts de prueba para problema 2
```

####  Ficheros a descargar:
* [TEST1.zip](https://github.com/myTeachingURJC/2019-20-LAB-AO/raw/master/wiki/Examenes/2024-06-17-Extra-GISAM/Solucion/TEST1.zip)
* [TEST2.zip](https://github.com/myTeachingURJC/2019-20-LAB-AO/raw/master/wiki/Examenes/2024-06-17-Extra-GISAM/Solucion/TEST2.zip)

#### Ejemplo

Por ejemplo, supongamos que tenemos los ficheros el programa 1 en la carpeta `programa-1`. Para comprobar el apartado a ejecutamos este comando:

```bash
obijuan@Hoth:~/Programa-1/TEST1
$ ./test-1-a.py 
```

La salida que aparecerá en la pantalla, si el fichero del apartado a es correcto, será similar a esta:

```bash
obijuan@Hoth:~/Programa-1/TEST1
$ ./test-1-a.py 
────────────────────────────────────────
ARQUI-BOT
────────────────────────────────────────
> ✅️ RARS EXISTE
> ✅️ trunc255_TB.s existe
> Probando: trunc255_TB.s
> Ejecutando: java -jar rars1_5.jar x10 nc me ic 10000 dump .text HexText text.hex trunc255_TB.s ../trunc255.s
> ✅️ Convenio OK!
> ✅️ TRUNC255(5)=5
> ✅️ TRUNC(300)=255
> ✅️ TRUNC255(250)=250
> ✅️ El programa termina llamando a EXIT
> Instrucciones totales: 148
> Ciclos de ejecución: 136
────────────────────────────────────────

SALIDA programa:
 Convenio OK!!
OK!!
OK!!
OK!!

Pulsa ENTER...
```


	

# Autores

* [Katia Leal Algara](https://gsyc.urjc.es/~katia/)
* [Juan González-Gómez](https://github.com/Obijuan) (Obijuan)

![](https://raw.githubusercontent.com/myTeachingURJC/2019-20-LAB-AO/master/wiki/Portada/logos-urjc-gsyc-peloto.png)

# Licencia

![](https://github.com/Obijuan/digital-electronics-with-open-FPGAs-tutorial/raw/master/wiki/portada/attribution-share-alike-creative-commons-license.png)

# Enlaces

* [Documentación de la ABI del RISCV](https://github.com/riscv/riscv-elf-psabi-doc/blob/master/riscv-elf.md)
* [Simulador RARS, en github](https://github.com/TheThirdOne/rars)
* [Universidad Rey Juan Carlos de Madrid](https://www.urjc.es/)
* [Escuela Técnica Superior de Ingeniería de Telecomunicaciones (URJC)](https://www.urjc.es/universidad/facultades/escuela-tecnica-superior-de-ingenieria-de-las-telecomunicaciones/content/etsit-escuela-tecnica-superior-de-ingenieria-de-telecomunicacion)