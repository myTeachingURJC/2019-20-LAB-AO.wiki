![](https://github.com/myTeachingURJC/2019-20-LAB-AO/raw/master/wiki/Examenes/2019-12-11-Examen-practicas-ASA2/Portada/Portada.png)

# Examen Parcial 1: 2026-10-21. GISAM

* **Tiempo**: 50 minutos 
* **Descripción**: Examen Parcial 1. Laboratorio. Grado en Ingeniería de Sistemas Audiovisuales y Multimedia
* **Fecha**: 2026/Oct/21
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

Escribe un programa en ensamblador del RISC-V, en el fichero **expresion.s**, que calcule la siguiente expresion:

```
f =  a  + b + c + d + 0x80
```

Donde `a`, `b`, `c`, `d` y `f` son cinco variables almacenadas en memoria, consecutivamente, siendo `a` la primera variable del segmento de datos

Los valores iniciales del segmento de datos son 2, 4, 0x20, 0x40 y 0, que se corresponden con las 5 variables anteriores

El programa debe leer las variables a,b,c y d de memoria, evaluar la expresión y almacenar el resultado en la variable `f`


## BONUS: 
Conseguirás este bonus si envías el valor de `f` al display de 7 segmentos derecho e indicas en los comentarios del programa lo que aparece en él

## Solución al programa

```asm
#-- Solucion

	#-- BONUS: Direccion del display de 7 segmentos derecho
	.eqv DISP_R 0xFFFF0010

	.data
a:	.word 2     #-- Especificaciones
b:	.word 4     #-- Especificaciones
c:	.word 0x20  #-- Especificaciones
d:	.word 0x40  #-- Especificaciones
f:      .word 0 #-- Especificaciones


	.text
	
	
	#-- x1: Puntero de acceso a memoria
	la x1, a
	
	#-- f =  a  + b + c + d + 0x80
	#-- x10  x5  x6   x7  x8
	
	#-- Lectura de las variables:a, b, c y d de memoria
	lw x5, 0(x1)
	lw x6, 4(x1)
	lw x7, 8(x1)
	lw x8, 12(x1)
	
	#-- Calcular la expresion f = a + b + c + d + 0x80
	#-- x10 = x5 + x6 + x7 + x8 + 0x80
	add x10, x5, x6
	add x10, x10, x7
	add x10, x10, x8
	addi x10, x10, 0x80
	
	#-- Almacenar el resultado en f
	sw x10, 16(x1)
	
        #-- BONUS!
	#-- Escribir f en el display de 7 segmentos
	#-- Metermos en x1 la direccion del display
	li x1, DISP_R
	sw x10, 0(x1)
        #-- En el display de 7 segmentos aparece "4."
	#-- (el dígito 4 y el punto)
	
	#-- Terminar
	li a7, 10
	ecall
```

Este programa tiene **11 instrucciones** por lo que se cumple el BONUS! 🏅


## Evaluación

🚧 TODO 🚧

La **evaluación** del programa se hace en **dos fases**:

* **Funcionalidad** (2.5 ptos): Se comprueba si el programa funciona, y si **cumple con las especificaciones** (Nombre del fichero correcto, ensablado sin errores, sin errores en tiempo de ejecución, resultado correcto, variables definidas en sus posiciones de memoria especificadas, etc). Esto se hace mediante un **script de test**, que automatiza el proceso. Se quitan puntos según los **errores** encontrados:
  * Violación de especificaciones: -0.5
  * Programa no ensambla: -0.5
  * Error en tiempo de ejecución al pasar las pruebas: Runtime error: -0.5
  * Retraso en la entrega: -0.5 
  * No hay segmento de código: -0.5  
  * Variable no contiene el valor correcto: -0.5
  * El programa no termina (-0.5): No se llama al servicio exit del sistema operativo para terminar el programa de forma controlada


* **Código** (2.5 ptos): Se inspecciona visualmente cómo está hecho el código: código limpio, claro, con comentarios, instrucciones correctas, fallos de programación, etc... Se restan puntos por **errores** encontrados en el código:
  * No hay instrucción sw para escribir en variable (-0.5)
  * Registros inicializados con CONSTANTES cuando el enunciado pide leerlos de memoria (variables) (-0.5)
  * Código sin sentido (-0.5): Se ha introducido una instrucción, o directiva, que no tiene relación con el enunciado y no se da una explicación explícita de porqué se ha puesto
  * Comentario contradictorio (-0.5): La instrucción hace una cosa, pero en los comentarios se indica otra distinta
  * Comentarios no coherentes (-0.5): Se indica algo en los comentarios que no tiene nada que ver con el código que se está escribiendo
  * Uso de un registro NO inicializado (-0.5)
  * Violacion de especificaciones (-0.5)
  * Dato inventado (-0.5). El código añade algo, o supone algo que no tiene sentido según lo que dice el enunciado
  * Error en calculos (-0.5)
  * No hay comentarios, o son muy escasos (-0.5)


# Autores
* [Ismael Gómez Talal](https://servicios.urjc.es/pdi/ver/ismael.gomez.talal)
* [Juan González-Gómez](https://github.com/Obijuan) (Obijuan)

![](https://raw.githubusercontent.com/myTeachingURJC/2019-20-LAB-AO/master/wiki/Portada/logos-urjc-gsyc-peloto.png)

# Licencia

![](https://github.com/Obijuan/digital-electronics-with-open-FPGAs-tutorial/raw/master/wiki/portada/attribution-share-alike-creative-commons-license.png)

# Enlaces

* [Arquitbot](https://github.com/Obijuan/arquibot)  
* [Documentación de la ABI del RISCV](https://github.com/riscv/riscv-elf-psabi-doc/blob/master/riscv-elf.md)
* [Simulador RARS, en github](https://github.com/TheThirdOne/rars)
* [Universidad Rey Juan Carlos de Madrid](https://www.urjc.es/)
* [Escuela Técnica Superior de Ingeniería de Telecomunicaciones (URJC)](https://www.urjc.es/universidad/facultades/escuela-tecnica-superior-de-ingenieria-de-las-telecomunicaciones/content/etsit-escuela-tecnica-superior-de-ingenieria-de-telecomunicacion)