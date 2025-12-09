![](https://github.com/myTeachingURJC/2019-20-LAB-AO/raw/master/wiki/Examenes/2019-12-11-Examen-practicas-ASA2/Portada/Portada.png)

# Examen Parcial 2: 2025-11-19. Ciencia e Ingeniería de Datos

* **Tiempo**: 50 minutos 
* **Descripción**: Examen Parcial 2. Laboratorio. Grado de Ciencia e Ingeniería de Datos
* **Fecha**: 2024/Octubre/9
* **Temario**: Sesiones L5, L6, L7 y L8
  
## Contenido

* [Enunciado](#enunciado)  
  * [Test (5 Ptos)](#test-5-ptos)  
  * [Programa (5 Ptos)](#programa-5-ptos)  
* [Solución al programa](#soluci%C3%B3n-al-programa)  
* [Autores](#autores)
* [Licencia](#licencia)
* [Enlaces](#enlaces)

## Enunciado

El examen se ha realizado a través de Aula virtual. Tiene dos partes: **Test** y un **programa**

### Test (5 ptos)

* Realizado a través de Aula virtual
* 6 preguntas tipo test
* Las respuesats incorrectas restan un 33% del valor de la pregunta
* Solución disponible en Aula virtual

### Programa (5 ptos)

Hacer un programa en rars que pida dos cadenas al usuario (máx. 100 caracteres por cadena), las compare (ignorando entre mayúsculas y minúsculas) y devuelva el resultado. A continuación se muestran tres ejecuciones de dicho programa:

```bash
Introduzca la primera cadena: En un lugar de la Mancha
Introduzca la segunda cadena: de cuyo nombre no quiero acordarme
La cadena primera es mayor

Introduzca la primera cadena: hola
Introduzca la segunda cadena: HOLA
Las dos cadenas son iguales

Introduzca la primera cadena: te
Introduzca la segunda cadena: tejido
La cadena segunda es mayor
```

**Nota:** De forma resumida, para comparar dos cadenas hay que comparar caracter por caracter ambas cadenas hasta encontrar una diferencia o terminar alguna de las cadenas. Un carácter es mayor que otro si su código ASCII es mayor. Por ejemplo:   'Z' > 'A'   ,   'A' > '9'   y   '.' > ' '

## Solución al programa

Como siempre ocurre al programar, existen **infinitas soluciones**. Pero en todas ellas se debe **respetar las especificaciones**

Este es el contenido del programa:

```asm
#  Programa: ejercicioP2.asm
# Propósito: Compara dos cadenas introducidas por el usuario (no diferencia mayúsculas de minúsculas)
#     Autor: Javier Macías del Campo
#     Fecha: 09/11/2025

	.include "servicios.asm"

	.eqv MAX_CADENA 101  #100 caracteres más fin cadena
	.eqv PASA_MAY -32    # Valor a sumar para pasar a mayúscula => ASCII('a')-ASCII('A')

	.data
cad1:	.space MAX_CADENA
cad2:	.space MAX_CADENA
txtC1:	.string "Introduzca la primera cadena: "
txtC2:	.string "Introduzca la segunda cadena: "
txtM1:	.string "La cadena primera es mayor"
txtM2:	 .string "La cadena segunda es mayor"
txtIg:	.string "Las dos cadenas son iguales"

	.text
	
	#mensaje solicitando primera cadena
	la a0, txtC1
	li a7, PRINT_STRING
	ecall
	
	#leemos la primera cadena
	la a0, cad1
	li a1, MAX_CADENA
	li a7, READ_STRING
	ecall

	#mensaje solicitando segunda cadena
	la a0, txtC2
	li a7, PRINT_STRING
	ecall
			
	#leemos la segunda cadena
	la a0, cad2
	li a1, MAX_CADENA
	li a7, READ_STRING
	ecall

	li s3, 'a'           #s3=>ASCII 'a'
	li s4, 'z'           #s4=>ASCII 'z'
	
	#comparamos las dos cadenas
	la s1, cad1           #s1=>puntero a cadena 1
	la s2, cad2           #s2=>puntero a cadena 2
bucle:	lb t1, 0(s1)          #t1=>caracter a analizar cadena 1 
	blt t1, s3, car2      #saltar a car2 si el caracter en t1 menor que 'a'
	bgt t1, s4, car2      #saltar a car2 si el caracter en t1 mayor que 'z'
	addi t1, t1, PASA_MAY #pasamos el caracter t1 a mayúscula

car2:	lb t2, 0(s2)          #t2=>caracter a analizar cadena 2
	blt t2, s3, comp      #saltar a comp(arar) si el caracter en t1 menor que 'a'
	bgt t2, s4, comp      #saltar a comp(arar) si el caracter en t1 mayor que 'z'
	addi t2, t2, PASA_MAY #pasamos el caracter t2 a mayúscula

comp:	bnez t1, sigue        #saltamos si no finalizada la cadena 1
	bnez t2, mayor2       #si no fin cadena 2, la cadena 2 es mayor
	la a0, txtIg          #hemos terminado también la cadena 2 => las cadenas son iguales; lo mostramos
	li a7, PRINT_STRING
	ecall
	j fin

sigue: 	blt t1, t2, mayor2   #cadena 2 mayor 
	bgt t1, t2, mayor1   #cadena 1 mayor
	addi s1, s1, 1       #si llega aquí, todavía son iguales, avanzamos punteros a las cadenas
	addi s2, s2, 1
	j bucle

mayor1:	la a0, txtM1        #mostramos que la cadena 1 es mayor
	li a7, PRINT_STRING
	ecall
	j fin			

mayor2:	la a0, txtM2        #mostramos que la cadena 2 es mayor
	li a7, PRINT_STRING
	ecall

fin:	li a7, 10           #terminamos
	ecall
```

```asm
#   Archivo: servicios.asm
# Propósito: Códigos servicios S.O. para incluir en los programas rars
#     Autor: ObiJuan (con adiciones y comentarios de Javier Macías del Campo)
#     Fecha: 09/11/2024

	.eqv PRINT_INT    1
	.eqv PRINT_INT_U  36
	.eqv READ_INT     5
	.eqv PRINT_STRING 4
	.eqv READ_STRING  8
	.eqv PRINT_CHAR   11
	.eqv READ_CHAR    12
	.eqv EXIT         10

```


# Autores

* Miguel Ángel de Miguel
* Javier Macías

![](https://raw.githubusercontent.com/myTeachingURJC/2019-20-LAB-AO/master/wiki/Portada/logos-urjc-gsyc-peloto.png)

# Licencia

![](https://github.com/Obijuan/digital-electronics-with-open-FPGAs-tutorial/raw/master/wiki/portada/attribution-share-alike-creative-commons-license.png)

# Enlaces

* [Documentación de la ABI del RISCV](https://github.com/riscv/riscv-elf-psabi-doc/blob/master/riscv-elf.md)
* [Simulador RARS, en github](https://github.com/TheThirdOne/rars)
* [Universidad Rey Juan Carlos de Madrid](https://www.urjc.es/)
* [Escuela Técnica Superior de Ingeniería de Telecomunicaciones (URJC)](https://www.urjc.es/universidad/facultades/escuela-tecnica-superior-de-ingenieria-de-las-telecomunicaciones/content/etsit-escuela-tecnica-superior-de-ingenieria-de-telecomunicacion)