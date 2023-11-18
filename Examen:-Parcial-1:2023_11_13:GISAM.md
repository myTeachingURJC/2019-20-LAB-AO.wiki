![](https://github.com/myTeachingURJC/2019-20-LAB-AO/raw/master/wiki/Examenes/2019-12-11-Examen-practicas-ASA2/Portada/Portada.png)

# Examen Parcial 2: 2023-11-13. GISAM

* **Tiempo**: 50 minutos 
* **Descripción**: Examen Parcial 2. Laboratorio. Grado en Ingeniería de Sistemas Audiovisuales y Multimedia
* **Fecha**: 2023/Nov/13
* **Temario**: Sesiones L5,L6,L7 y L8
  
## Contenido

* [Enunciado](#enunciado)  
  * [Test (5 Ptos)](#test-5-ptos)  
  * [Programa (5 Ptos)](#programa-5-ptos)  
* [Solución al programa](#soluci%C3%B3n-al-programa)  
* [Evaluación](#evaluaci%C3%B3n)  
  * [Test automático](#test-autom%C3%A1tico)  
* [Autores](#autores)
* [Licencia](#licencia)
* [Enlaces](#enlaces)

## Enunciado

El examen se ha realizado a través de Aula virtual. Tiene dos partes: **Test** y un **programa**

### Test (5 ptos)

* Realizado a través de Aula virtual
* 10 preguntas tipo test
* Las respuesats incorrectas restan un 25% del valor de la pregunta
* Solución disponible en Aula virtual

### Programa (5 ptos)

Escribe un programa en ensamblador del RISC-V, en el fichero `random.s`, para mostrar numeros aleatorios. Primero se pide al usuario la cantidad de números a mostrar, y a continuación se imprimen los números aleatorios en la consola, uno por cada línea. Tras esto el programa termina. 

En este pantallazo se muestra la salida del programa cuando el usuario introduce el número 5. Utiliza exactamente las mismas cadenas y saltos de línea (ESPECIFICACIÓN)

![](https://github.com/myTeachingURJC/2019-20-LAB-AO/blob/master/wiki/Examenes/2023-11-13-P2-GISAM/prog-1.png)

Utiliza un servicios del sistema operativo para calcular el número aleatorio (usa el 1 como índice del generador de números pseudoaleatorios)

Todas las constantes del sistema operativo deben definirse en el fichero `so.s`

## Bonus

El número introducido por el usuario se debe almacenar al comienzo del segmento de datos. El programa completo (con los bonus) debe ocupar menos de 24 instrucciones

**NOTA**: Envía ambos ficheros (`random.s` y `so.s`), de forma independiente, a través de la entrega de prácticas

## Solución al programa

Este es el programa completo, junto con los bonus

* **Fichero**: `random.s`

```asm
#-- Programa para imprimir numeros aleatorios

	#-- Servicios del sistema operativo (ESPECIFICACION)
	.include "so.s"

	.data
num:    .word 0  #-- ESPECIFICACION: Numero introducido por el usuario
msg1:	.string "Cantidad de numeros aleatorios: " #-- ESPECIFICACION

	.text
	
	#-- Imprimir mensaje
	la a0, msg1
	li a7, PRINT_STRING
	ecall
	
	#-- Pedir cantidad de numeros aleatorios #-- ESPECIFICACION
	li a7, READ_INT
	ecall
	
	#-- t0: Cantidad de numeros aleatorios
	mv t0,a0
	
	#-- BONUS! Guardar este numero al comienzo del segmento de datos
	la t1,num
	sw t0,0(t1)

	#-- Bucle principal
bucle:
	#-- Si el numero es 0, terminar
	beq t0, zero, fin
	
	#-- Obtener numero aleatorio, llamando al sistema operativo
	#-- (ESPECIFICACION)
	li a0,1
	li a7, RAND_INT
	ecall
	
	#-- Imprimir numero aleatorio
	li a7, PRINT_INT
	ecall
	
	#-- Imprimir salto de linea (ESPECIFICACION)
	li a0, '\n'
	li a7, PRINT_CHAR
	ecall
	
	#-- Decrementar t0
	addi t0,t0,-1
	
	#-- Repetir
	b bucle
	
fin:
	#-- Terminar
	li a7, EXIT
	ecall
```

Este programa tiene **23 instrucciones** en código máquina, por lo que se cumple el Bonus

* **Fichero**: `so.s`

```asm
#-- Código de los servicios del sistema operativo

  .eqv PRINT_STRING 4   #-- Impresión de cadenas
  .eqv READ_INT     5   #-- Lectura de un número entero
  .eqv PRINT_INT    1   #-- Impresión de un número entero
  .eqv RAND_INT     41  #-- Lectura de un número aleatorio
  .eqv PRINT_CHAR   11  #-- Impresión de un carácter
  .eqv EXIT         10  #-- Terminar
	
```

## Evaluación

La **evaluación** del programa se hace en **dos fases**:

* **Funcionalidad** (2.5 ptos): Se comprueba si el programa funciona, y si **cumple con las especificaciones** (Nombre del fichero correcto, ensablado sin errores, sin errores en tiempo de ejecución, resultado correcto, variables definidas en sus posiciones de memoria especificadas, etc). Esto se hace mediante un **script de test**, que automatiza el proceso  

* **Código** (2.5 ptos): Se inspecciona visualmente cómo está hecho el código: código limpio, claro, con comentarios, instrucciones correctas, fallos de programación, etc...

### TEST automático

El script de test está disponible, por si quieres probarlo con tus programas para practicar

* **Script de Test**: [TEST.zip](https://github.com/myTeachingURJC/2019-20-LAB-AO/raw/master/wiki/Examenes/2023-11-13-P2-GISAM/TEST.zip)  

#### Preparando el entorno

El script de test se debe ejecutan en la terminal de **LINUX**

Sigue lo siguientes pasos:

* Crea un directorio donde se realizarán las pruebas. Por ejemplo **Parcial2**
* Pon en ese directorio los ficheros del programa: `random.s` y `so.s`, o puedes bajarte los ficheros solucion:  [random.s](https://github.com/myTeachingURJC/2019-20-LAB-AO/raw/master/wiki/Examenes/2023-11-13-P2-GISAM/random.s) y [so.s](https://github.com/myTeachingURJC/2019-20-LAB-AO/raw/master/wiki/Examenes/2023-11-13-P2-GISAM/so.s)
* Descarga el fichero con el escript de test: [TEST.zip](https://github.com/myTeachingURJC/2019-20-LAB-AO/raw/master/wiki/Examenes/2023-11-13-P2-GISAM/TEST.zip) 
* Cópialo en el directorio `Parcial2`
* Descomprímelo

La estructura queda así:
```
Parcial2/
├── random.s
├── so.s
└── TEST
    ├── test.py
    └── input.txt
```

Ejecutamos el script **test.py**:

```bash
obijuan@Hoth:~/Parcial2/TEST
$ ./test.py 
────────────────────────────────────────
ARQUI-BOT
────────────────────────────────────────
> ❌️ RARS no existe
  > Descargando RARS desde la URL: https://github.com/TheThirdOne/rars/releases/download/v1.5/rars1_5.jar
  > OK!

> ✅️ RARS EXISTE
> ✅️ ../random.s existe
> ✅️ ../so.s existe
> Probando: ../random.s
> Ejecutando: java -jar rars1_5.jar nc me ic 10000 dump 0x10010000-0x10010010 HexText data.hex dump .text HexText text.hex ../random.s
> ✅️ data.hex generado
> ✅️ 4 lineas de salida
> ✅️ Mensaje para usuario ok
> Numeros aleatorios:
  🔹️297187962 
  🔹️-575808710 
  🔹️-2010833053 
  🔹️-1829866429 
> ✅️ El programa termina llamando a EXIT
> Instrucciones totales: 23
> Ciclos de ejecución: 56
> Comprobando BONUS...
  > ✅️ Entrada de usuario guardada en memoria
  > ✅️ Menos de 24 instrucciones
  > 🎖️  BONUS CONSEGUIDO!!!

SALIDA programa:
 Cantidad de numeros aleatorios: 297187962
-575808710
-2010833053
-1829866429

Pulsa ENTER...
```

Primero comprueba si en el directorio está el fichero rars_1.5.jar. Si no es así, se lo baja del repositorio. A continuación analiza el fichero `random.s` y muestra en la salida los resultados

El script es muy básico, y no detecta toda la casuistica, pero sí permite detectar las **violaciones de las ESPECIFICACIONES**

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