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

Implementar la función **abs(n)** en ensamblador de un **RV32I**. Esta función calcula el valor absoluto de un número entero. Tiene un argumento de entrada: el número entero y uno de salida: su valor absoluto. Como el procesador es un RV32I, **NO podemos usar la instrucción de multiplicación**

Para probar la función utilizamos un **programa principal** que pide al usuario un número entero, llama a *abs()* con este número para obtener su valor absoluto, lo imprime en la consola y repite el proceso. Cuando el usuario introduce el **número 0** el programa principal termina

En esta **animación** se muestra el proceso:  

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

Tanto el programa principal como la función *linea()* funcionan correctamente. Sin embargo, la función *triangulo()* necesita que la modifiquemos para que funcione correctamente

La salida del programa principal, con la función *triangulo()* correcta, es la mostrada en esta figura:

![](https://github.com/myTeachingURJC/2019-20-LAB-AO/blob/master/wiki/Examenes/2023-12-20-P3-GISAM/prog2.png)


Se pide:

* (4 ptos) **Modifica** la función triangulo para que el programa principal funcione correctamente. Sólo puedes añadir código en las zonas indicadas en los comentarios. No puedes modifcar el CÓDIGO ORIGINAL


## Solución al programa

Como siempre ocurre al programar, existen **infinitas soluciones**. Pero en todas ellas se debe **respetar la especificación**

### Ejercicio 1 (6 puntos)

Este es el contenido del fichero **abs.s**:

```asm
#---------------------------------------
#-- Funcion abs(n)
#-- Devolver el valor absoluto de n
#--
#-- ENTRADA:
#--   a0: (n): Numero entero (positivo o negativo)
#-- SALIDA:
#--   a0: abs(n): Valor absoluto de n
#--------------------------------------------------

	.globl abs

	.text
abs:

	#-- Si el numero es mayor que cero, hemos terminado
	bgt a0, zero, fin
	
	#-- En el resto de casos hay que cambiar el signo de a0
	#-- a0 = 0 - a0
	sub a0, zero, a0
	
fin:
	ret
```

* Este es el fichero **1_main.s**:

```asm
#--------------------------------------
#-- Programa principal
#--
#-- Comprobar el funcionamiento de la  
#-- funcion abs(n)
#----------------------------------------

	#-- Servicios del sistema operativo
	.eqv PRINT_STRING 4
	.eqv READ_INT  5
	.eqv PRINT_INT 1
	.eqv EXIT 10

	.data
msg1:	.string "\nIntroduce numero: "
msg2:   .string "Valor absoluto: "


	.text

bucle:
	#-- Imprimir mensaje
	la a0, msg1
	li a7, PRINT_STRING
	ecall
	
	#-- Pedir entero al usuario
	li a7, READ_INT
	ecall
	
	#-- Si el numero introducido es 0 terminamos
	beq a0, zero, fin
	
	#-- Calcular valor absoluto
	jal abs
	
	#-- a0 contiene el valor absoluto
	mv t0, a0
	
	#-- Imprimir mensaje 2
	la a0, msg2
	li a7, PRINT_STRING
	ecall
	
	#-- Imprimir el valor absoluto
	mv a0,t0
	li a7, PRINT_INT
	ecall
	
	#-- Repetir
	b bucle
	
fin:	
	#-- Terminar
	li a7, EXIT
	ecall
```

### Ejercicio 2 (4 puntos)

* Este es el fichero `triangulo.s` solución:

```asm
#-----------------------------------------------------------
#-- triangulo: Dibujar un triangulo de 4 lineas
#--
#-- ENTRADAS:
#--   Ninguna
#-- SALIDA:
#--   Ninguna
#----------------------------------------------------------

	.globl triangulo
	
	#-- Lineas del triangulo
	.eqv MAX 4
	
	.text
	
triangulo:

	#-- Añade aquí lo que consideres necesario
	

	#-- Reservar espacio para la pila
	addi sp,sp,-16
	
	#-- Guardar la direccion de retorno
	sw ra, 12(sp)
	
	#-- Guardar el registro s0 en la pila para
	#-- respetar el convenio de uso de registros
	sw s0, 0(sp)
	
	#---------------------------------------
	#-- CODIGO ORIGINAL: NO CAMBIAR NADA
	#--------------------------------------

	#-- Inicializar contador de lineas
	li s0,1
	
bucle:	
	#-- Dibujar linea de s0 caracteres
	mv a0,s0
	jal linea
	
	#-- Incrementar contador de linea (y numero de caracteres)
	addi s0,s0,1
	
	#-- Si hemos completado la cantidad de lineas: terminar
	li t0,MAX
	ble s0,t0,bucle
	
	#-- Fin.... Hemos terminado

	#--------------------------
	#--  FIN DEL CODIGO ORIGINAL
	#-------------------------
	
	
	#-- Añade aqui lo que consideres necesario
	
	#-- Recuperar s0
	lw s0, 0(sp)
	
	#-- Recuperar la direccion de retorno
	lw ra, 12(sp)
	
	#-- Liberar la pila
	addi sp,sp,16

	ret
```

Como se trata de una **función intermedia**, es necesario crear la **pila** para **guardar la dirección de retorno** (ra). Si no se guarda la dirección y se recupera antes de terminar, el programa se queda en un bucle infinito

Además, para cumplir con el **convenio de uso de registros**, hay que **almacenar el registro estático s0 en la pila**, y recuperarlo al salir (ya que en el código se usa este registro, y ese código no lo podemos modificar según las especificaciones)

## Evaluación

La **evaluación** de cada apartado se hace en **dos fases**. Sea P la puntuación asignada a ese apartado:

* **Funcionalidad** (P/2 ptos): Se comprueba si el programa funciona, y si cumple con las especificaciones (Nombre del fichero correcto, ensablado sin errores, sin errores en tiempo de ejecución, resultado correcto, variables definidas en sus posiciones de memoria especificadas, etc). Esto se hace mediante un **script de test**, que automatiza el proceso  

* **Código** (P/2 ptos): Se inspecciona visualmente cómo está hecho el código: código limpio, claro, con comentarios, instrucciones correctas, fallos de programación, etc...

### TEST automático

La **comprobación de las especificaciones** se hace mediante **programas de test independientes**. Cada apartado se prueba de forma independiente. Si por ejemplo en un apartado me piden que implemente una función, esta se prueba contra un programa principal de prueba (NO el proporcionado por el estudiante). Y al revés, si se pide un programa principal, se prueba contra las funciones correctas (no las proporcionadas por el estudiante). Esto permite determiar si **la interfaz implementada es al correcta**, así como si **se ha violado algún convenio**

Los scripts de test están disponible, por si quieres probarlos con tus programas para practicar

* **Test para Programa 1**: [TEST1.zip](https://github.com/myTeachingURJC/2019-20-LAB-AO/raw/master/wiki/Examenes/2023-12-20-P3-GISAM/TEST1.zip)  
* **Test para Programa 2**: [TEST2.zip](https://github.com/myTeachingURJC/2019-20-LAB-AO/raw/master/wiki/Examenes/2023-12-20-P3-GISAM/TEST2.zip)  

#### Preparando el entorno

Los scripts de test se debe ejecutan en la terminal de **LINUX**

Sigue lo siguientes pasos:

* Crea un directorio donde se realizarán las pruebas. Por ejemplo **Parcial3**
* Pon en ese directorio los ficheros pedidos en el enunciado: `abs.s`, `1_main.s` y `triangulo.s`, o puedes bajarte los ficheros solucion:  [abs.s](https://github.com/myTeachingURJC/2019-20-LAB-AO/blob/master/wiki/Examenes/2023-12-20-P3-GISAM/abs.s), [1_main.s](https://github.com/myTeachingURJC/2019-20-LAB-AO/blob/master/wiki/Examenes/2023-12-20-P3-GISAM/1_main.s) y [triangulo.s](https://github.com/myTeachingURJC/2019-20-LAB-AO/blob/master/wiki/Examenes/2023-12-20-P3-GISAM/triangulo.s)
* Descarga los ficheros con los escript de tests: [TEST1.zip](https://github.com/myTeachingURJC/2019-20-LAB-AO/raw/master/wiki/Examenes/2023-12-20-P3-GISAM/TEST1.zip)  y  [TEST2.zip](https://github.com/myTeachingURJC/2019-20-LAB-AO/raw/master/wiki/Examenes/2023-12-20-P3-GISAM/TEST2.zip)  
* Cópialos en el directorio `Parcial3`
* Descomprímelos

La estructura queda así:
```
$ tree
Parcial3
├── 1_main.s
├── abs.s
├── TEST1
│   ├── abs_SOL.s
│   ├── abs_TB.s
│   ├── input.txt
│   ├── servicios.s
│   ├── system.h
│   ├── test-1-a.py
│   ├── test-1-b.py
│   ├── test-1-c.py
│   └── test.h
├── TEST2
│   ├── 2_main.s
│   ├── linea.s
│   ├── servicios.s
│   ├── so.s
│   ├── system.h
│   ├── test-2-a.py
│   ├── test-2-b.py
│   ├── test.h
│   └── triangulo_TB.s
└── triangulo.s
```

Ejecutamos el script c**test.py**:

```bash
obijuan@Hoth:~/Parcial2/TEST
$ ./test.py 
────────────────────────────────────────
ARQUI-BOTor
────────────────────────────────────────
> ❌️ RARS no existe
  > Descargando RARS desde la URL: https://github.com/TheThirdOne/rars/releases/download/v1.5/rars1_5.jar
  > OK!

> ✅️ RARS EXISTE
> ✅️ ../random.s existe
> ✅️ ../so.s existe
> Probando: ../random.s
> Ejecutando: java -jar rars1_5.jar nc me ic 10000 dump 0x10010000-0x10010010 HexText data.hex dump .text HexText text.hex ../random.s
> ✅️ data.hex generado
> ✅️ 4 lineas de salida
> ✅️ Mensaje para usuario ok
> Numeros aleatorios:
  🔹️297187962 
  🔹️-575808710 
  🔹️-2010833053 
  🔹️-1829866429 
> ✅️ El programa termina llamando a EXIT
> Instrucciones totales: 23
> Ciclos de ejecución: 56
> Comprobando BONUS...
  > ✅️ Entrada de usuario guardada en memoria
  > ✅️ Menos de 24 instrucciones
  > 🎖️  BONUS CONSEGUIDO!!!

SALIDA programa:
 Cantidad de numeros aleatorios: 297187962
-575808710
-2010833053
-1829866429

Pulsa ENTER...
```

Primero comprueba si en el directorio está el fichero rars_1.5.jar. Si no es así, se lo baja del repositorio. A continuación analiza el fichero `random.s` y muestra en la salida los resultados

El script es muy básico, y no detecta toda la casuistica, pero sí permite detectar las **violaciones de las ESPECIFICACIONES**


---------
TODO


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