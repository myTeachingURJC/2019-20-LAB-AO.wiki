![](https://github.com/myTeachingURJC/2019-20-LAB-AO/raw/master/wiki/Examenes/2019-12-11-Examen-practicas-ASA2/Portada/Portada.png)

# Examen Parcial 1: 2023-02-27. Robotica

* **Tiempo**: 40 minutos 
* **Descripción**: Examen Parcial 1. Laboratorio. Grado en Ingeniería de Robótica Software
* **Fecha**: 2023/Feb/27
* **Temario**: Sesiones L1-L4
  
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

Escribe un programa en ensamblador del RISC-V, en el fichero **calculos.s**, que contenga 3 variables enteras denominadas `var1`, `var2` y `var3` que se deben situar en ese orden en el segmento de datos (`var1` debe estar en la primera posición de memoria disponible). La variable `var1` está inicializada con el valor constante 0xAA. Las variables `var2` y `var3` almacenan los resultados de los siguientes cálculos:

* `var2 = (a - b) + c + 5`
* `var3 = var2 + 1`

Las expresiones se deben evaluar para los valores a=10; b=20; c=30


## Bonus: Puntuación extra si el programa tiene menos de 14 instrucciones

**NOTA**: Envía el fichero calculos.s con la solución como una entrega del laboratorio

## Solución al programa

Como siempre ocurre al programar, existen **infinitas soluciones**. Pero en todas ellas se debe **respetar la especificación**

Este es el contenido del fichero **calculos.s**:

 ```asm
##-- Programa para realizar los siguientes calculos
##-- var1 = 0xAA
##-- var2 =  (a - b) + c + 5
##-- var3 = var2 + 1

	.data 
	
	#-- Variables
	#-- ESPECIFICACION: Variables en orden
var1:	.word 0xAA  #-- ESPECIFICACION
var2:   .word 0
var3:   .word 0

	.text
	
	#--- Valores iniciales
	#--- a=10; b=20; c=30
	li x1, 10
	li x2, 20
	li x3, 30
	
	#--- Realizar el cálculo: var2 =  (a - b) + c + 5
	#--                        x10 =  (x1 - x2) + x3 + 5
	sub x10, x1, x2   #-- x10 = x1 - x2
	add x10, x10, x3  #-- x10 = (x1 - x2) + x3
	addi x10,x10,5    #-- X10 = (x1 - x2) + x3 + 5
	
	#-- Almacenar el cálculo en var2
	la x11, var2
	sw x10, 0(x11)  #-- Almacenar var2 = (a - b) + c + 5
	
	#-- Almacenar el cálculo incrementado en var3
	addi x10,x10,1 #-- x10 = var2 + 1
	sw x10, 4(x11) #-- Almacenar var3 = var2 + 1
	
	
	#-- Terminar	
	li a7, 10
	ecall
```

Este programa tiene 13 instrucciones. Se cumple el BONUS!


## Evaluación

La **evaluación** del programa se hace en **dos fases**:

* **Funcionalidad** (2.5 ptos): Se comprueba si el programa funciona, y si cumple con las especificaciones (Nombre del fichero correcto, ensablado sin errores, sin errores en tiempo de ejecución, resultado correcto, variables definidas en sus posiciones de memoria especificadas, etc). Esto se hace mediante un **script de test**, que automatiza el proceso  

* **Código** (2.5 ptos): Se inspecciona visualmente cómo está hecho el código: código limpio, claro, con comentarios, instrucciones correctas, fallos de programación, etc...

### TEST automático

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