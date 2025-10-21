![](https://github.com/myTeachingURJC/2019-20-LAB-AO/raw/master/wiki/Examenes/2019-12-11-Examen-practicas-ASA2/Portada/Portada.png)

# Examen Parcial 1: 2025-10-20. GISAM

* **Tiempo**: 50 minutos 
* **Descripción**: Examen Parcial 1. Laboratorio. Grado en Ingeniería de Sistemas Audiovisuales y Multimedia
* **Fecha**: 2025/Oct/20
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

Escribe un programa en ensamblador del RISC-V, en el fichero **term.s**, que calcule la siguiente expresion:

```
c = b - 4a - 3
```

Donde `a` y `b` son dos **variables** almacenadas en memoria, consecutivamente. En la primera posición del segmento de datos se debe almacenar el valor 0xCAFEBACA. A continuación se sitúan las variables `a` y `b`, con los valores iniciales de 10 y 100 respectivamente. Tras ellas se encuentra la variable `c` 

El programa debe leer las variables `a` y `b` de memoria, realizar el cálculo indicado en la expresión, y situar el resultado en la variable `c` en memoria

Utiliza el **registro x9** para almacenar el cálculo final de la expresión, que luego se almacena en la variable `c`


## BONUS: 
Conseguirás este bonus si has obtenido la máxima puntuación (programa perfecto) y si tu programa tiene **11 instrucciones o menos**

## Solución al programa

```asm
# Expresion a calcular: c = b - 4a - 3

	.data
	
	# -- Valor almacenado en la primera posicion del segmento de datos
	.word 0xCAFEBACA  #-- ESPECIFICACION
	
	# -- Variables
a:	.word 10   #-- Variable a
    .word 100  #-- Variable b
	.word 0    #-- Variable c

	.text
	
	#-- Registro x1: Direccion de a
	la x1, a
	
	#-- Leer las variables a y b
	#-- x2 = a
	lw x2, 0(x1)
	
	#-- b está 4 bytes más arriba que a
	#--x3 = b
	lw x3, 4(x1)
	
	#-- Calcular la expresion
	#--  c =  b - 4a   - 3
	#-- x9 = x3 - 4*x2 - 3
	#-- Hay que usar x9 por ESPECIFICACIONES
	
	#-- Calculo de 4a
	add x2, x2, x2  #-- 2a
	add x2, x2, x2  #-- 4a
	
	#-- c = b - 4a
	#-- x9 x3  x2
	sub x9, x3, x2
	
	#-- c = (b - 4a) - 3
	addi x9, x9, -3
	
	#-- x9 contiene el resultado final (ESPECIFICACIONES)
	#-- Lo almacenamos en la variable c
	#-- La variable c está 8 bytes por encima de a
	sw x9, 8(x1)
	
	# -- Terminar
	li a7, 10
	ecall

```

Este programa tiene **11 instrucciones** por lo que se cumple el BONUS! 🏅


## Evaluación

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

### TEST automático

Para comprobar la funcionalidad se utiliza la herramienta [Arquibot](https://github.com/Obijuan/arquibot), que son un conjunto de programas **python** que ejecutan el simulador RARS en línea de comando y comprueban el funcionamiento correcto del programa en ensamblador entregado por el estudiantado

Para comprobar tu solución sigue estas instrucciones:

🚧 TODO 🚧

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