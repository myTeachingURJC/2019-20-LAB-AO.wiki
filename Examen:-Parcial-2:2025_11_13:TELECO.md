![](https://github.com/myTeachingURJC/2019-20-LAB-AO/raw/master/wiki/Examenes/2019-12-11-Examen-practicas-ASA2/Portada/Portada.png)

# Examen Parcial 2: 2025-11-13. Teleco

* **Tiempo**: 50 minutos 
* **Descripción**: Examen Parcial 2. Laboratorio. Grados de Telecomunicaciones
* **Fecha**: 2025/Nov/13
* **Temario**: Sesiones L5-L8
  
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

Escribe un programa para el procesador RV32I, en el fichero **copyupper.s**. TODAS las constantes de los servicios del sistema operativo
se deben situar en el fichero **so.s**. El resto de constantes, si se necesitan, se pondrán directamente en el archivo del programa

El programa pide una cadena al usuario de como máximo **10 caracteres**. Esta cadena la denominamos **origen**. Nuestro programa la recorre y 
la copia en la **cadena destino**, que tiene también un tamaño máximo de 10 caracteres. La cadena destino se debe almacenar a partir 
de la primera posición de memoria del segmento de datos, y la cadena origen justo a continuación. Además de realizarse la copia,  
el programa convierte los caracteres de minúsculas a mayúsculas, de manera que la cadena destino siempre estará en mayúsculas

En esta **animación** se muestra un ejemplo de funcionamiento. El usuario introduce la cadena "hola" (en minúsculas) y el programa la 
convierte a mayúsuclas y la copia en la cadena destino, que luego se imprime

![](https://github.com/myTeachingURJC/2019-20-LAB-AO/blob/master/wiki/Examenes/2025-11-13-P2-Teleco/Animacion.gif)  

Implementa el programa **siguiendo este algoritmo**. Asegúrate que la cadena destino está en la primera posición de memoria, y la 
cadena origen justo a continuación

1. Imprimir mensaje para pedir cadena al usuario
2. Pedir cadena al usuario. Almacenarla en la cadena origen
3. Leer carácter de cadena origen (car)
4. Si el carácter es 0, pasar al punto 11
5. Si el carácter es '\n' pasar al punto 11
6. Convertir carácter a mayúsculas. Para ello resta 32 al carácter
    car = car - 32
7. Escribir carácter en cadena destino
8. Apuntar al siguiente carácter de la cadena origen
9. Apuntar al siguiente carácter de la cadena destino
10. Repetir desde el punto 3
11. Escribir \0 en la posicion actual de la cadena destino
12. Imprimir mensaje para el usuario
13.	Imprimir la cadena destino
14. Terminar
	
Este algoritmo supone que el usuario SIEMPRE va a introducir una cadena en minúsculas. No se tienen en cuenta otros casos diferentes a ese

#### Bonus: Optimizacion en tiempo

Obtendrás este bonus si tienes el programa perfecto (Ningún error en la correccion) y tarda **MENOS de 60 ciclos** en ejecutarse cuando se 
reproduce el ejemplo de la animación. Puedes comprobar los ciclos en el registro **cycle** de la pestaña **Control and Status** en la parte  
derecha del RARs


## Solución al programa

Lo más importante es **CUMPLIR LAS ESPECIFICACIONES** dadas. No se trata de que te inventes el algoritmo, ni que hagas un programa que pase de minúsculas a mayúsculas. NO. Debes implementar el algoritmo dado, punto por punto, sin inventarte nada. Por eso, en la solución se incluyen los comentarios originales que describen el algoritmo, y debajo se incluyen las instrucciones RISC-V que implementan ese paso

El gif animado proporcionado ES UNA ESPECIFICACIONES. Te indica los mensajes que debes utilizar para comunicarte con el usuario. No te los puedes inventar. ¡Debes usar los que se especifican!

* **Fichero**: copyupper.s

```asm
#---- Programa para pasar una cadena introducida por el usuario
#---- a mayusculas, siguiendo el algoritmo especificado

        #-- ESPECIFICACIONES!
        .include "so.s"
	
	#-- Constantes
	#-- Cadena maxima
	.eqv MAX 10  #-- (ESPECIFICACIONES)
	
	.data
dst:	.space MAX   #-- Cadena destino (ESPECIFICACIONES)
src:	.space MAX   #-- Cadena origen (ESPECIFICACIONES)
msg1:	.string "Introduce cadena de prueba: "
msg2:   .string "Cadena copiada y convertida: "

	.text 
	
	#-- 1. Imprimir mensaje para pedir cadena al usuario
	la a0, msg1
	li a7, PRINT_STRING
	ecall
	
	#-- 2. Pedir cadena al usuario. Almacenarla en la cadena origen
	la a0, src
	li a1, MAX
	li a7, READ_STRING
	ecall
	
	#-- t0: Puntero a cadena origen
	la t0, src  
	
	#-- t1: Puntero a cadena destino
	la t1, dst
	
	#-- Almacenar '\n' fuera del bucle
	#-- Se saca aqui para OPTIMIZAR (BONUS)
	li t3, '\n'
	
bucle:
	#-- 3. Leer caracter de cadena origen (car)
	#-- t2: Caracter origen (car)
	lb t2, 0(t0)
	
	#-- 4. Si el caracter es 0, pasar al punto 11
	beq t2, zero, fin
	
	#-- 5. Si el caracter es '\n' pasar al punto 11
	beq t2, t3, fin
	
	#-- 6. Convertir caracter a mayusculas
	#--    Restar 32 al caracter: car = car - 32
	addi t2, t2, -32
	
	#-- 7. Escribir caracter en cadena destino
	sb t2, 0(t1)
	
	#-- 8. Apuntar al siguiente caracter de la cadena origen
	addi t0, t0, 1
	
	#-- 9. Apuntar al siguiente caracter de la cadena destino
	addi t1, t1, 1
	
	#-- 10. Repetir desde el punto 3
	j bucle
	
fin:	#-- 11. Escribir 0 en la posicion actual de la cadena destino
	sb zero, 0(t1)
	
	#-- 12. Imprimir mensaje para el usuario
	la a0, msg2
	li a7, PRINT_STRING
	ecall
	
	#-- 13. Imprimir la cadena destino
	la a0, dst
	li a7, PRINT_STRING
	ecall
	
	#-- 14. Terminar
	li a7, EXIT
	ecall
```

Por especificaciones, las constantes del sistema operativo las debes situar en el fichero **so.s**

* **Fichero**: so.s

```asm
#-- Código de los servicios del sistema operativo
#-- Incluir estos archivos en tus programas
#-- para acceder a ellos fácilmente, y hacerlos más
#-- legibles

	.eqv PRINT_INT    1
	.eqv READ_INT     5
	.eqv PRINT_STRING 4
	.eqv READ_STRING  8
	.eqv PRINT_CHAR   11
	.eqv READ_CHAR    12
	.eqv EXIT         10
```

Este programa tarda **59 ciclos**, por lo que se cumple el BONUS!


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
  * Código sin sentido (-0.5): Se ha introducido una instrucción, o directiva, que no tiene relación con el enunciado y no se da una explicación explícita de porqué se ha puesto
  * Comentario contradictorio (-0.5): La instrucción hace una cosa, pero en los comentarios se indica otra distinta
  * Comentarios no coherentes (-0.5): Se indica algo en los comentarios que no tiene nada que ver con el código que se está escribiendo
  * Uso de un registro NO inicializado (-0.5)
  * Violacion de especificaciones (-0.5)
  * Dato inventado (-0.5). El código añade algo, o supone algo que no tiene sentido según lo que dice el enunciado
  * No hay comentarios, o son muy escasos (-0.5)

### TEST automático

🚧 TODO 🚧   

# Autores
* [Juan González-Gómez](https://github.com/Obijuan) (Obijuan)

![](https://raw.githubusercontent.com/myTeachingURJC/2019-20-LAB-AO/master/wiki/Portada/logos-urjc-gsyc-peloto.png)

# Licencia

![](https://github.com/Obijuan/digital-electronics-with-open-FPGAs-tutorial/raw/master/wiki/portada/attribution-share-alike-creative-commons-license.png)

# Enlaces

* [Documentación de la ABI del RISCV](https://github.com/riscv/riscv-elf-psabi-doc/blob/master/riscv-elf.md)
* [Simulador RARS, en github](https://github.com/TheThirdOne/rars)
* [Universidad Rey Juan Carlos de Madrid](https://www.urjc.es/)
* [Escuela Técnica Superior de Ingeniería de Telecomunicaciones (URJC)](https://www.urjc.es/universidad/facultades/escuela-tecnica-superior-de-ingenieria-de-las-telecomunicaciones/content/etsit-escuela-tecnica-superior-de-ingenieria-de-telecomunicacion)