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
  * [Salto hacia adelante](#salto-hacia-adelante)
  * [Instrucción b](#instrucci%C3%B3n-b)  
  * [Juego de instrucciones comprimido](#juego-de-instrucciones-comprimido)  
  * [Salto hacia atrás](#salto-hacia-atr%C3%A1s)  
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

### Instrucción b

La **instrucción b** es en realidad una **pseudoinstrucción**, que en el ejemplo 1 se traduce a la siguiente **instrucción básica**:

```asm
jal x0, 0x08
```
Si activamos la **tabla de símbolos** en el ejemplo anterior, comprobamos que la etiqueta **salta** contiene la dirección **0x00400020**

![](https://github.com/myTeachingURJC/2018-19-LAB-AO/raw/master/wiki/L06/branch-02.png)

El **funcionamiento** de la **instrucción b** se muestra en este dibujo, donde se ha representado el **mapa de memoria** correspondiente al programa anterior (ejemplo 1)

![](https://github.com/myTeachingURJC/2018-19-LAB-AO/raw/master/wiki/L06/branch-03.png)

El microprocesador ejecuta las instrucciones desde arriba hasta abajo, comenzando en la dirección **0x00400000**. Al llegar a la dirección **0x00400010** ejecuta el **salto**, por lo que continúa con la ejecución de la instrucción que está en la dirección **0x00400020** (que se corresponde con la etiqueta salta)

Las instrucciones de salto realizan un **salto relativo**, en el que tienen un campo **offset** que indica **cuánto** moverse **hacia adelante**, o **hacia atras** (offset negativo). En el ejemplo 1, el procesador **ha saltado 4 instrucciones** hacia adelante. Como cada instrucción es una **palabra**, se ha hecho un salto hacia adelante de **4 palabras**. Sin embargo, en la **instrucción jal** (que es la que hace realmente el salto), se ha utilizado el offset con valor 0x08. En realidad, la cuenta del offset en el RISC-V se hace en medias-palabras (16 bits). De esta forma, el salto de **4 palabras hacia adelante**, es el mismo que un **salto de 8 medias-palabras**

### Juego de instrucciones comprimido

La razón por la que el **offset** de los saltos se mide en **medias palabras** es porque el RISC-V tiene una **extensión**, conocida como **RV32C**, que implementa un **juego de instrucciones comprimido**. Algunas instrucciones comunes se codifican de forma que ocupen **16 bits**, en vez de 32. De esta forma, se pueden **comprimir** dos instrucciones en lo que antes ocupaba una, con lo que se consiguen ahorros de hasta un 25% en el tamaño de los programas. Puedes encontrar **más información** en este documento: [riscv-compressed-spec-v1.7.pdf](https://riscv.org/wp-content/uploads/2015/05/riscv-compressed-spec-v1.7.pdf)

En esta asignatura **NO veremos** las instrucciones comprimidas

### Salto hacia atrás

También se pueden realizar **saltos hacia atrás**, retrocediendo hacia direcciones más bajas de memoria, como se muestra en este **ejemplo**. El programa principal inicializa los registro **t0** y **t1** con los valores **0** y **2** respectivamente. Incrementa t0 en uno, t1 en dos y **salta** dos instrucciones **hacia atrás** para repetir el proceso.  El ciclo se repite indefinidamente hasta que paramos el simulador o apagamos el microprocesador real. Se denomina **bucle infinito** (y es algo que se debe evitar. El control siempre hay que devolvérselo al sistema operativo)

```asm
#-- Ejemplo de salto incondicional
#-- hacia atras	
	.text
	
	#-- Inicializar t0 a 0
	li t0, 0
	
	#-- Inicializar t1 a 2
	li t1, 2
	
bucle:
	#-- Incrementar t0 en 1
	addi t0, t0, 1
	
	#-- Incrementar t1 en 2 unidades
	addi t1, t1, 2
	
	#-- Repetir el bucle (infinitas veces)
	#-- Salto hacia atras
	b bucle
	
	#-- Como es un bucle infinito
	#-- El codigo que hay aqui nunca se ejecuta
```

En esta **animación** se muestra el programa en funcionamiento. El micro ejecuta las instrucciones, una detrás de otra. Al llegar a la última **retrocede 2 instrucciones**, y continua ejecutando

![](https://github.com/myTeachingURJC/2018-19-LAB-AO/raw/master/wiki/L06/branch-04.gif)

En la **tabla de simbolos podemos** ver la dirección asignada a la **etiqueta bucle**: 0x00400008

![](https://github.com/myTeachingURJC/2018-19-LAB-AO/raw/master/wiki/L06/branch-05.png)

Si observamos la **instrucción de salto** que se ha generado, es:

```asm
jal x0, 0xfffffffc
```

El offset se interpreta como un **número con signo**. Como el salto es **hacia atrás**, esto se interpreta como **negativo** (la dirección de memoria se decrementa). El salto es ahora **2 instrucciones** hacia atrás

![](https://github.com/myTeachingURJC/2018-19-LAB-AO/raw/master/wiki/L06/branch-06.png)

Como el offset se especifica en **medias palabras**, se está realizando un **salto de 4 medias palabras hacia atrás**. Es decir, el **offset es de -4**. Que puesto en complemento a dos de 32 bits es el número **0xFFFFFFFC**

Los **offsets** de las instrucciones de salto los podemos convertir fácilmente de hexadecimal a decimal con signo con la opción **hexadecimal Values** 

![](https://github.com/myTeachingURJC/2019-20-LAB-AO/raw/master/wiki/L07/b-atras-1.png)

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