![](https://github.com/myTeachingURJC/2019-20-LAB-AO/blob/master/wiki/L08/Portada/Portada.png)

# Sesión Laboratorio 8: Práctica 3-2

* **Tiempo**: 2h
* **Fechas**: 
  * SAM: Miércoles, 30-Octubre-2019
  * Teleco: Jueves, 31-Octubre-2019  
* **Objetivos de la sesión**:
  * TODO
  
## Contenido

* [Introducción](#introducci%C3%B3n)  
* [Caracteres alfanuméricos: Tabla ASCII](#caracteres-alfanum%C3%A9ricos-tabla-ascii)  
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

## Caracteres alfanuméricos: Tabla ASCII

Los procesadores son **sistemas digitales**. Esto significa que funcionan con **números**. Son capaces de **almacenar**, **transportar** y **transformar números**. Estos números representan **instrucciones** o **datos**. Los números usados como datos pueden a su vez representar una **imagen**, un **vídeo**, un **sonido**, un **carácter**...

Los caracteres son **letras** (a,b,c...), **dígitos** (0,1,2...) o **signos de puntuación** (espacios, comas, paréntesis...). Para representar caracteres se usa una **codificación**: se asignan números para representar cada caracter. Una codificación muy extendida es el [Código ASCII](https://es.wikipedia.org/wiki/ASCII). Es el que usaremos

Así, por ejemplo, el código ASCII correspondiente a la **letra 'G'** es el **71** (0x47), y para la **letra 'g'** el **103** (0x67)

Cuando escribimos un caracter con sus **comillas**: 'g', en realidad nos estamos refiriendo a su **código ASCII**. En este caso sería el número 71

### Ejemplo: Codificación en ASCII

Desde nuestros programas en ensamblador podemos **referirnos** al código ASCII de cualquier carácter colocando las **comillas simples**




. En este ejemplo cargamos en los registros **t0** y **t1** los valores ASCII correspondientes a los caracteres **'g'** y **'G'**, y los imprimimos en la **consola** usando el servicio **PRINT_CHAR que ya conocemos

```asm
#-- Ejemplo de codificacion en ascii
#-- Usando las comillas simples nos
#-- referimos al código ASCII de un carácter

	.text
	
	#-- Que valores se cargan en t0 y t1?
	li t0, 'G'  
	li t1, 'g'
	
	#-- Terminar
	li a7, 10
	ecall
```

* **Ejecutar** el programa anterior, y observar los **valores** que se cargan en t0 y t1. **Comprobar** en una tabla ASCII que efectivamente se corresponden con los caracteres G y g

## TODO

https://github.com/myTeachingURJC/2018-19-LAB-AO/wiki/L7:-Pr%C3%A1ctica-3_2

## Actividades NO guiadas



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