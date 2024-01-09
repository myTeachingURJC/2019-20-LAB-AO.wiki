![](https://github.com/myTeachingURJC/2019-20-LAB-AO/raw/master/wiki/Examenes/2019-12-11-Examen-practicas-ASA2/Portada/Portada.png)

# Examen Parcial 3: 2023-12-20. Ingeniería en Sistemas Audiovisuales y Multimedia

* **Tiempo**: 1 hora 
* **Descripción**: Examen Parcial 3. Laboratorio. Grado de Ingeniería en Robótica Software
* **Fecha**: 2023/Diciembre/20
* **Temario**: Sesiones L9 y L10
  
## Contenido

* [Enunciado](#enunciado)   
  * [Programa (10 Ptos)](#programa-10-ptos)  
* [Solución al programa](#soluci%C3%B3n-al-programa)  
* [Evaluación](#evaluaci%C3%B3n)  
  * [Test automático](#test-autom%C3%A1tico)  
* [Autores](#autores)
* [Licencia](#licencia)
* [Enlaces](#enlaces)

## Enunciado

El examen se ha realizado a través de Aula virtual. Tiene sólo una parte: un **programa**
* Descargar las plantillas: [Plantillas.zip](https://github.com/myTeachingURJC/2019-20-LAB-AO/blob/master/wiki/Examenes/2023-12-20-P3-GISAM/Plantillas.zip)  

### Programa (10 ptos)

* Ficheros a entregar:
  * Del ejercicio 1:
    - **abs.s**
    - **1_main.s**
  * Del ejercicio 2:
    - **triangulo.s**

#### Ejercicio 1 (6 ptos)

Implementar la función **abs(n)** en ensamblador de un RV32I. Esta función calcula el valor absoluto de un número entero. Tiene un argumento de entrada: el número entero y uno de salida: su valor absoluto. Como el procesador es un RV32I, NO podemos usar la instrucción de multiplicación

Para probar la función utilizamos un programa principal que pide al usuario un número entero, llama a abs() con este número para obtener su valor absoluto, lo imprime en la consola y repite el proceso. Cuando el usuario introduce el número 0 el programa principal termina

En esta animación se muestra el proceso:  

![](https://github.com/myTeachingURJC/2019-20-LAB-AO/blob/master/wiki/Examenes/2023-12-20-P3-GISAM/prog1-anim.gif)


Se pide:

**a)** (3 ptos) Implementar la **función** *abs(n)* en el fichero `abs.s`

**b)** (3 ptos) Implementar el **programa principal** en el fichero `1_main.s`. Todas las constantes necesarias para acceder 
a los servicios del sistema operativo deben estar definidas dentro de este fichero


#### Ejercicio 2 (4 ptos)

Nuestro jefe de proyecto nos ha proporcionado dos funciones y un programa principal, situados en ficheros separados:

* Función linea(n): Dibujar una linea de n asteriscos. Situado en el fichero `linea.s`
* Función triangulo(): Dibujar un triángulo de 5 líneas de altura. Situado en el fichero `triangulo.s`
* Programa principal: Dibuja dos triangulos. Situado en el fichero `2_main.s`

Tanto el programa principal como la función linea() funcionan correctamente. Sin embargo, la función triangulo() necesita que la modifiquemos para que funcione correctamente

La salida del programa principal, con la función triangulo() correcta, es la mostrada en esta figura:

![](https://github.com/myTeachingURJC/2019-20-LAB-AO/blob/master/wiki/Examenes/2023-12-20-P3-GISAM/prog2.png)


Se pide:

* (4 ptos) Modifica la función triangulo para que el programa principal funcione correctamente. Sólo puedes añadir código en las zonas indicadas en los comentarios. No puedes modifcar el CÓDIGO ORIGINAL





------
* [Enunciado en PDF](https://github.com/myTeachingURJC/2019-20-LAB-AO/raw/master/wiki/Examenes/2022-12-21-P3-GISAM/Enunciado-programa.pdf)

Escribe un programa en ensamblador para un Riscv **RV32I**:

**a)** (5 ptos) Implementar la función **doble(n)**, que toma el valor entero **n** y devuelve el doble. Esta función tiene un parámetro de entrada (n) y un valor de retorno (el valor doble). Por ejemplo, la llamada a la función doble(8) nos devolverá el valor 16. Recuerda que el RV32I **NO** tiene la instrucción de multiplicación (por lo que no la puedes usar). Esta función debe estar implementada en el fichero **doble.s**

**b)** (5 ptos)  Implementa un programa principal en el fichero **main.s**. Este programa deberá pedir un número entero al usuario y mostrará en pantalla su valor doble, **siguiendo el formato** indicado en este pantallazo de ejemplo

![](https://github.com/myTeachingURJC/2019-20-LAB-AO/raw/master/wiki/Examenes/2022-12-21-P3-GISAM/problema-01.png)

**NOTA**: Todas las constantes necesarias para los servicios del sistema operativo deberán estar en el fichero **so.s**

**NOTA**: Ficheros a entregar:
* so.s
* doble.s
* main.s

## Solución al programa

Como siempre ocurre al programar, existen **infinitas soluciones**. Pero en todas ellas se debe **respetar la especificación**

Este es el contenido del fichero **doble.s**:

```asm
#----------------------------------------------------------------
#-- Funcion doble(n): Calcula el doble del numero recibido
#-------------------------------
#-- ENTRADAS:
#--    * a0:  Numero a doblar
#-- SALIDAS:
#--    * a0: Numero doble (2 * a0)
#----------------------------------------------------------------

	.globl doble
	
	.text

doble:

	#-- Es una función hoja, por lo que no hay que guardar la direccion
	#-- de retorno en la pila
	add a0, a0, a0

	ret
```

* Este es el fichero **main.s**:

```asm
#----------------------------------
#-- Programa principal:
#----------------------------------

	.include "so.s"

	.data

	#-- Mensajes indicados en la ESPECIFICACION
msg1: 	.string "Introduzca un numero entero: "
msg2:   .string "El doble de "
msg3:   .string " es "

	.text
	
	#------ Pedir un numero al usuario
	#-- Imprmir los mensajes pedidos (ESPECIFICACION) 
	la a0, msg1
	li a7, PRINT_STRING
	ecall
	
	#-- Lectura del numero entero (n)
	li a7, READ_INT
	ecall
	
	#-- a0 contiene el numero introducido por el usuario
	#-- Lo guardamos en s0 para no perderlo
	mv s0, a0
	
	#-- Calcular el doble del numero
	jal doble
	
	#-- a0 contiene el doble
	mv s1, a0  #-- Guardar el doble en s1
	
	#-- Imprimir el resultado:
	la a0, msg2
	li a7, PRINT_STRING
	ecall
	
	#-- Imprimir el numero original
	mv a0, s0
	li a7, PRINT_INT
	ecall
	
	#-- Imprimir el mensaje 3
	la a0, msg3
	li a7, PRINT_STRING
	ecall
	
	#-- Imprimir el resultado
	mv a0, s1
	li a7, PRINT_INT
	ecall
	
	
	#-- Terminar
	li a7, EXIT
	ecall 
```

Todas las constantes utilizadas se deben meter en el **fichero so.s** (ESPECIFICACIONES):

```asm
#-- Código de los servicios del sistema operativo
#-- Incluir estos archivos en tus programas
#-- para acceder a ellos fácilmente, y hacerlos más
#-- legibles

	
	
	.eqv PRINT_STRING 4
	.eqv READ_STRING  8
	.eqv READ_INT     5
	.eqv PRINT_INT    1
	.eqv PRINT_CHAR   11
	.eqv READ_CHAR    12
	.eqv EXIT         10
```


## Evaluación

La **evaluación** de cada apartado se hace en **dos fases**:

* **Funcionalidad** (2.5 ptos): Se comprueba si el programa funciona, y si cumple con las especificaciones (Nombre del fichero correcto, ensablado sin errores, sin errores en tiempo de ejecución, resultado correcto, variables definidas en sus posiciones de memoria especificadas, etc). Esto se hace mediante un **script de test**, que automatiza el proceso  

* **Código** (2.5 ptos): Se inspecciona visualmente cómo está hecho el código: código limpio, claro, con comentarios, instrucciones correctas, fallos de programación, etc...

### TEST automático

La **comprobación de las especificaciones** se hace mediante **programas de test independientes**. Cada apartado se prueba de forma independiente. Si por ejemplo en un apartado me piden que implemente una función, esta se prueba contra un programa principal de prueba (NO el proporcionado por el estudiante). Y al revés, si se pide un programa principal, se prueba contra las funciones correctas (no las proporcionadas por el estudiante). Esto permite determiar si **la interfaz implementada es al correcta**, así como si **se ha violado algún convenio**

Para ejecutar los scripts de prueba se debe **descomprimir** el fichero **test1.zip** en el **directorio donde están nuestros programas**. La estrucutra de directorios será la siguiente:

```
Mis programas.s
└── TEST1
   ├── doble_TB.s
   ├── get_rars.sh
   ├── main_TB.s
   ├── msg.txt
   ├── servicios.s
   ├── system.h
   ├── TEST-a.sh   --> Script de prueba del apartado a
   ├── TEST-b-1.sh --> Script de prueba del apartado b
   ├── TEST-b-2.sh --> Prueba del programa del estudiante
   └── test.h
```

En el mismo directorio de TEST1 necesitas tener el RARs. Si ya lo tienes descargado copialo a **TEST1**. Si no lo tienes, ejecuta el script de descarga (get_rars.sh). Estos son los ficheros de la carpeta Test:

```bash
obijuan@Hoth:~/Test$ ls
calc.s  get_rars.sh  TEST-01.sh
```

Ejecutamos el script **get_rars**.sh:

```bash
obijuan@Hoth:~/Examen/Programa-1/TEST1
$ bash get_rars.sh

--2023-01-19 12:07:51--  https://github.com/TheThirdOne/rars/releases/download/v1.5/rars1_5.jar
Resolving github.com (github.com)... 140.82.121.4
Connecting to github.com (github.com)|140.82.121.4|:443... connected.
HTTP request sent, awaiting response... 302 Found
Location: [...]
[...]
HTTP request sent, awaiting response... 200 OK
Length: 1843878 (1,8M) [application/octet-stream]
Saving to: ‘rars1_5.jar’

rars1_5.jar         100%[===================>]   1,76M  8,91MB/s    in 0,2s    

2023-01-19 12:07:52 (8,91 MB/s) - ‘rars1_5.jar’ saved [1843878/1843878]
```

####  Ficheros a descargar:
* [test1.zip](https://github.com/myTeachingURJC/2019-20-LAB-AO/raw/master/wiki/Examenes/2022-12-21-P3-GISAM/test1.zip)

#### Ejemplo

Por ejemplo, supongamos que tenemos los ficheros el programa 1 en la carpeta `programa-1`. Para comprobar el apartado a ejecutamos este comando:

```bash
obijuan@Hoth:~/Examen/Programa-1/TEST1$ bash TEST-a.sh
```

La salida que aparecerá en la pantalla, si el fichero del apartado a es correcto, será similar a esta:

```bash
-----Ejecutando TEST-a-1-----
> ✅️ rars1_5.jar existe
> ✅️ doble.s existe

> ➡️  PROBANDO: doble.s
java -jar rars1_5.jar nc me ic 10000 main_TB.s ../doble.s

> COMPROBANDO VALORES recibidos
> ✅️ doble(8)=16. OK!
> ✅️ Convenio OK!
> ✅️ doble(1)=2. OK!
> ✅️ Convenio OK!
> ✅️ doble(16)=32. OK!
> ✅️ Convenio OK!

> Salida en consola: 
16
Convenio OK!!
2
Convenio OK!!
32
Convenio OK!!
> Ciclos de ejecución: 296
> ✅️ El programa termina llamando a EXIT

------FIN-------

```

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