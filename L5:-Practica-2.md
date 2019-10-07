![](https://github.com/myTeachingURJC/2019-20-LAB-AO/raw/master/wiki/L05/Portada/Portada.png)

# Sesión Laboratorio 5: Práctica 2-2

* **Tiempo**: 2h
* **Fechas**: 
  * SAM: Miércoles, 09-Octubre-2019
  * Teleco: Viernes,11-Octubre-2019  
* **Objetivos de la sesión**: TODO
  
## Contenido

* [Introducción](#introducci%C3%B3n)  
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
  * [Ejercicio 11](#ejercicio-11)
* [Autores](#autores)
* [Licencia](#licencia)
* [Enlaces](#enlaces)

## Introducción

TODO

## La Interfaz binaria de aplicaciones (ABI) de RISC-V

Nuestros programas no se ejecutan de forma aislada, sino que **interactúan** con el **sistema operativo** y las **bibliotecas del sistema**, que son programas diseñados por otras personas. Para que dos programas (módulos) puedan interactuar entre sí, se definen una [ABI](https://es.wikipedia.org/wiki/Interfaz_binaria_de_aplicaciones): **Interfaz binaria de aplicaciones**. En esta interfaz se determina cómo deben intercambiar información estas aplicaciones para que sean compatibles

Name    | ABI Mnemonic | Meaning                | Preserved across calls?
--------|--------------|------------------------|------------------------
x0      | zero         | Zero                   | -- (Immutable)
x1      | ra           | Return address         | No
x2      | sp           | Stack pointer          | Yes
x3      | gp           | Global pointer         | -- (Unallocatable)
x4      | tp           | Thread pointer         | -- (Unallocatable)
x5-x7   | t0-t2        | Temporary registers    | No
x8-x9   | s0-s1        | Callee-saved registers | Yes
x10-x17 | a0-a7        | Argument registers     | No
x18-x27 | s2-s11       | Callee-saved registers | Yes
x28-x31 | t3-t6        | Temporary registers    | No

TODO
* Uso de registros
* Llamadas al sistema
* Programa principal: punto entrada y punto de salida
* Llamada al sistema: exit
* Llamada al sistema: read int
* Llamada al sistema: pritn int
* Suma de dos numeros: almacenamiento en memoria, suma, y guardado en memoria
* Cadenas de caracteres
* Servicio: print string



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

### Ejercicio 11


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