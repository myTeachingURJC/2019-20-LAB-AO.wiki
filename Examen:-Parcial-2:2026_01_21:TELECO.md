![](https://github.com/myTeachingURJC/2019-20-LAB-AO/raw/master/wiki/Examenes/2019-12-11-Examen-practicas-ASA2/Portada/Portada.png)

# Examen Parcial 3: 2026-01-21. Teleco

* **Tiempo**: 1 hora
* **Descripción**: Examen Parcial 3. Laboratorio. Grados de Telecomunicaciones
* **Fecha**: 2026/Enero/21
* **Temario**: Sesiones L9,L10,L11
  
## Contenido

* [Enunciado](#enunciado)  
  * [Programa (5 Ptos)](#programa-5-ptos)  
* [Solución al programa](#soluci%C3%B3n-al-programa)  
* [Evaluación](#evaluaci%C3%B3n)  
  * [Errata en el enunciado](#errata-en-el-enunciado)  
  * [Test automático](#test-autom%C3%A1tico)  
* [Autores](#autores)
* [Licencia](#licencia)
* [Enlaces](#enlaces)

## Enunciado

El examen se ha realizado a través de Aula virtual

### Programa (10 ptos)

#### Especificaciones

Implementar las 2 siguientes funciones y el programa principal en ensamblador de un RV32I

* Función **cadbin(cad, n)**: Convertir el número entero **n** a binario. El parámetro cad contiene la dirección de la cadena donde depositar el número binario calculado. Por ejemplo, la llamada a cadbin(cad, 255) deposita en la direccion indicada en cad los siguientes caracteres: "11111111". La llamada a cadbin(cad, 2) obtiene la cadena "00000010"

  Esta función se debe implementar siguiendo **al pie de la letra** este algoritmo:
	
  * Paso 1: Inicializar el contador de digitos: cont=8
  * Paso 2: Si cont es 0, saltar al paso 12 (fin) 
  * Paso 3: Si n >= 128 salta al paso 6
  * Paso 4: Almacenar el caracter '0' en la posicion actual de la cadena
  * Paso 5: Saltar al paso 8
  * Paso_6: Almacenar el caracter '1' en la posicion actual de la cadena (cad)
  * Paso_7: n = n - 128
  * Paso 8: Apuntar al siguiente caracter de la cadena (cad = cad + 1)
  * Paso 9: n = n + n
  * Paso 10: cont = cont - 1
  * Paso 11: Saltar al paso 2
  * Paso 12: Fin


* Función **print_bin(n)**: Imprimir en la consola un número binario de 8 dígitos. Esta función recibe como parámetro el número n y lo imprime en la consola en binario, colocando delante el prefijo "0b". La implementación de la función se debe hacer siguiendo este pseudo-codigo:

  * Reserva en el segmento de datos una cadena (cad) con espacio para 10 caracteres
  * Imprimir el prefijo "0b"
  * Llamar a cadbin(cad, n) para obtener la cadena con el numero n convertido a binario
  * Imprimir la cadena cad llamando al servicio PRINT_STRING del sistema operativo
  * Retornar

* **Programa principal**. Debe imprimir los números binarios del 0 al 15, uno por línea, utilizando un bucle. En cada pasada del bucle debe llamar a la función print_bin() para imprimir el número correspondiente en binario. La implementación se debe realizar siguiente este pseudo-codigo:

1. Inicializar contador a 0. cont = 0
2. Cuando cont es 16, terminar
3. Llamar a la funcion print_bin(cont), para imprimir en binario el valor actual del contador
4. Imprimir un salto de linea
5. Incrementar contador
6. Repetir desde el punto 2

En este pantallazo se muestra su salida al ejecutarlo:

![](https://github.com/myTeachingURJC/2019-20-LAB-AO/blob/master/wiki/Examenes/2026-01-21-P3-Teleco/main.png)


Se pide:

**a)** (4 ptos). Implementar la **función** *cadbin(cad, n)* en el fichero `cadbin.s`

**b)** (3 ptos). Implementar la **función**  *print_bin(n)* en el fichero `print_bin.s`. Las constantes del sistema operativo utilizadas se deben definir dentro de este fichero

**c)** (3 ptos). Implementar el **programa principal** en el fichero `main.s`. Las constantes del sistema operativo utilizadas se deben definir dentro de este fichero

* Ficheros a entregar:
  * **cadbin.s**
  * **print_bin.s**
  * **main.s**

* **NOTA**: No hay ningún fichero externo con las constantes del sistema operativo. Se definen dentro de cada función y programa principal que los necesite. El programa principal debe funcionar sólo con los ficheros entregados, y ninguno más


## Solución al programa

* Fichero **cabin.s**:

```asm

	.global cadbin
#-------------------------------------------------------------
#-- cadbin(cad, n): Convertir un entero a un binario cadena 
#--
#-- ENTRADAS:
#--    a0 (cad): Puntero a la cadena donde depositar el numero
#--    a1 (n): Numero a convertir a binario
#--
#-- SALIDAS:
#-     Ninguna
#-------------------------------------------------------------
cadbin:    
        
    #-- Paso 1: Inicializar el contador de digitos: cont=8
    li t0, 8  #-- t0: cont
    
    #-- Paso 2: Si cont es 0, saltar al paso 12 (fin) 
paso_2:
    beq t0, zero, paso_12
    
    # Paso 3: Si n >= 128 salta al paso 6
    li t1, 128
    bge a1, t1, paso_6
    
    # Paso 4: Almacenar el caracter '0' en la posicion actual de la cadena
    li t1, '0'
    sb t1, 0(a0)
    
    # Paso 5: Saltar al paso 8
    j paso_8
    
    # Paso 6: Almacenar el caracter '1' en la posicion actual de la cadena (cad)
paso_6:
    li t1, '1'
    sb t1, 0(a0)

    # Paso 7: n = n - 128
    addi a1, a1, -128
    
    # Paso 8: Apuntar al siguiente caracter de la cadena (cad = cad + 1)
paso_8:
    addi a0, a0, 1

    # Paso 9: n = n + n
    add a1, a1, a1
    
    # Paso 10: cont = cont - 1
    addi t0, t0, -1
    
    # Paso 11: Saltar al paso 2
    j paso_2
    
    #-- Paso 12: Fin
paso_12:
    ret
```

* Fichero **print_bin.s**:

```asm

	#-- Servicios del sistema operativo
	.eqv EXIT 10
	.eqv PRINT_STRING 4

	.data
	
	 # Reserva en el segmento de datos una cadena (cad) con espacio para 10 caracteres
cad:	.space 10  #-- (ESPECIFICACIONES)
prefix: .string "0b"	
	.text

	.global print_bin
#-----------------------------------------------------------------------
#-- print_bin(n): Imprimir en la consola un numero binario de 8 bits
#--
#-- ENTRADAS:
#--   a0 (n): Numero entero
#-- 
#-- SALIDAS:
#--   Ninguna
#------------------------------------------------------------------------
print_bin:

  #-- Como es una funcion intermedia, hay que crear la pila
  #-- para guardar la direccion de retorno
  addi sp, sp, -16
  sw ra, 12(sp)

  #-- Guardar los parametros
  mv t0, a0  #-- a0: numero n
  
  # Imprimir el prefijo "0b"
  la a0, prefix
  li a7, PRINT_STRING
  ecall 
  
  # Llamar a cadbin(cad, n) para obtener la cadena con el numero n convertido a binario
  la a0, cad
  mv a1, t0
  jal cadbin
  
  # Imprimir la cadena cad llamando al servicio PRINT_STRING del sistema operativo
  la a0, cad
  li a7, PRINT_STRING
  ecall
  
  #-- Recuperar direccion de retorno
  #-- y liberar la pila
  lw ra, 12(sp)
  addi sp, sp, 16
  
  # Retornar
  ret
```

* Fichero **main.s**:

```asm

	#-- Servicios del sistema operativo
	.eqv EXIT 10
	.eqv PRINT_CHAR 11

	.text
	
#-----------------------------
#-- Programa principal
#-----------------------------	
	
  	# 1. Inicializar contador a 0. cont = 0
  	li s0, 0
  
  bucle:
  	# 2. Cuando cont es 16, terminar
  	li t0, 16
  	beq s0, t0, fin
  	
  	# 3. Llamar a la funcion print_bin(cont), para imprimir en binario el valor actual del contador
  	mv a0, s0
  	jal print_bin
  	
  	# 4. Imprimir un salto de linea
  	li a0, '\n'
  	li a7, PRINT_CHAR
  	ecall
  	
  	# 5. Incrementar contador
  	addi s0, s0, 1
  	
  	# 6. Repetir desde el punto 2	
  	j bucle
	
fin:
	li a7, EXIT
	ecall
```

## Evaluación

Dentro de cada apartado se evalúan 2 aspectos: funcionalidad y código. Cada uno tiene asignado la mitad de la puntuación del enunciado

* **Funcionalidad**: Se comprueba si la función/programa funciona, y si **cumple con las especificaciones** (Nombre del fichero correcto, ensablado sin errores, sin errores en tiempo de ejecución, resultado correcto, variables definidas en sus posiciones de memoria especificadas, etc). Esto se hace mediante un **script de test**, que automatiza el proceso. Se quitan puntos según los **errores** encontrados:
  * Violación de especificaciones: -0.5
  * Programa no ensambla: -0.5
  * Warning en el ensamblado (-0.5)
  * Error en tiempo de ejecución al pasar las pruebas: Runtime error: -0.5
  * Retraso en la entrega: -0.5 
  * No hay segmento de código: -0.5  
  * Variable no contiene el valor correcto: -0.5
  * El programa no termina (-0.5): No se llama al servicio exit del sistema operativo para terminar el programa de forma controlada
  * VIOLACION DEL CONVENIO DE USO DE REGISTROS (-0.5). Algún registro estático se ha modificado al ejecutar la función
  * La función no pasa ninguno de los test de funcionalidad (Nota 0 en apartado de funcionalidad)
  * ...


* **Código**: Se inspecciona visualmente cómo está hecho el código: código limpio, claro, con comentarios, instrucciones correctas, fallos de programación, etc... Se restan puntos por **errores** encontrados en el código:
  * Código sin sentido (-0.5): Se ha introducido una instrucción, o directiva, que no tiene relación con el enunciado y no se da una explicación explícita de porqué se ha puesto
  * Comentario contradictorio (-0.5): La instrucción hace una cosa, pero en los comentarios se indica otra distinta
  * Comentarios no coherentes (-0.5): Se indica algo en los comentarios que no tiene nada que ver con el código que se está escribiendo
  * Uso de un registro NO inicializado (-0.5)
  * Violacion de especificaciones (-0.5)
  * VIOLACION DEL CONVENIO DE USO DE REGISTROS (-0.5)
  * Instrucción incorrecta (-0.5)
  * Instrucción innecesaria (-0.5)
  * Etiqueta no definida como global (-0.5)
  * Dato inventado (-0.5). El código añade algo, o supone algo que no tiene sentido según lo que dice el enunciado
  * No hay comentarios, o son muy escasos (-0.5)
  * Función con 2 puntos de salida (-0.5)
  * VIOLACION DE LA ABI: (-0.5)
  * Uso de número mágico (-0.5)
  * ...

### Errata en el enunciado

En el enunciado del examen proporcionado a través de aula virtual había una errata: Apartado **a**, especificación de la función **cadbin()**, en el **paso 3** del algoritmo:  
* **Dice**: "Paso 3: Si n > 128 salta al paso 6" 
* **Debería decir**: "Paso 3: Si **n >= 128** salta al paso 6"

El test automático proporcionado está hecho para la versión correcta

En la corrección del problema se dan por buenas ambas posibilidades: **n > 128** y **n >= 128**, así como todos sus efectos derivados en la salida en la consola. En la corrección del apartado c (programa principal) no se tiene en cuenta la salida por consola. Sólo se evalúa la lógica del código

### TEST automático

Para comprobar la funcionalidad se utiliza la herramienta [Arquibot](https://github.com/Obijuan/arquibot), que son un conjunto de programas **python** que ejecutan el simulador RARS en línea de comando y comprueban el funcionamiento correcto del programa en ensamblador entregado por el estudiantado

Para comprobar tu solución sigue estas instrucciones:

1. **Descarga** este fichero: [arquibot-0.6.zip](https://github.com/Obijuan/arquibot/releases/download/v0.6/arquibot-0.6.zip)  
2. Crea un directorio donde se realizarán las pruebas. Por ejemplo Parcial3
3. Pon en ese directorio el programa realizado. Ficheros `cadbin.s`, `print_bin.s` y `main.s`, o puedes bajarte los ficheros ya solucionados:  [cadbin.s](https://github.com/myTeachingURJC/2019-20-LAB-AO/raw/refs/heads/master/wiki/Examenes/2026-01-21-P3-Teleco/cadbin.s), [print_bin.s](https://github.com/myTeachingURJC/2019-20-LAB-AO/raw/refs/heads/master/wiki/Examenes/2026-01-21-P3-Teleco/print_bin.s), [main.s](https://github.com/myTeachingURJC/2019-20-LAB-AO/raw/refs/heads/master/wiki/Examenes/2026-01-21-P3-Teleco/main.s)      
4. Descomprime en ese directorio el fichero arquibot-0.6.zip

La estructura queda así:
```
Parcial3/
├── arquibot-0.6
│   ├── 2026-01-21-cadbin_SOL.s
│   ├── 2026-01-21-cadbin_TB.s
│   ├── 2026-01-21-print_bin_SOL.s
│   ├── 2026-01-21-print_bin_TB.s
│   ├── arquibot
│   │   ├── ansi.py
│   │   ├── __pycache__
│   │   │   ├── ansi.cpython-312.pyc
│   │   │   ├── rars.cpython-312.pyc
│   │   │   └── util.cpython-312.pyc
│   │   ├── rars.py
│   │   └── util.py
│   ├── run1.py
│   ├── run2.py
│   ├── run3.py
│   ├── so.h
│   └── test.h
├── cadbin.s
├── main.s
└── print_bin.s
```

Ejecutamos el script **run1.py**:

```bash
obijuan@JANEL:~/Parcial3/arquibot-0.6$ ./run1.py 
────────────────────────────────────────
ARQUI-BOT 0.6
────────────────────────────────────────
> 🤚 RARS no existe
  > Descargando RARS
  > OK! 

> ☑️  RARS EXISTE
> ✅️ 2026-01-21-cadbin_TB.s existe
> ✅️ ../cadbin.s existe
> Probando: 2026-01-21-cadbin_TB.s
> Ejecutando: java -jar rars1_6.jar x0 x1 x2 x3 x4 x5 x6 x7 x8 x9 x10 x11 x12 x13 x14 x15 x16 x17 x18 x19 x20 x21 x22 x23 x24 x25 x26 x27 x28 x29 x30 x31 nc me ic 10000 dump 0x10010000-0x10010100 HexText data.hex dump .text HexText text.hex 2026-01-21-cadbin_TB.s ../cadbin.s
> ☑️  Hay segmento de datos
> ✅️ Hay segmento de código
  ──────── Salida en consola
* cadbin(cad, 255): OK
* Convenio: OK
* cadbin(cad, 2): OK
* Convenio: OK

  ──────── Resultado
> ✅️ Test 1 OK
> ✅️ Test 2 OK
> ✅️ Test convenio OK
────────────────────────────────────────
```

Este script primero comprueba si en el directorio está el fichero rars_1.6.jar. Si no es así, lo baja del repositorio. A continuación analiza los ficheros del programa y muestra en la salida los resultados

* Ejecutamos el script **run2.py**:

```bash
obijuan@JANEL:~/Parcial3/arquibot-0.6$ ./run2.py 
────────────────────────────────────────
ARQUI-BOT 0.6
────────────────────────────────────────
> ☑️  RARS EXISTE
> ✅️ 2026-01-21-print_bin_TB.s existe
> ✅️ ../print_bin.s existe
> ✅️ 2026-01-21-cadbin_SOL.s existe
> Probando: 2026-01-21-print_bin_TB.s
> Ejecutando: java -jar rars1_6.jar x0 x1 x2 x3 x4 x5 x6 x7 x8 x9 x10 x11 x12 x13 x14 x15 x16 x17 x18 x19 x20 x21 x22 x23 x24 x25 x26 x27 x28 x29 x30 x31 nc me ic 10000 dump 0x10010000-0x10010100 HexText data.hex dump .text HexText text.hex 2026-01-21-print_bin_TB.s ../print_bin.s 2026-01-21-cadbin_SOL.s
> ☑️  Hay segmento de datos
> ✅️ Hay segmento de código
  ──────── Salida en consola
0b11111111
* Convenio: OK
0b00000010
* Convenio: OK

  ──────── Resultado
> ✅️ prueba 1 OK!
> ✅️ prueba 2 OK!
> ✅️ Uso correcto de registros estaticos
> ✅️ PERFECTO!!
  ──────── Comprobaciones finales
> ✅️ Se termina con EXIT
> Instrucciones totales: 233
> Ciclos de ejecución: 391
────────────────────────────────────────
```

* Ejecutamos el script **run3.py**

```bash
obijuan@JANEL:~/Parcial3/arquibot-0.6$ ./run3.py 
────────────────────────────────────────
ARQUI-BOT 0.6
────────────────────────────────────────
> ☑️  RARS EXISTE
> ✅️ ../main.s existe
> ✅️ 2026-01-21-print_bin_SOL.s existe
> ✅️ 2026-01-21-cadbin_SOL.s existe
> Probando: ../main.s
> Ejecutando: java -jar rars1_6.jar x0 x1 x2 x3 x4 x5 x6 x7 x8 x9 x10 x11 x12 x13 x14 x15 x16 x17 x18 x19 x20 x21 x22 x23 x24 x25 x26 x27 x28 x29 x30 x31 nc me ic 10000 dump 0x10010000-0x10010100 HexText data.hex dump .text HexText text.hex ../main.s 2026-01-21-print_bin_SOL.s 2026-01-21-cadbin_SOL.s
> ☑️  Hay segmento de datos
> ✅️ Hay segmento de código
  ──────── Salida en consola
0b00000000
0b00000001
0b00000010
0b00000011
0b00000100
0b00000101
0b00000110
0b00000111
0b00001000
0b00001001
0b00001010
0b00001011
0b00001100
0b00001101
0b00001110
0b00001111

  ──────── Comprobando salida en consola
0b00000000
0b00000001
0b00000010
0b00000011
0b00000100
0b00000101
0b00000110
0b00000111
0b00001000
0b00001001
0b00001010
0b00001011
0b00001100
0b00001101
0b00001110
0b00001111

> ✅️ ¡Salida exacta!
  ──────── Comprobaciones finales
> ✅️ Se termina con EXIT
> Instrucciones totales: 45
> Ciclos de ejecución: 1764
────────────────────────────────────────
```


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