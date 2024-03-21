![](https://github.com/myTeachingURJC/2019-20-LAB-AO/raw/master/wiki/Examenes/2019-12-11-Examen-practicas-ASA2/Portada/Portada.png)

# Examen Parcial 2: 2024-03-20. Robotica

* **Tiempo**: 50 minutos 
* **Descripción**: Examen Parcial 2. Laboratorio. Grado en Ingeniería de Robótica Software
* **Fecha**: 2024/Marzo/20
* **Temario**: Sesiones L5,L6 y L7
  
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

Escribe un programa en ensamblador del RISC-V, en un fichero llamado cuenta.s, que pida al usuario de la aplicación dos números enteros:

Primer numero: <input>

Segundo numero: <input>

La lógica de la aplicación será la siguiente:

    En el caso de que sea el mismo número, la aplicación deberá imprimir el mensaje "Iguales" en una línea

    En el caso de que el segundo número sea mayor que el primero, se imprimirá a continuación en una nueva línea un mensaje que diga: "Cuenta hacia delante" y en la siguiente línea la secuencia de números desde el primero hasta el segundo ambos incluidos separados por espacios.
    En el caso contrario en el que el segundo es menor que el primero, se imprimirá un mensaje en una nueva línea que diga: "Cuenta atrás" y en la siguiente línea la secuencia de números desde el primero hasta el segundo, ambos incluidos,  separados por espacios.

Ejemplo de tres ejecuciones consecutivas en RARS:

![](https://github.com/myTeachingURJC/2019-20-LAB-AO/blob/master/wiki/Examenes/2024-03-20-P2-Robotica/pantallazo.png)  

Bonus

El programa completo debe ocupar menos de 52 instrucciones

NOTA: Define todas las constantes de los servicios del sistema operativo dentro del propio fichero cuenta.s




-------
El código de redundancia cíclica (CRC) es un elemento de control para asegurar que el mensaje transmitido no se ha visto afectado en una comunicación. Para calcularlo hay que **sumar todas las palabras del mensaje** más una **constante de control**.

Escribe un programa en ensamblador del RISC-V, `crc.s`, que calcule el Código de Redundancia Cíclica (CRC) de un mensaje que se encuentra almacenado en **las cuatro primeras palabras del segmento de datos** y que lo guarde en **una variable definida en la quinta posición**.

El contenido del mensaje es el siguiente:
```bash
0xBEBE
0xCAFE 
0x01234567
0x0000FF00
```

La **constante de control** es 0x131

**NOTA**: Envía el fichero `crc.s` con la solución como una entrega del laboratorio

#### BONUS
Conseguirás los bonus si el programa funciona correctamente utilizando **menos de 16 instrucciones**

## Solución al programa

Como siempre ocurre al programar, existen **infinitas soluciones**. Pero en todas ellas se debe **respetar la especificación**

Este es el contenido del fichero **crc.s**:

 ```asm
 	# -- Constante de control
 	.eqv CONTROL 0x131
 
 	.data
 	#-- Mensaje almacenado en memoria (ESPECIFICACION)
 msg:	.word 0xBEBE, 0xCAFE, 0x01234567, 0x0000FF00
 crc:	.word 0  #-- CRC calculado (ESPECIFICACION)
 
 	.text
 	
 	#-- crc = msg[0] + msg[1] + msg[2] + msg[3] + CONTROL
 	#-- x5       x1    x2       x3       x4       
 	
 	#-- x10: Direccion del mensaje
 	la x10, msg
 	
 	#-- Leer el mensaje
 	lw x1,0(x10) #-- Leer Primera palabra
 	lw x2,4(x10) #-- Leer segunda palabra
 	lw x3,8(x10) #-- Leer tercera palabra
 	lw x4,0xC(x10) #-- Leer cuarta palabra
 	
 	#-- Realizar las sumas
 	add x5, x1,x2
 	add x5, x5, x3
 	add x5, x5, x4
 	
 	#-- Sumar la constante de control
 	addi x5,x5,CONTROL
 	
 	#-- Almacenar el crc
 	sw x5, 0x10(x10)
 	
 	#-- Terminar
 	li a7, 10
 	ecall
```

El valor del crc calculado lo podemos comprobar haciendo estos cálculos, por ejemplo usando `python`:

```python
$ ipython3
Python 3.10.12 (main, Nov 20 2023, 15:14:05) [GCC 11.4.0]
Type 'copyright', 'credits' or 'license' for more information
IPython 7.31.1 -- An enhanced Interactive Python. Type '?' for help.

In [1]: crc = 0xBEBE +  0xCAFE + 0x01234567 + 0x0000FF00 + 0x131

In [2]: hex(crc)
Out[2]: '0x125cf54'
```

El valor calculado es `0x125cf54`, que es el mismo que se obtiene con el programa `crc.s`. Por tanto ¡Nuestro programa funciona!

Además este programa tiene **13 instrucciones**. Se cumple el BONUS! (13 < 16)


## Evaluación

La **evaluación** del programa se hace en **dos fases**:

* **Funcionalidad** (2.5 ptos): Se comprueba si el programa funciona, y si cumple con las especificaciones (Nombre del fichero correcto, ensablado sin errores, sin errores en tiempo de ejecución, resultado correcto, variables definidas en sus posiciones de memoria especificadas, etc). Esto se hace mediante un **script de test**, que automatiza el proceso  

* **Código** (2.5 ptos): Se inspecciona visualmente cómo está hecho el código: código limpio, claro, con comentarios, instrucciones correctas, fallos de programación, etc...

### TEST automático

TODO

# Autores

* Juan Ignacio Pérez
* [Juan González-Gómez](https://github.com/Obijuan) (Obijuan)

![](https://raw.githubusercontent.com/myTeachingURJC/2019-20-LAB-AO/master/wiki/Portada/logos-urjc-gsyc-peloto.png)

# Licencia

![](https://github.com/Obijuan/digital-electronics-with-open-FPGAs-tutorial/raw/master/wiki/portada/attribution-share-alike-creative-commons-license.png)

# Enlaces

* [Documentación de la ABI del RISCV](https://github.com/riscv/riscv-elf-psabi-doc/blob/master/riscv-elf.md)
* [Simulador RARS, en github](https://github.com/TheThirdOne/rars)
* [Universidad Rey Juan Carlos de Madrid](https://www.urjc.es/)
* [Escuela Técnica Superior de Ingeniería de Telecomunicaciones (URJC)](https://www.urjc.es/universidad/facultades/escuela-tecnica-superior-de-ingenieria-de-las-telecomunicaciones/content/etsit-escuela-tecnica-superior-de-ingenieria-de-telecomunicacion)