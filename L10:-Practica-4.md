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

TODO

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