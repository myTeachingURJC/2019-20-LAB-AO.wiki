![](https://github.com/myTeachingURJC/2019-20-LAB-AO/raw/master/wiki/Examenes/2019-12-11-Examen-practicas-ASA2/Portada/Portada.png)

# Examen Parcial 1: 2025-10-10. Teleco

* **Tiempo**: 50 minutos 
* **Descripción**: Examen Parcial 1. Laboratorio. Grados de Telecomunicaciones
* **Fecha**: 2025/Oct/10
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

Escribe un programa en ensamblador del RISC-V, en el fichero **calculo.s**, que calcule la siguiente expresión:

```
f = 2a + b - 4
```

Donde `a`, `b` y `f` son **VARIABLES** situadas en memoria, en ese orden: Primero `a`, luego `b` y la última `f`. Inicialmente `a`=10 y `b`=20. El programa debe leer estas variables, calcular la expresión y almacenar el resultado en la variable `f` en memoria


## BONUS

Conseguirás este bonus si has obtenido la máxima puntuación (programa perfecto) y si tu programa tiene 10 instrucciones o menos


## Solución al programa

* **FICHERO**: calculo.s  (ESPECIFICACIONES)

```asm
# -- Calcular la expresion: f=2a + b -4
# -- Evaluarla para los valores a=10, b=20

	.data
a:	.word 10   #-- Variable a: primera posicion (ESPECIFICACION)
	.word 20   #-- Variable b: segunda posicion (ESPECIFICACION)
	.word 0    #-- Variable c: tercera posicion (ESPECIFICACION)
	
	.text
	
	#-- f   = 2a  +  b - 4
	#-- x10 = 2x5 + x6 - 4
	
	#------- Lectura de la variable a
	#-- x5 = a
	#-- Obtener la direccion de a
	la x1, a
	
	#-- Leer a
	lw x5, 0(x1)
	
	#------- Lectura de la variable b
	#-- x6 = b
	lw x6, 4(x1)
	
	#-- Evaluacion de la funcion
	#-- x10 = 2x5 (f=2a)
	add x10, x5, x5
	
	#-- f = (2a) + b
	add x10, x10, x6
	
	#-- f = (2a + b) - 4
	addi x10, x10, -4
	
	#--- Almacenamiento de la variable f en memoria
	sw x10, 8(x1)
	
	#-- Terminar
	li a7, 10
	ecall	
```
Este programa tiene **10 instrucciones**. ¡Cumple el Bonus! 🏅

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

### TEST automático

Para comprobar la funcionalidad se utiliza la herramienta [Arquibot](https://github.com/Obijuan/arquibot), que son un conjunto de programas **python** que ejecutan el simulador RARS en línea de comando y comprueban el funcionamiento correcto del programa en ensamblador entregado por el estudiantado

Para comprobar tu solución sigue estas instrucciones:

1. **Descarga** este fichero: [arquibot-0.1.zip](https://github.com/Obijuan/arquibot/releases/download/v0.1/arquibot-0.1.zip)  
2. Crea un directorio donde se realizarán las pruebas. Por ejemplo Parcial1
3. Pon en ese directorio el programa realizado: `calculo.s`, o puedes bajarte el fichero ya solucionado:  [calculo.s](https://github.com/myTeachingURJC/2019-20-LAB-AO/raw/refs/heads/master/wiki/Examenes/2025-10-10-P1-Teleco/calculo.s)  
4. Descomprime en ese directorio el fichero arquibot-01.zip

La estructura queda así:
```
.
└── Parcial1
    ├── arquibot-0.1
    │   ├── 2025-10-10-P1-run.py
    │   └── arquibot
    │       ├── ansi.py
    │       ├── rars.py
    │       └── util.py
    └── calculo.s
```

Ejecutamos el script **2025-10-10-P1-run.py**:

```bash
obijuan@JANEL:~/tmp/Parcial1/arquibot-0.1$ ./2025-10-10-P1-run.py 
────────────────────────────────────────
ARQUI-BOT
────────────────────────────────────────
> ❌️ RARS no existe
  > Descargando RARS
  > OK! 

> ✅️ RARS EXISTE
> ✅️ ../calculo.s existe
> Probando: ../calculo.s
> Ejecutando: java -jar rars1_6.jar x0 x1 x2 x3 x4 x5 x6 x7 x8 x9 x10 x11 x12 x13 x14 x15 x16 x17 x18 x19 x20 x21 x22 x23 x24 x25 x26 x27 x28 x29 x30 x31 nc me ic 10000 dump 0x10010000-0x10010010 HexText data.hex dump .text HexText text.hex ../calculo.s
> ✅️ data.hex generado
> ✅️ text.hex generado
> ✅️ El programa termina llamando a EXIT
> ✅️ a: 0xa
> ✅️ b: 0x14
> ✅️ f: 0x24
> Instrucciones totales: 10
> Ciclos de ejecución: 9
> Comprobando BONUS...
  > ✅️ Máximo de 10 instrucciones
  > 🎖️  BONUS CONSEGUIDO!!!
────────────────────────────────────────

Pulsa ENTER...
```

Primero comprueba si en el directorio está el fichero rars_1.6.jar. Si no es así, el script de test se lo baja del repositorio. A continuación analiza el fichero `calculo.s` y muestra en la salida los resultados

El script es muy básico, y no detecta toda la casuistica, pero sí permite detectar las **violaciones de las ESPECIFICACIONES**


# Autores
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