![](https://github.com/myTeachingURJC/2019-20-LAB-AO/raw/master/wiki/Examenes/2019-12-11-Examen-practicas-ASA2/Portada/Portada.png)

# Examen Parcial 2: 2025-11-25. GISAM

* **Tiempo**: 35 minutos 
* **Descripción**: Examen Parcial 2. Laboratorio. Grado en Ingeniería de Sistemas Audiovisuales y Multimedia
* **Fecha**: 2026/Nov/25
* **Temario**: Sesiones L5-L8
  
## Contenido

* [Enunciado](#enunciado)  
  * [Test (5 Ptos)](#test-5-ptos)  
  * [Programa (5 Ptos)](#programa-5-ptos)  
* [Solución al programa](#soluci%C3%B3n-al-programa)  
* [Evaluación](#evaluaci%C3%B3n)  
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

Necesitamos construir un programa en ensamblador del RV32I para convertir una lista de bytes almacenados en memoria a una cadena que represente ese número en hexadecimal. Este programa debe estar en el fichero `bcdtostring.s`. Para realizar las pruebas, se deben situar los siguientes bytes en el inicio del segmento de datos, utilizando esta línea:

```
bcd:	.byte 0, 1, 2, 3, 0xc, 0xa, 0xf, 0xe, 0x10
```

Estos bytes se convertirán a una cadena destino, almacenada a continuación de los bytes originales, utilizando el algoritmo proporcionado

La salida del programa, tras ejecutar el algoritmo, es la siguiente:

![Pantallazo](https://github.com/myTeachingURJC/2019-20-LAB-AO/blob/master/wiki/Examenes/2026-11-25-P2-GISAM/pantallazo.png)

Se debe utilizar este **algoritmo**:

* 1: Leer byte actual (num)
* 2: Si num = 0x10, saltar al punto 11
* 3: Si num <= 9, saltar al punto 6	
* 4: Convertir digito hexadecimal a caracter. num = num + 55	
* 5: Saltar al punto 7
* 6: Convertir digito a caracter. num = num + '0'
* 7: Almacenar num en la cadena destino
* 8: Apuntar al siguiente byte de la lista origen
* 9: Apuntar al siguiente caracter de la cadena destino
* 10: Saltar al punto 1
* 11: Escribir '\n' en la cadena destino
* 12: Imprimir cadena destino
* 13: Terminar
	
Las constantes del sistema operativo tiene que estar en el fichero `services.s`	

#### Bonus: Optimización en tiempo

Obtendrás este bonus si tienes el programa perfecto (Ningún error en la corrección) y tarda como MAXIMO **83 ciclos** en ejecutarse. Puedes comprobar los ciclos en el registro **cycle** de la pestaña **Control and Status** en la parte derecha del RARs


## Solución al programa

* **Fichero**: `bcdtostring.s`

```asm

#-- Conversion de digitos BCD a cadenas

	.include "services.s"

        #-- Tamaño maximo de la cadena
	.eqv MAX 10

	.data
	
	#-- Numeros en memoria
bcd:	.byte 0, 1, 2, 3, 0xc, 0xa, 0xf, 0xe, 0x10
cad:    .space MAX

	.text
	
	#-- t0: Puntero de acceso a los numeros
	la t0, bcd
	
	#-- t1: Puntero a la cadena generada
	la t1, cad
	
	#-- BONUS
	#-- Sacamos los registros constantes fuera del bucle
	#-- para consumir menos registros
	li t3, 0x10
	li t4, 9
	
punto_1:
	#-- 1.  Leer byte actual (num)
	lb t2, 0(t0)
	
	#-- 2. Si el byte es 0x10, saltar al punto 11
	
	beq t2, t3, punto_11
	
	#-- 3. Si num<=9, saltar al punto 6
	ble t2,t4, punto_6
	
	#-- 4. Convertir digito hexadecimal a caracter. num = num + 55
	addi t2, t2, 55
	
	#-- 5. Saltar al punto 7
	j punto_7
	
punto_6:
	#-- 6. Convertir digito a caracter. num = num + '0'
	addi t2, t2, '0'
		
punto_7:
	#-- 7. Almacenar num en la cadena destino
	sb t2, 0(t1)
	
	#-- 8. Apuntar al siguiente numero
	addi t0, t0, 1
	
	#-- 9. Apuntar al siguiente caracter de la cadena destino
	addi t1, t1, 1
	
	#-- 10. Saltar al punto 1
	j punto_1
	
punto_11:
	#-- 11. Escribir '\n' en la cadena destino
	li t3, '\n'
	sb t3, 0(t1)

	#-- 12. Imprimir cadena destino
	la a0, cad
	li a7, PRINT_STRING
	ecall
	
	#-- 13 Terminar
	li a7, EXIT
	ecall
```

* **Fichero**: `services.s`

```asm
    .eqv PRINT_INT    1
    .eqv READ_INT     5
    .eqv PRINT_STRING 4
    .eqv READ_STRING  8
    .eqv PRINT_CHAR   11
    .eqv READ_CHAR    12
    .eqv EXIT         10
```

Este programa tarda **83 ciclos** en ejecutarse, por tanto se comple el BONUS! 🏅

## Evaluación

La **evaluación** del programa se hace en **dos fases**:

* **Funcionalidad** (2.5 ptos): Se comprueba si el programa funciona, y si **cumple con las especificaciones** (Nombre del fichero correcto, ensablado sin errores, sin errores en tiempo de ejecución, resultado correcto, variables definidas en sus posiciones de memoria especificadas, etc). Esto se hace mediante un **script de test**, que automatiza el proceso. Se quitan puntos según los **errores** encontrados:
  * Violación de especificaciones: -0.5
  * Programa no ensambla: -0.5
  * Error en tiempo de ejecución al pasar las pruebas: Runtime error: -0.5
  * Retraso en la entrega: -0.5 
  * No hay segmento de código: -0.5  
  * Variable no contiene el valor correcto: -0.5
  * El programa no termina (-0.5): No se llama al servicio exit del sistema operativo para terminar el programa de forma controlada


* **Código** (2.5 ptos): Se inspecciona visualmente cómo está hecho el código: código limpio, claro, con comentarios, instrucciones correctas, fallos de programación, etc... Se restan puntos por **errores** encontrados en el código:
  * No hay instrucción sw para escribir en variable (-0.5)
  * Registros inicializados con CONSTANTES cuando el enunciado pide leerlos de memoria (variables) (-0.5)
  * Código sin sentido (-0.5): Se ha introducido una instrucción, o directiva, que no tiene relación con el enunciado y no se da una explicación explícita de porqué se ha puesto
  * Comentario contradictorio (-0.5): La instrucción hace una cosa, pero en los comentarios se indica otra distinta
  * Comentarios no coherentes (-0.5): Se indica algo en los comentarios que no tiene nada que ver con el código que se está escribiendo
  * Uso de un registro NO inicializado (-0.5)
  * Violacion de especificaciones (-0.5)
  * Dato inventado (-0.5). El código añade algo, o supone algo que no tiene sentido según lo que dice el enunciado
  * Error en calculos (-0.5)
  * No hay comentarios, o son muy escasos (-0.5)


* **Otras consoderacioens**:
  * Si un mismo error provoca varios fallos, solo descuenta una vez. Por ejemplo, no entregar services.s cuenta como violación de especificaciones, pero no además como "no ensambla".
  * Los programas sin implementar o vacíos puntúan como 0
  * No reservar espacio con .space para la cadena se indica como sugerencia y no resta.


# Autores
* [Ismael Gómez Talal](https://servicios.urjc.es/pdi/ver/ismael.gomez.talal)
* [Juan González-Gómez](https://github.com/Obijuan) (Obijuan)

![](https://raw.githubusercontent.com/myTeachingURJC/2019-20-LAB-AO/master/wiki/Portada/logos-urjc-gsyc-peloto.png)

# Licencia

![](https://github.com/Obijuan/digital-electronics-with-open-FPGAs-tutorial/raw/master/wiki/portada/attribution-share-alike-creative-commons-license.png)

# Enlaces

* [Arquitbot](https://github.com/Obijuan/arquibot)  
* [Documentación de la ABI del RISCV](https://github.com/riscv/riscv-elf-psabi-doc/blob/master/riscv-elf.md)
* [Simulador RARS, en github](https://github.com/TheThirdOne/rars)
* [Universidad Rey Juan Carlos de Madrid](https://www.urjc.es/)
* [Escuela Técnica Superior de Ingeniería de Telecomunicaciones (URJC)](https://www.urjc.es/universidad/facultades/escuela-tecnica-superior-de-ingenieria-de-las-telecomunicaciones/content/etsit-escuela-tecnica-superior-de-ingenieria-de-telecomunicacion)