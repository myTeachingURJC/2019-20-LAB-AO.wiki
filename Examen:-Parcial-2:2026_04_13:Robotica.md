![](https://github.com/myTeachingURJC/2019-20-LAB-AO/raw/master/wiki/Examenes/2019-12-11-Examen-practicas-ASA2/Portada/Portada.png)

# Examen Parcial 2: 2026-04-13. Robotica

* **Tiempo**: 50 minutos 
* **Descripción**: Examen Parcial 1. Laboratorio. Grado en Ingeniería de Robótica Software
* **Fecha**: 2025/Feb/24
* **Temario**: Sesiones L1-L4
  
## Contenido

* [Programa (10 Ptos)](#programa-10-ptos)  
* [Solución al programa](#soluci%C3%B3n-al-programa)  
* [Evaluación](#evaluaci%C3%B3n)  
* [Autores](#autores)
* [Licencia](#licencia)
* [Enlaces](#enlaces)


## Programa (10 ptos)

Los títulos en inglés (title/headings) se caracterizan por iniciar con mayúscula cada una de las palabras relevantes que lo componen. Hay diferentes estilos (Associated Press, APA, Chicago Manual of Style, MLA) que tienen pequeñas diferencias entre ellos.

El programa requerido en este ejercicio ha de llamarse headerCap.s y se pide realizar una transformación de una frase a un título de una forma simplificada que tiene que realizar las siguientes tareas:
- Ha de pedir al usuario la frase a transformar.
- La frase introducida por el usuario ha de almacenarse en memoria (no más de 120 caracteres).
- El programa ha de transformar la frase introducida por el usuario en otra cuyas palabras empiezan por mayúscula (en la misma zona de memoria).
      Esta transformación es independiente del tamaño de la palabra.
      Si la palabra empieza por mayúscula, por dígito o carácter especial no hay que hacer ninguna transformación
      La frase de entrada puede contener caracteres especiales o más de un espacio entre las palabras que se han de respetar en la cadena resultante
- El programa ha de imprimir la frase transformada

Ejemplo1 de ejecución:

```bash
Introduzca frase a capitalizar: **** user input : Learning RISC-V assembler language
La frase transformada es: Learning RISC-V Assembler Language
```

Ejemplo 2 de ejecución:

```bash
Introduzca frase a capitalizar: **** user input : 3GPP gx interface   description
La frase transformada es: 3GPP Gx Interface   Description
```

**NOTAS:**
Referencias de algunos caracteres ASCII que pueden ser útiles:
- 'A' es 0x41
- 'a' es 0x61
- 'z' es 0x7A
- El espacio en blanco es 0x20


## Solución al programa


```asm
#Programa que transforma una frase a un título con todas las palabras en mayúsculas

	.include "servicios.asm"
	
	.eqv NEW_WORD 1
	.eqv NO_NEW_WORD 0
	.eqv A_MIN 0x61 #'a'
	.eqv Z_MIN 0x7A #'z'
	.eqv SPACE 0x20 #' '
	.eqv DIF -0x20 # a (0x61) - A(0x41)
	.eqv TITLE_SIZE 121
	
	.data
title:	.space TITLE_SIZE
msg1:	.string "Introduzca frase a capitalizar: "
msg2: 	.string "La frase transformada es: "
	
	.text
	#Imprimir mensaje para pedir frase
	li a7, PRINT_STRING
	la a0, msg1
	ecall
	
	#Leer la frase del usuario
	li a7, READ_STRING
	li a1, TITLE_SIZE
	la a0, title
	ecall

	#Imprimir salto de linea
	#li a7, PRINT_CHAR
	#li a0, '\n'
	#ecall

	#Transformación
	la t0, title
	li t1, NEW_WORD
	
bucle:	
	lb t2, 0(t0) #lee el siguiente caracter
	#comprueba si es el final de la cadena
	beqz t2, fin_transformacion
	
	#comprueba si es minúscula
	li t3, A_MIN	
	blt t2,t3, no_minuscula
	li t3, Z_MIN
	bgt t2, t3, no_minuscula
		#es minúscula
	li t4, NEW_WORD
	bne t1, t4, incrementa_puntero
		#es minúscula y tengo el flag que me indica que es nueva palabra => Tranformo
		
	addi t2, t2, DIF #transforma minúscula en mayúscula
	sb t2,0(t0)      #guarda en string
	li t1, NO_NEW_WORD # quita marca para no cambiar siguientes caracteres
	j incrementa_puntero

no_minuscula:
	li t1, NO_NEW_WORD #resetea el flag, solo se pone si hay un espacio
	#comprobar si es un espacio => para saber que siguiente vocal hay que transformarla.
	li t3, SPACE
	bne t2,t3,incrementa_puntero
	li t1, NEW_WORD
		
incrementa_puntero:	
	addi t0, t0, 1

	 j bucle	 

fin_transformacion:		
	#Imprimir mensaje para mostrar transformación
	li a7, PRINT_STRING
	la a0, msg2
	ecall

	#Imprimir frase transformada
	li a7, PRINT_STRING
	la a0, title
	ecall
	
	#Imprimir salto de linea
	li a7, PRINT_CHAR
	li a0, '\n'
	ecall
			
	#exit
	li a7, EXIT
	ecall
```

## Evaluación

La evaluación se hace en dos fases:

- Comprobación de la funcionalidad siguiendo indicaciones en descripción de ejercicio
- Inspección visual del código: código limpio, claro, con definición de las constantes apropiadas, con comentarios, fallos de programación, nombre de fichero correcto, etc.

# Autores

* Juan Ignacio Pérez
* Miguel Ángel de Miguel
* [Juan González-Gómez](https://github.com/Obijuan) (Obijuan)

# Licencia

![](https://github.com/Obijuan/digital-electronics-with-open-FPGAs-tutorial/raw/master/wiki/portada/attribution-share-alike-creative-commons-license.png)

# Enlaces

* [Documentación de la ABI del RISCV](https://github.com/riscv/riscv-elf-psabi-doc/blob/master/riscv-elf.md)
* [Simulador RARS, en github](https://github.com/TheThirdOne/rars)
* [Universidad Rey Juan Carlos de Madrid](https://www.urjc.es/)
* [Escuela Técnica Superior de Ingeniería de Telecomunicaciones (URJC)](https://www.urjc.es/universidad/facultades/escuela-tecnica-superior-de-ingenieria-de-las-telecomunicaciones/content/etsit-escuela-tecnica-superior-de-ingenieria-de-telecomunicacion)