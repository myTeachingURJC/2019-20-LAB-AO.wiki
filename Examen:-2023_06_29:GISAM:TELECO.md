![](https://github.com/myTeachingURJC/2019-20-LAB-AO/raw/master/wiki/Examenes/2019-12-11-Examen-practicas-ASA2/Portada/Portada.png)

# Examen convocatoria extraordinaria: 2023-06-29. GISAM y TELECO

* **Tiempo**: Dos horas
* **Descripción**: Examen final de laboratorio. Grados de ISAM y TELECO
* **Fecha**: 2023/Junio/29
* **Comentarios**:
  * Acceso a Internet permitido
  * Entrega por Aula Virtual
  
## Contenido

* [Enunciado](#enunciado)  
  * [Aviso](#aviso)  
  * [Programa 1 (5 ptos)](#programa-1-5-ptos)  
  * [Programa 2 (5 Ptos)](#programa-2-5-ptos)  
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

* **Ficheros a descargar**:
  * [Enunciado (PDF)](https://github.com/myTeachingURJC/2019-20-LAB-AO/blob/master/wiki/Examenes/2023-06-29-GISAM-TELECO/Enunciado-lab.pdf?raw=true)
  * [Plantillas](https://github.com/myTeachingURJC/2019-20-LAB-AO/blob/master/wiki/Examenes/2023-06-29-GISAM-TELECO/Plantillas.zip?raw=true)
 

### AVISO

Asegúrate que tus programas cumplen con los siguientes criterios. Si no se cumple alguno de ellos **la nota será 0** en ese apartado

* **Cumplimiento de especificaciones**. Se deben cumplir las especificaciones indicadas en el enunciado: nombres de funciones, nombres de archivos, parámetros de las funciones, constantes, funcionalidad, etc. Compruébalo antes de entregar el examen
* **Respetar el convenio**. Resuelve las preguntas sin violar el convenio del uso de registros (ABI del RISC-V)
* **Sin errores en tiempo de ejecución (Runtime errors)**. Tus programas no deben generar excepciones al ejecutarse
* **Sin errores al ensamblar**. Los ficheros entregados NO deben dar errores al ensamblarlos. Si una función la has dejado a medio hacer, asegúrate que al
menos se ensambla sin errores

### Programa 1 (5 ptos)

Estamos desarrollando una aplicación para la línea de comandos, que se ejecutará en un RV32I en un sistema empotrado. La tenemos que desarrollar en lenguaje ensamblador para ahorrar memoria. Nuestro jefe de proyecto nos ha entregado este programa principal de pruebas ([prog1.s](https://github.com/myTeachingURJC/2019-20-LAB-AO/blob/master/wiki/Examenes/2023-06-29-GISAM-TELECO/Programa-1/prog1.s?raw=true)), el cual pide un comando al usuario, lo copia a otra zona de memoria y luego lo imprime en la consola para comprobar que se ha copiado correctamente.

Tras su ejecución esta es la salida que obtenemos en la consola (el usuario ha introducido la cadena `ls -la` por teclado)

![output-1](https://github.com/myTeachingURJC/2019-20-LAB-AO/blob/master/wiki/Examenes/2023-06-29-GISAM-TELECO/prog1-1.png?raw=true)


Nuestra misión es separar este programa en **dos partes**, manteniendo exactamente **la misma funcionalidad**. Por un lado hay que crear la función `strcpy(src, dest)` que tiene dos argumentos de entrada. El primero (src) es la **dirección de la cadena fuente** y el segundo (dest) **la dirección de la cadena destino**. La función copia la cadena fuente en la destino y retorna. Esta función sólo realiza eso. No imprime nada en la consola, ni interactúa con el usuario. Sólo copia la cadena

Por otro lado hay que rehacer el programa principal para que use esta nueva función. Este programa principal interactúa con el usuario e imprime la misma salida en la consola, pero debe llamar a la función `strcpy` para realizar la copia de la cadena

Se pide:

**a)** (2.5) Implementa la función `strcpy` en el fichero **01_strcpy.s**  
**b)** (2.5) Implementa el nuevo programa principal en el fichero **01_main.s**. 

NOTA: No se te pide que inventes nada. Deberás modificar el código original para adaptarlo a lo pedido. Si el programa no es una adaptación del original, se considerará como violación de espacificaciones 

FICHEROS A ENTREGAR: `01_strcpy.s` y `01_main.s` (Tu programa debe funcionar sólo con esos dos ficheros, sin depender de ninguno adicional)


### Programa 2 (5 Ptos)

Seguimos con el desarrollo de una aplicación en la línea de comandos, escrita en lenguaje ensamblador para un RV32I. Nuestro jefe de proyecto nos ha proporcionado la función `skip(cad, car)`, en el fichero [02_skip.s](https://github.com/myTeachingURJC/2019-20-LAB-AO/blob/master/wiki/Examenes/2023-06-29-GISAM-TELECO/Programa-2/02_skip.s?raw=true)

Esta función se usa para ignorar los caracteres iniciales de una cadena. El primer argumento (cad) es un puntero a la cadena, y el segundo (car) es el caracter a ignorar. Así, por ejemplo, si le pasamos el puntero a la cadena "***holi" y llamamos a la función skip indicando `*` como segundo argumento, la función devolverá el puntero a la parte de la cadena donde NO están los asteriscos iniciales: "holi"

Nuestro jefe de proyecto nos pide crear **la nueva funcion** `skip_spaces(cad)` que simplemente llama a la función `skip()` pasando como argumento la misma cadena (cad) pero usando un espacio para el argumento `car`. Es decir, su única misión es llamar, a su vez, a la función `skip(cad, ' ')`. Otro ingeniero del equipo añadirá en el futuro más funcionalidad. Nuestra misión es simplemente crear el esqueleto.

Además, tenemos que crear un programa principal para comprobar que la función `skip_spaces()` funciona correctamente. Este programa debe imprimir el prompt (`$ `), esperar a que el usuario introduzca una cadena, llamar a la función `skip_spaces()`, imprimir el mensaje "Sin espacios iniciales: --" y luego la cadena sin los espacios iniciales. Esto se repite en un bucle hasta que el usuario apriete enter sin introducir nada más. En ese momento se termina el programa

En este pantallazo se muestra un ejemplo de ejecución del programa principal en la que el usuario ha introducido tres veces la cadena  `"holi"`, con 0, 2 y 4 espacios iniciales, y finalmente aprieta enter sin introducir nada

![Alt text](https://github.com/myTeachingURJC/2019-20-LAB-AO/blob/master/wiki/Examenes/2023-06-29-GISAM-TELECO/prog2-1.png?raw=true)

Comprobamos que en todos los casos, efectivamente, se imprime la cadena "holi" sin los espacios iniciales. Es la prueba de que nuestra función `skip_spaces()` funciona correctamente

Se pide:

a) (2.5 ptos) Implementar la función `skip_spaces()` en el fichero `02_skip_spaces.s`  
b) (2.5 ptos) Implementar el **programa principal** en el fichero `02_main.s`  

**NOTA**: Este programa está formado únicamente por tres ficheros: 02_skip.s, 02_skip_spaces.s y 02_main.s. Debe funcionar sin añadir ninguno más

FICHEROS A ENTREGAR: `02_skip_spaces.s` y `02_main.s`


## Solución del examen

### Solución al programa 1

* Fichero **01_strcpy.s**:

```asm
#------------------------------------------------------
#-- Funcion strcpy(src, dest)
#--
#--  Copiar la cadena fuente en la cadena destino
#--
#-- ENTRADAS:
#--   a0  : Src. Puntero a cadena fuente
#--   a1  : Dest. Puntero a cadena destino
#--
#-- DEVUELVE: Nada
#-------------------------------------------------------
	.globl strcpy
strcpy:
	
	bucle:
	#-- Leer byte
	lb t0, 0(a0)
	
	#-- Copiarlo a cadena destino
	sb t0, 0(a1)
	
	#-- Si el byte leido es 0, hemos llegado al final. Salir del bucle
	beq t0, zero, fin
	
	#-- Incrementar punteros fuente y destino
	addi a0, a0, 1
	addi a1, a1, 1
	
	#-- Repetir
	b bucle
	
	
fin:
	ret
	
```

* Fichero **01_main.s**:

```asm
#--------------------------------------------------------
#-- Programa de pruebas. Este programa hace lo siguiente:
#--
#--   * Pide al usuario una cadena (que representa un comando)
#--   * Esta cadena se copia a otra zona de memoria (cmd)
#--   * Se imprime la nueva cadena para comprobar que se ha copiado bien
#------------------------------------------------------------------------

	#-- Tamaño del buffer de caracteres
	.eqv MAX 16
	
	#-- Servicios del sistema operativo
	.eqv EXIT 10
	.eqv PRINT_STRING 4
	.eqv READ_STRING 8

	.data
	
	
buffer: .space MAX   #-- Buffer de entrada
cmd:    .space MAX   #-- Zona donde copiar el comando introducido
prompt: .string "$ "	#-- Prompt a mostrar al usuario
msg:    .string "Comando: "

	
	.text
	
	#-- Imprimir el prompt
	la a0, prompt
	li a7, PRINT_STRING
	ecall
	
	#-- Leer comando introducido por el usuario
	la a0, buffer
	li a1, MAX
	li a7, READ_STRING
	ecall
	
	#-- Copiar el buffer introducido a la zona de comando
	#-- a0: Puntero a buffer (cadena fuente)
	#-- a1: Puntero a cmd  (cadena destino)
	la a1, cmd
	jal strcpy

	#-- Imprimir mensaje al usuario
	la a0, msg
	li a7, PRINT_STRING
	ecall
	
	#-- Imprimir la cadena copiada
	la a0, cmd
	li a7, PRINT_STRING
	ecall
	
	#-- Terminar
	li a7, EXIT
	ecall
```

### Solución al programa 2

* Fichero **02_skip_spaces.s**:

```asm
#-------------------------------------------
#-- Funcion skip_spaces(cad)
#--
#-- Saltar los espacios iniciales de la cadena nada
#-- Se debe implementar llamando a la funcion skip()
#--
#-- ENTRADAS:
#--  a0 (cad): Puntero a la cadena
#--
#-- DEVUELVE:
#--   a0: Direccion de la subcadena que no tiene espacios
#--       iniciales
#--
#----------------------------------------------------------------------
	
	.globl skip_spaces

	.text
	
skip_spaces:
	#-- Es una funcion intermedia
	#-- Hay que guardar la direccion de retorno en la pila
	addi sp,sp,-16
	sw ra, 12(sp)
	
	#-- llamar a la funcion skip pasando como argumento un espacio
	li a1, ' ' 
	jal skip
	
	#-- Recuperar la direccion de retorno
	lw ra, 12(sp)
	
	#-- Recuperar la pila
	addi sp,sp,16
	ret
```

* Fichero **02_main.s**:

```asm
	#-- Tamaño del buffer de caracteres
	.eqv MAX 16
	
	#-- Servicios del sistema operativo
	.eqv EXIT 10
	.eqv PRINT_STRING 4
	.eqv READ_STRING 8

	.data
	
	#-- Prompt a mostrar al usuario
buffer: .space MAX   #-- Buffer de entrada
prompt: .string "$ "	
msg:    .string "Sin espacios iniciales: --"


	.text
	
loop:
	#-- Imprimir el prompt
	la a0, prompt
	li a7, PRINT_STRING
	ecall
	
	#-- Leer comando introducido por el usuario
	la a0, buffer
	li a1, MAX
	li a7, READ_STRING
	ecall

	#--- Saltar los espacios
	jal skip_spaces

	#-- Leer caracter siguiente
	lb t0, 0(a0)
	
	#-- Si es \n se termina
	li t1, '\n'
	beq t0,t1, fin
	
	#-- a0 contiene la direccion de la cadena sin espacios
	mv t1,a0
	
	#-- Imprimir mensaje
	la a0, msg
	li a7, PRINT_STRING
	ecall
	
	#-- Imprimir la cadena sin espacios
	mv a0, t1
	li a7, PRINT_STRING
	ecall
	
	#-- Repetir
	b loop
	
	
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

La comprobación de las especificaciones se hace mediante **programas de test independientes**. Cada apartado se prueba de forma independiente. Si por ejemplo en un apartado me piden que implemente una función, esta se prueba contra un programa principal de prueba (NO el proporcionado por el estudiante). Y al revés, si se pide un programa principal, se prueba contra las funciones correctas (no las proporcionadas por el estudiante). Esto permite determiar si la interfaz implementada es la correcta, así como si se ha violado algún convenio

Para hacer ejecutar los scripts de prueba se deben descomprimir los ficheros **test1.zip** y **test2.zip** en el directorio donde están nuestros programas. La estrucutra de directorios será la siguiente:

```bash
> Mis programas.s
  +-- TEST1
  |   +-- Scripts de prueba para problema 1
  +-- TEST2
      +-- Scripts de prueba para problema 2
```

**IMPORTANTE!**: Es necesario que el ejecutable con el **rars** esté dentro de las carpetas TEST1 y TEST2. Bien lo puedes copiar a mano, o bien puedes ejecutar el scritp `get_rars.sh` para descargarlo automáticamente

####  Ficheros a descargar:
* [TEST1.zip](https://github.com/myTeachingURJC/2019-20-LAB-AO/blob/master/wiki/Examenes/2023-06-29-GISAM-TELECO/Programa-1/TEST1.zip?raw=true)
* [TEST2.zip](https://github.com/myTeachingURJC/2019-20-LAB-AO/blob/master/wiki/Examenes/2023-06-29-GISAM-TELECO/Programa-2/TEST2.zip?raw=true)

#### Ejemplo

Por ejemplo, supongamos que tenemos los ficheros del programa 1 en la carpeta `programa-1`. Para comprobar el **apartado a** ejecutamos este comando:

```bash
obijuan@Hoth:~/Examen/Programa-1/TEST1
$ ./TEST-a.sh
```

La salida que aparecerá en la pantalla, si el fichero del apartado a es correcto, será similar a esta:

```bash
-----Ejecutando TEST-a-1-----
> ✅️ rars1_5.jar existe
> ✅️ 01_strcpy.s existe

> ➡️  PROBANDO: 01_strcpy.s
java -jar rars1_5.jar nc me ic 10000 main_TB.s ../01_strcpy.s

> COMPROBANDO VALORES recibidos
> ✅️ Subcadena 1 OK!
> ✅️ Subcadena 2 OK!
> ✅️ Convenio OK!

> Salida en consola: 
Cadena de prueba...
Test
Convenio OK!!
> Ciclos de ejecución: 254
> ✅️ El programa termina llamando a EXIT

------FIN-------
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