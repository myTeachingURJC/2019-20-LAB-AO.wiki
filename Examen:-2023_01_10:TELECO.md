![](https://github.com/myTeachingURJC/2019-20-LAB-AO/raw/master/wiki/Examenes/2019-12-11-Examen-practicas-ASA2/Portada/Portada.png)

# Examen convocatoria ordinaria: 2023-01-10. TELECO

* **Tiempo**: 2h
* **Tipo de examen**: Presencial, en los Laboratorios Linux de la URJC. Entrega realizada a través de Aula Virtual 
* **Grados**:   
* **Descripción**: Enunciado del examen y SOLUCIONES
  
## Contenido

* [Enunciado](#enunciado)  
* [Solución](#soluci%C3%B3n)  
  * [Pregunta 1: función doble() (2 puntos)](#pregunta-1-funci%C3%B3n-doble-2-puntos)  
  * [Pregunta 2: Programa de prueba test_printbin.s (3 puntos)](#pregunta-2-programa-de-prueba-test_printbins)
  * [Pregunta 3: Programa principal dec2bin.s (2.5 puntos)](#pregunta-3-programa-principal-dec2bins-25-puntos)  
  * [Pregunta 4: Función test_printbin() (2 puntos)](#pregunta-4-funci%C3%B3n-test_printbin-2-puntos)  
  * [Pregunta 5: Programa principal main.s (0.5 puntos)](#pregunta-5-programa-principal-mains-05-puntos)  
* [Autores](#autores)
* [Licencia](#licencia)
* [Enlaces](#enlaces)

## Enunciado

* [2023-01-10-exam-Enunciado-Teleco.pdf](https://github.com/myTeachingURJC/2019-20-LAB-AO/raw/master/wiki/Examenes/2023-01-10-TELECO/2023-01-10-exam-Enunciado-Teleco.pdf)  

## Solución 

### Pregunta 1: Función doble() (2 puntos)

Está implementada en el fichero **doble.s** (ESPECIFICACIONES):

```asm
#----------------------------------------------------------------
#-- Funcion doble(n): Calcula el doble del numero recibido
#-------------------------------
#-- ENTRADAS:
#--    * a0:  Numero a doblar
#-- SALIDAS:
#--    * a0: Numero doble (2 * a0)
#----------------------------------------------------------------

	.globl doble
	
	.text

doble:

	#-- Es una función hoja, por lo que no hay que guardar la direccion
	#-- de retorno en la pila
	add a0, a0, a0

	ret
```

### Pregunta 2: Programa principal main.s (3 puntos)

**Programa principal** utilizado para comprobar el funcionamiento de la función anterior (doble()):

Fichero **main.s** (ESPECIFICACIONES):

```asm
#----------------------------------
#-- Programa principal:
#----------------------------------

	.include "so.s"

	.data

	#-- Mensajes indicados en la ESPECIFICACION
msg1: 	.string "Introduzca un numero entero: "
msg2:   .string "El doble de "
msg3:   .string " es "

	.text
	
	#------ Pedir un numero al usuario
	#-- Imprmir los mensajes pedidos (ESPECIFICACION) 
	la a0, msg1
	li a7, PRINT_STRING
	ecall
	
	#-- Lectura del numero entero (n)
	li a7, READ_INT
	ecall
	
	#-- a0 contiene el numero introducido por el usuario
	#-- Lo guardamos en s0 para no perderlo
	mv s0, a0
	
	#-- Calcular el doble del numero
	jal doble
	
	#-- a0 contiene el doble
	mv s1, a0  #-- Guardar el doble en s1
	
	#-- Imprimir el resultado:
	la a0, msg2
	li a7, PRINT_STRING
	ecall
	
	#-- Imprimir el numero original
	mv a0, s0
	li a7, PRINT_INT
	ecall
	
	#-- Imprimir el mensaje 3
	la a0, msg3
	li a7, PRINT_STRING
	ecall
	
	#-- Imprimir el resultado
	mv a0, s1
	li a7, PRINT_INT
	ecall
	
	
	#-- Terminar
	li a7, EXIT
	ecall 
```

### Pregunta 3: Programa principal cuadruple.s (3 puntos)  

Fichero **cuadruple.s** (ESPECIFICACIONES):

```asm
#----------------------------------------------------------------
#-- Funcion cuadruple(n): Calcula el cuadruple del numero recibido
#-------------------------------
#-- ENTRADAS:
#--    * a0:  Numero a cuatriplicar
#-- SALIDAS:
#--    * a0: Numero cuatriplicado (4 * a0)
#----------------------------------------------------------------

	.globl cuadruple

	.text
	
	#-- Es una funcion intermecia, por lo que hay que crear la pila
	#-- para guardar la direccion de retorno
cuadruple:

	#-- Crear la pila
	addi sp,sp, -16
	
	#-- Almacenar direccion de retorno 
	sw ra, 12(sp)

	#-- Calcular el doble
	jal doble
	
	#-- En a0 obtenemos el doble
	
	#-- Calcular otra vez el doble
	jal doble
	
	#-- En a0 tenemos el cuadruple
	
	#-- Recuperar la direccion de retorno de la pila
	lw ra, 12(sp)

	#-- Eliminar pila
	addi sp,sp, 16
	ret

```

### Pregunta 4: Programa principal main2.s (2 puntos)

Esta función se encuentra dentro del **main2.s** (ESPECIFICACIONES)

```asm
#----------------------------------
#-- Programa principal:
#----------------------------------

	.include "so.s"

	.data

	#-- Mensajes indicados en la ESPECIFICACION
msg1: 	.string "Introduzca un numero entero: "
msg2:   .string "El cuadruple de "
msg3:   .string " es "

	.text
	
	#------ Pedir un numero al usuario
	#-- Imprmir los mensajes pedidos (ESPECIFICACION) 
	la a0, msg1
	li a7, PRINT_STRING
	ecall
	
	#-- Lectura del numero entero (n)
	li a7, READ_INT
	ecall
	
	#-- a0 contiene el numero introducido por el usuario
	#-- Lo guardamos en s0 para no perderlo
	mv s0, a0
	
	#-- Calcular el doble del numero
	jal cuadruple
	
	#-- a0 contiene el doble
	mv s1, a0  #-- Guardar el doble en s1
	
	#-- Imprimir el resultado:
	la a0, msg2
	li a7, PRINT_STRING
	ecall
	
	#-- Imprimir el numero original
	mv a0, s0
	li a7, PRINT_INT
	ecall
	
	#-- Imprimir el mensaje 3
	la a0, msg3
	li a7, PRINT_STRING
	ecall
	
	#-- Imprimir el resultado
	mv a0, s1
	li a7, PRINT_INT
	ecall
	
	
	#-- Terminar
	li a7, EXIT
	ecall 
```

### Fichero so.s

Según las ESPECIFICACIONES, todas las constantes necesarias para **los servicios del sistema operativo** se deben situar en el fichero **so.s**:

```asm
#-- Código de los servicios del sistema operativo
#-- Incluir estos archivos en tus programas
#-- para acceder a ellos fácilmente, y hacerlos más
#-- legibles

	
	
	.eqv PRINT_STRING 4
	.eqv READ_STRING  8
	.eqv READ_INT     5
	.eqv PRINT_INT    1
	.eqv PRINT_CHAR   11
	.eqv READ_CHAR    12
	.eqv EXIT         10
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