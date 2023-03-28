![](https://github.com/myTeachingURJC/2019-20-LAB-AO/raw/master/wiki/Examenes/2019-12-11-Examen-practicas-ASA2/Portada/Portada.png)

# Examen Parcial 2: 2023-03-27. Ingeniería en Robótica Software

* **Tiempo**: 50 minutos 
* **Descripción**: Examen Parcial 2. Laboratorio. Grado de Ingeniería en Robótica Software
* **Fecha**: 2023/Marzo/27
* **Temario**: Sesiones L5, L6, y L7
  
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

Escribe un programa en ensamblador del RISC-V, en el fichero `conv_dec_hex.s`, que pida al usuario un número entero y lo imprima en hexadecimal. Esta operación se debe repetir en un bucle hasta que el usuario introduce el número **0**. En ese momento se termina el programa

En este pantallazo se muestra la salida del programa cuando el usuario introduce los números 15, 255 y 0 (para terminar). Utiliza exactamente las mismas cadenas y saltos de línea (ESPECIFICACIÓN)

![](https://github.com/myTeachingURJC/2019-20-LAB-AO/raw/master/wiki/Examenes/2023-03-27-P2-Robotica/prog-1.png)

Utiliza uno de los servicios del sistema operativo para realizar la conversión de decimal a hexadecimal

Todas las constantes del sistema operativo deben definirse en el fichero `serv.s`

## Bonus

El número introducido por el usuario, si es diferente de 0, se debe almacenar en la dirección **0x10010040** del segmento de datos. El programa completo (con los bonus) debe ocupar menos de **22 instrucciones**

**NOTA**: Envía ambos ficheros (`conv_dec_hex.s` y `serv.s`), de forma independiente, a través de la entrega de prácticas

## Solución

Este es el programa completo, junto con los bonus

```asm
#-- Conversor de decimal a hexadecimal
#-- Pedir número en decimal
#-- Terminar al introducir el número 0

        #-- Constantes del sistema operativos (ESPECIFICACION)
	.include "serv.s"

	#-- Mensajes a mostrar al usuario (ESPECIFICACION)
	.data
msg1:	.string "\n\nIntroduce numero en decimal: "
msg2:   .string "Valor en hexadecimal: "

	.text
	
bucle:			
	#---------- Mostrar mensaje 1
	la a0, msg1
	li a7, PRINT_STRING
	ecall
	
	#--- Pedir numero al usuario
	li a7, READ_INT
	ecall
	#-- a0: Contiene el numero en decimal
	mv t0, a0
	
	##-- Comprobar si el numero es 0.
	##-- Si es asi, terminar
	beq t0, zero, fin
	
	##--- BONUS-----
	#-- Almacenar el numero en la direccion 0x10010040
	la t1, msg1
	sw t0, 0x40(t1)
	#--- Fin BONUS
	
	#------ Imprimir el mensaje 2
	la a0, msg2
	li a7, PRINT_STRING
	ecall
	
	#-- Imprimir numero en hexadecial
	mv a0, t0
	li a7, PRINT_INT_HEX
	ecall
	
	#-- Repetir
	b bucle
	
fin:

	#-- Terminar
	li a7, EXIT
	ecall

```

Este programa tiene **21 instrucciones** en código máquina, por lo que se cumple el Bonus

Este es el fichero `serv.s` con las constantes de los servicios del sistema operativo:

```asm
#-- Código de los servicios del sistema operativo

	.eqv PRINT_INT    1
	.eqv READ_INT     5
	.eqv PRINT_STRING 4
	.eqv READ_STRING  8
	.eqv PRINT_CHAR   11
	.eqv READ_CHAR    12
	.eqv PRINT_INT_HEX 34
	.eqv EXIT         10
```

## Evaluación

La **evaluación** del programa se hace en **dos fases**:

* **Funcionalidad** (2.5 ptos): Se comprueba si el programa funciona, y si cumple con las especificaciones (Nombre del fichero correcto, ensablado sin errores, sin errores en tiempo de ejecución, resultado correcto, variables definidas en sus posiciones de memoria especificadas, etc). Esto se hace mediante un **script de test**, que automatiza el proceso  

* **Código** (2.5 ptos): Se inspecciona visualmente cómo está hecho el código: código limpio, claro, con comentarios, instrucciones correctas, fallos de programación, etc...

### TEST automático

El script de test está disponible, por si quieres probarlo con tus programas para practicar. También está disponible un mini-script para bajarse el rars 1.5 desde el repositorio de github 

TODO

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