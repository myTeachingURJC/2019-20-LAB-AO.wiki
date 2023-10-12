![](https://github.com/myTeachingURJC/2019-20-LAB-AO/raw/master/wiki/Examenes/2019-12-11-Examen-practicas-ASA2/Portada/Portada.png)

# Examen Parcial 1: 2023-10-09. GISAM

* **Tiempo**: 40 minutos 
* **Descripción**: Examen Parcial 1. Laboratorio. Grado en Ingeniería de Sistemas Audiovisuales y Multimedia
* **Fecha**: 2023/Oct/09
* **Temario**: Sesiones L1-L4
  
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

Escribe un programa en ensamblador del RISC-V, en el fichero **calc.s**, que calcule la siguiente expresión:

```
f = 2a + b -1
```

Donde `a` y `b` son dos variables almacenadas en memoria, consecutivamente. En la primera direccion del segmento de datos se sitúa la variable `a` y a continuación la variable `b`. Deben estar inicializadas con los valores a=10 y b=20

El resultado de la operación se debe guardar en el regitro X10

## BONUS: 
Escribe el resultado en la dirección de memoria 0x1001000C. El programa completo debe tener menos de 11 instrucciones

## Solución al programa

```asm
#-- Calcular la expresion f = 2a + b - 1
#-- a y b son variables en memoria, inicializadas a 10 y 20 (a=10, b=20)
#-- Resultado en x10

	.data
a:	.word 10  #-- Variable a inicializada
b:	.word 20  #-- Variable b inicializada

	.text
	
	#-- Asignacion de registros a variables
	#-- f  = 2a  + b - 1
	#--x10 = 2x5 + x6 -1
	
	#-- Leer las variables de memoria y llevarlas a los registros
	la x11,a  #-- x11: Direccion de la variable a
	lw x5, 0(x11)  #--- x5 = a
	lw x5, 4(x11)  #--- x6 = b
	
	#-- Evaluar la expresion
	#-- En x10 metemos los resultados intermedios
	add x10, x5,x5    #-- x10 = 2a
	add x10, x10, x6  #-- x10 = (2a) + b
	addi x10, x10, -1 #-- x10 = (2a + b) - 1
	
	#-- En x10 tenemos el resultado final (que debe ser 39)
	
	# BONUS:  Escribir resultado en posición de memoria 0x1001000C
	# Programa completo tiene que tener menos de 11 instrucciones
	sw x10, 12(x11)
	
	#-- Terminar
	li a7, 10
	ecall
```

Este programa tiene **10 instrucciones** y al ejecutarlo vemos que en la dirección **0x1001000C** se almacena el valor 39


## Evaluación

La **evaluación** del programa se hace en **dos fases**:

* **Funcionalidad** (2.5 ptos): Se comprueba si el programa funciona, y si **cumple con las especificaciones** (Nombre del fichero correcto, ensablado sin errores, sin errores en tiempo de ejecución, resultado correcto, variables definidas en sus posiciones de memoria especificadas, etc). Esto se hace mediante un **script de test**, que automatiza el proceso  

* **Código** (2.5 ptos): Se inspecciona visualmente cómo está hecho el código: código limpio, claro, con comentarios, instrucciones correctas, fallos de programación, etc...

### TEST automático

El script de test está disponible, por si quieres probarlo con tus programas para practicar

* **Script de Test**: [test.py](https://github.com/myTeachingURJC/2019-20-LAB-AO/blob/master/wiki/Examenes/2023-10-09-P1-GISAM/test.py)  

#### Preparando el entorno

El script de test se debe ejecutan en la terminal de **LINUX**

Sigue lo siguientes pasos:

* Crea un directorio donde se realizarán las pruebas. Por ejemplo **Parcial1**
* Pon en ese directorio el programa realizado: `calc.s`, o puedes bajarte el fichero ya solucionado:  [calc.s](https://github.com/myTeachingURJC/2019-20-LAB-AO/blob/master/wiki/Examenes/2023-10-09-P1-GISAM/calc.s) 
* Crea el directorio Parcial1/TEST y mete los siguientes ficheros
  * `test.py` --> Script de test

La estructura queda así:
```
Parcial1/
├── calc.s
└── TEST
    └── test.py
```

Ejecutamos el script **test.py**:

```bash
obijuan@Hoth:~/Parcial1/TEST
$ python3 test.py
────────────────────────────────────────
ARQUI-BOT
────────────────────────────────────────
> ❌️ RARS no existe
  > Descargando RARS desde la URL: https://github.com/TheThirdOne/rars/releases/download/v1.5/rars1_5.jar
  > OK!

> ✅️ RARS EXISTE
> ✅️ ../calc.s existe
> Probando: ../calc.s
> Ejecutando: java -jar rars1_5.jar x10 nc me ic 10000 dump 0x10010000-0x10010010 HexText data.hex dump .text HexText text.hex ../calc.s
> ✅️ data.hex generado
> ✅️ a: 0xa
> ✅️ b: 0x14
> ✅️ X10: 39
> ✅️ El programa termina llamando a EXIT
> Instrucciones totales: 10
> Ciclos de ejecución: 9
> Comprobando BONUS...
  > ✅️ Resultado guardado en memoria
  > ✅️ Menos de 11 instrucciones
  > 🎖️  BONUS CONSEGUIDO!!!
────────────────────────────────────────

Pulsa ENTER...
```

Primero comprueba si en el directorio está el fichero rars_1.5.jar. Si no es así, se lo baja del repositorio. A continuación analiza el fichero `calc.s` y muestra en la salida los resultados

El script es muy básico, y no detecta toda la casuistica, pero sí permite detectar las **violaciones de las ESPECIFICACIONES**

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