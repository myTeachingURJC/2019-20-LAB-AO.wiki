![](https://github.com/myTeachingURJC/2019-20-LAB-AO/raw/master/wiki/L10/Portada/Portada.png)

# Sesión Laboratorio 10: Práctica 4-2

* **Tiempo**: 2h
* **Fechas**: 
  * SAM: Miércoles, 13-Nov-2019
  * Teleco: Jueves, 15-Nov-2019  
* **Objetivos de la sesión**:
  * TODO
  
## Contenido

* [Introducción](#introducci%C3%B3n)  
* [Niveles de profundidad](#niveles-de-profundidad)  
* [Registros preservados y NO preservados](#registros-preservados-y-no-preservados)  
* TODO
* [Actividades NO guiadas](#actividades-no-guiadas)
  * [Ejercicio 1](#ejercicio-1)
  * [Ejercicio 2](#ejercicio-2)
  * [Ejercicio 3](#ejercicio-3)
  * [Ejercicio 4](#ejercicio-4)
  * [Ejercicio 5](#ejercicio-5)
  * [Ejercicio 6](#ejercicio-6)
  * [Ejercicio 7](#ejercicio-7)
  * [Ejercicio 8](#ejercicio-8)
  * [Ejercicio 9](#ejercicio-9)
  * [Ejercicio 10](#ejercicio-10)
* [Autores](#autores)
* [Licencia](#licencia)
* [Enlaces](#enlaces)

## Introducción

TODO

## Niveles de profundidad

Ya sabemos **dividir** nuestros programas en **dos partes**: el **programa principal** y una **subrutina**, que podemos llamar tantas veces como queramos, y que nos **devolverá el control** al punto siguiente desde donde fue invocada

Para abordar **problemas más complejos**, nos gustaría poder **dividir la subrutina**, a su vez, en **más subrutinas**. Así, tenemos una serie de **subrutinas encadenadas**, unas llamando a otras. Cada vez que llamamos a una subrutina, decimos que **descendemos un nivel de profundidad**. El **programa principal** está en el **Nivel de profundidad 0**. Al llamar a una subrutina, estamos en el **nivel 1**. Si desde el nivel 1, llamamos a otra subrutina, estaremos en el **nivel de pofundidad 2**. Y así sucesivamente

![](https://github.com/myTeachingURJC/2019-20-LAB-AO/raw/master/wiki/L10/niveles-01.png)

El **número de niveles** depende del número total de funciones en las que se haya particionado el problema y de cómo están organizadas. Es algo que define el **jefe de proyecto**. Nosotros en esta asignatura nos limitaremos a implementar las subrutinas tal cual nos las pidan

Según el **nivel de profundidad** dónde se encuentra cada función, establecemos la siguiente **clasificación**:

* **Programa principal**: Es el que está en el **Nivel 0**. Se encarga de invocar al resto de funciones
* **Subrutina Hoja** (o función Hoja): Es una subrutina que NO invoca a más subrutinas. Por tanto está en su último nivel de profundidad
* **Subrutina intermedia**: Es una subrutina que **NO** es el programa principal **NI una subrutina hoja**. Se encuentran a partir del nivel 1 y relizan al menos una llamada a otra función (que estará en el nivel 2)

## Registros preservados y NO preservados

La **ABI del RISCV** divide los registros en **dos categorías**, según el **comportamiento** que tienen al **invocar** a las **subrutinas**:

* **Registros preservados**:  Su **valor** debe ser el mismo **ANTES** y **DEPUÉS** de realizar la **llamada a la subrutina**. Es decir, son registros que está **prohibida su MODIFCACIÓN** en la subrutina. Se pueden usar dentro de la subrutina, pero sin alterar su valor. Antes de usarlos hay que **guardar su valor en memoria**, y **recuperarlo** antes de retornar de la subrutina. Así, el nivel superior los debe ver como si no se hubiesen modificado nunca

Los registros que se **preservan** son los **estáticos**: *s0-s11* y el **puntero de pila**: *sp*

Este fragmento de **código** es **correcto**:

```asm

#..... Por aquí habría más instrucciones

#-- Inicializar s0 a 30
li s0, 30

#-- s0 vale 30
jal tarea1

#-- s0 sigue valiendo 30
addi s0, s0, 1

#-- Ahora vale 31. Como su valor se ha preservado al llamar a tarea1,
#-- lo podemos incrementar al retornar

#... Por aquí habría más instrucciones
```

* **Registros NO preservados**: Las subrutinas pueden **alterar** su valor. No sabemos qué subrutinas alteran qué registros. Por eso **SIEMPRE** supondremos que al llamar a una subrutina, estos registros **PIERDEN SU VALOR**. Y por tanto, tras cada llamada habrá que **inicializarlos** otra vez

Los registros que **NO preservan** su valor son los **temporales**: *t0-t6* y los de **argumentos**: *a0-a7*

Así, este ejemplo es **TOTALMENTE INCORRECTO**, y **viola el convenio**, aunque llegase a funcionar bien:

```asm
#-- Asignar 30 a t0
li t0, 30

#-- t0 es un registro temporal. No se preserva su valor al 
#-- llamar a una subrutina
jal tarea1

#-- ¿cuanto vale t0?: INDEFINIDO. No se puede usar
#-- Hay que inicializarlo

#-- Si hacemos esto, VIOLAMOS el convenio
addi t0, t0, 1
```
Podría ocurrir que la subrutina tarea1 no usase el registro t0, y por tanto que al ejecutar este programa funcionase perfectamente. Sin embargo, en algún momento, otro ingeniero podría modificar la subrutina tarea1 y usar t0 (porque el convenio se lo permite, lo puede hacer). Entonces dejaría de funcionar este trozo de código (y sería un error difícil de encontrar si es un proyecto grande)

## TODO

https://github.com/myTeachingURJC/2018-19-LAB-AO/wiki/L9:-Pr%C3%A1ctica-4_2

## Actividades NO guiadas

TODO

### Ejercicio 1


### Ejercicio 2


### Ejercicio 3


### Ejercicio 4


### Ejercicio 5


### Ejercicio 6


### Ejercicio 7


### Ejercicio 8 


### Ejercicio 9


### Ejercicio 10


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