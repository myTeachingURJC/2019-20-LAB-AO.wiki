![](https://github.com/myTeachingURJC/2019-20-LAB-AO/blob/master/wiki/Portada/Portada-soluciones.svg)

# Introducción

Solución a los ejercicios de la [Sesión L2](https://github.com/myTeachingURJC/2019-20-LAB-AO/wiki/L2:-Practica-1)
  
## Contenido

* [Ejercicio 1](#ejercicio-1)
* [Ejercicio 2](#ejercicio-2)
* [Ejercicio 3](#ejercicio-3)
* [Ejercicio 4](#ejercicio-4)
* [Ejercicio 5](#ejercicio-5)
* [Ejercicio 6](#ejercicio-6)
* [Ejercicio 7](#ejercicio-7)
* Ejercicio 8 🚧
* Ejercicio 9 🚧
* Ejercicio 10 🚧
* [Autores](#autores)
* [Licencia](#licencia)
* [Enlaces](#enlaces)


# Ejercicio 1

([Ver enunciado](https://github.com/myTeachingURJC/2019-20-LAB-AO/wiki/L2:-Practica-1#ejercicio-1))  
1. El programa [suma-enteros.s](https://github.com/myTeachingURJC/2019-20-LAB-AO/blob/master/wiki/L02/download/suma-enteros.s) tiene **5 instrucciones** en código máquina. Para comprobarlo hay que **ensamblar** el programa y contar el número de filas de la columna que pone **Code**

![](https://github.com/myTeachingURJC/2019-20-LAB-AO/blob/master/wiki/L02/Soluciones/Ej-01-01.png)  

2. El programa tiene **5 instrucciones**. Cada instrucción ocupa **4 bytes**. Por tanto, su tamaño es de 5 * 4 = **20 bytes** 

3. Para completar la tabla sólo hay que mirar en la columna que pone **Address**. Esa columna nos indica las direcciones donde se almacena cada una de las instrucciones. Como las instrucciones son **siempre** de 4 bytes (32-bits) estas direcciones siempre serán **múltiplos de 4**

![](https://github.com/myTeachingURJC/2019-20-LAB-AO/blob/master/wiki/L02/Soluciones/Ej-01-02.png)  

Así es como queda la tabla que nos piden:

|  Direccion (alineada) | Instrucción en código máq. |
|-----------------------|----------------------------|
|   0x00400000          |  00000293                  |
|   0x00400004          |  00000313                  |
|   0x00400008          |  00128293                  |
|   0x0040000c          |  00530333                  |
|   0x00400010          |  ff9ff06f                  |

4. Lo que nos piden es que indiquemos qué byte es el que está almacenado en cada una de las posiciones de memoria. Dado que el **byte** es la unidad mínima de información en Informática, las memorias siempre tienen granularidad de bytes: es decir, que aunque almacenemos números mayores de 8-bits, siempre podemos acceder a los bytes individuales

Para completar la tabla tanemos que saber que el procesador RISC-V utiliza una **ordenación** de tipo **Little-endian**, lo que significa que el **byte de menor peso** de la instruccion **siempre** se almacena en la dirección más baja

Así es como queda la tabla pedida:

|  Dirección |  Byte  |
|------------|--------|
| 0x004000| 93 |
| 0x004001| 02 |
| 0x004002| 00 |
| 0x004003| 00 |
| 0x004004| 13 |
| 0x004005| 03 |
| 0x004006| 00 |
| 0x004007| 00 |
| 0x004008| 93 |
| 0x004009| 82 |
| 0x00400a| 12 |
| 0x00400b| 00 |
| 0x00400c| 33 |
| 0x00400d| 03 |
| 0x00400e| 53 |
| 0x00400f| 00 |
| 0x004010| 6f |
| 0x004011| f0 |
| 0x004012| 9f |
| 0x004013| ff |

5. El objetivo de este ejercicio es que practiques ejecutando el programa paso a paso. Pero para facilitar la depuración de estos programas, resulta muy útil colocar un Breakpoint en la instrucción `j` y ver lo que ocurre en la pasada número 25. Basta con darle al botón de play hasta que veamos que el registro `x5` toma el valor `25`. El resultado acumulado hasta el momento lo tenemos en `x6`, cuyo valor es de **325**

![](https://github.com/myTeachingURJC/2019-20-LAB-AO/blob/master/wiki/L02/Soluciones/Ej-01-03.gif)  

# Ejercicio 2



# Ejercicio 3


# Ejercicio 4


# Ejercicio 5



# Ejercicio 6



# Ejercicio 7


# Ejercicio 8

# Ejercicio 9

# Ejercicio 10

# Autores

* [Juan González-Gómez](https://obijuan.github.io/) (Obijuan)
* [Katia Leal Algara](https://gsyc.urjc.es/~katia/)
* [Miguel Ángel de Miguel Paraíso](https://github.com/midemig)  
* [Javier Macias del Campo](https://github.com/javierMaciasGMAIL)  

![](https://github.com/myTeachingURJC/2019-20-LAB-AO/blob/master/wiki/Portada/Logo-urjc-gsyc.svg)  

# Licencia

[![](https://github.com/myTeachingURJC/2019-20-LAB-AO/blob/master/wiki/Portada/Logo-cc-by-sa.svg)](https://creativecommons.org/licenses/by-sa/4.0/deed.en)  

# Enlaces

* [Universidad Rey Juan Carlos de Madrid](https://www.urjc.es/)
* [Escuela de Ingeniería de Fuenlabrada (URJC)](https://www.urjc.es/eif)  

