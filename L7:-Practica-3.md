![](https://github.com/myTeachingURJC/2019-20-LAB-AO/raw/master/wiki/L07/Portada/Portada.png)

# Sesión Laboratorio 7: Práctica 3-1

* **Tiempo**: 2h
* **Fechas**: 
  * SAM: Miércoles, 23-Octubre-2019
  * Teleco: Viernes,25-Octubre-2019  
* **Objetivos de la sesión**:
  TODO
  
## Contenido

* [Introducción](#introducci%C3%B3n)  
* [Saltos incondicionales](#saltos-incondicionales)  
TODO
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

Ya vimos que el **comportamiento** por defecto del procesador es **leer** una instrucción de memoria, **ejecutarla**, leer la siguiente, ejecutarla... Las instrucciones se van ejecutando **secuencialmente**, una detrás de otra

Sin embargo, ese comportamiento lo podemos **alterar** para que se ejecuten **instrucciones situadas** en **otros lugares** de la memoria. Es lo que se denominan **saltos**

## Saltos incondicionales

Mediante las **instrucciones de salto incondicional** modificamos el comportamiento del microprocesador para que siga **ejecutando** instrucciones situadas en **otro punto de la memoria**. En vez de continuar con la siguiente instrucción, podemos indicarle que ejecute las que se encuentran a partir de una **dirección de memoria**. La **instrucción** que utilizaremos para hacer estos **saltos** es **b** (branch)

### Salto hacia adelante

En este ejemplo le damos **los dos valores** testigo *0xCAFE* y *0xBACA* a los registros **t0** y **t1** al comienzo del programa. Realizamos un **salto hacia adelante** para continuar con la ejecución de las instrucciones situadas a partir de la **dirección de memoria** indicada por la **etiqueta salta**. El código de ahí simplemente devuelve el control al sistema operativo

```asm
#-- Ejemplo de salto incondicional
#-- hacia adelante	
	.text
	
	#-- Dar valores a t0 y t1
	li t0, 0xCAFE
	li t1, 0xBACA
	
	#-- El procesador comienza a ejecutar
	#-- las instrucciones etiquetadas como salta
	b salta
	
	#-- "Salta" por encima de estas instrucciones,
	#-- que NO se ejecutan
	li t0, 0x0000
	li t1, 0xFFFF

salta:
	#-- Terminar
	li a7, 10
	ecall	
	
	#-- Los registros t0 y t1 
	#-- valen CAFE y BACA respectivamente
```

Observamos que hay **dos instrucciones** que dan los valores **0x0000** y **0xFFFF** a los registros **t0** y **t1**, que **NUNCA** se ejecutan. El procesador ha pasado por "encima de ellas" (decimos que las ha saltado) para continuar ejecutando las que están a partir de la etiqueta salta

De esta forma, al **ejecutar el programa**, observamos que los valores de **t0** y **t1** son los que se han establecido al comienzo: **0xCAFE** y **0xBACA**

![](https://github.com/myTeachingURJC/2018-19-LAB-AO/raw/master/wiki/L06/branch-01.png)

En esta **animación** de la **ejecución paso a paso** del programa se ve más claramente **el salto** que hace el microprocesador

![](https://github.com/myTeachingURJC/2018-19-LAB-AO/raw/master/wiki/L06/branch-01.gif)

## TODO

https://github.com/myTeachingURJC/2018-19-LAB-AO/wiki/L6:-Pr%C3%A1ctica-3
TODO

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