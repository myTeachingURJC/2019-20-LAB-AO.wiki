![](https://github.com/myTeachingURJC/2019-20-LAB-AO/raw/master/wiki/Examenes/2019-12-11-Examen-practicas-ASA2/Portada/Portada.png)

# Examen Parcial 2: 2026-11-19. Teleco

* **Tiempo**: 50 minutos 
* **Descripción**: Examen Parcial 2. Laboratorio. Grados de Telecomunicaciones
* **Fecha**: 2026/Nov/19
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

Escribe un programa en ensamblador del procesador RISC-V para convertir cadenas de dígitos hexadecimales en su equivalente a mayúsculas. Así, por ejemplo, la cadena "a1b2c3d4" se transforma en "A1B2C3D4", o la cadena "cafe0123" en "CAFE0123".

El programa debe estar en el fichero **hextoHEX.s**. Las constantes de los servicios del sistema operativo se deben situar en el fichero **system.s**

En la memoria se almacenan dos cadenas, la origen y la destino, con un tamaño de como máximo 20 caracteres. El funcionamiento del programa se muestra en esta **animación**. El usuario introduce la cadena con el número hexadecimal, con dígitos en minúscula. Este número se transforma a mayúsculas, se almacena en la cadena destino y se imprime en la consola

![Animacion FIG](https://github.com/myTeachingURJC/2019-20-LAB-AO/blob/master/wiki/Examenes/2026-11-19-P2-Teleco/Animacion.gif)  

El programa debe implementarse **siguiente este algoritmo**:

* 1: Imprimir cadena para pedir numero hexadecimal al usuario
* 2: Pedir cadena al usuario
* 3: Leer digito actual (car)
* 4: Si car es '\n', saltar al punto 11
* 5: Si car <= '9' saltar al punto 7
* 6: Convertir el digito a mayusculas. car = car - 32
* 7: Almacenar digito en cadena destino
* 8: Apuntar al siguiente caracter de la cadena origen
* 9: Apuntar al siguiente caracter de la cadena destino
* 10: Saltar al punto 3
* 11: Imprimir mensaje para el usuario
* 12: Imprimir numero convertido (cadena destino)
* 13: Terminar
	
Este algoritmo supone que el usuario SIEMPRE va a introducir números hexadecimales correctos, y en minúsculas. No tiene en cuenta el resto de casos

## Bonus: Optimizacion en tiempo

Obtendrás este bonus si tienes el programa perfecto (Ningún error en la correccion) y tarda **MENOS de 87 ciclos** en ejecutarse cuando se 
reproduce el ejemplo de la animación. Puedes comprobar los ciclos en el registro **cycle** de la pestaña **Control and Status** en la parte  
derecha del RARs


## Solución al programa

Lo más importante es **CUMPLIR LAS ESPECIFICACIONES** dadas. No se trata de que te inventes el algoritmo, ni que hagas un programa que lo mostrado en la animación, NO. Debes implementar el algoritmo dado, punto por punto, sin inventarte nada. Por eso, en la solución se incluyen los comentarios originales que describen el algoritmo, y debajo se incluyen las instrucciones RISC-V que implementan ese paso

El gif animado proporcionado ES UNA ESPECIFICACIÓN. Te indica los mensajes que debes utilizar para comunicarte con el usuario. No te los puedes inventar. ¡Debes usar los que se especifican!

* **Fichero**: [hextoHEX.s](https://github.com/myTeachingURJC/2019-20-LAB-AO/raw/refs/heads/master/wiki/Examenes/2026-11-19-P2-Teleco/hextoHEX.s)

```asm
#-- Convertir un numero hexadecimal a mayúsculas
#-- Ej. cafe0123 --> CAFE0123
#-- Ej. 4567abcd --> 4567ABCD
#-- Ej. ff --> FF

	#-- Tamaño maximo de la cadena
	.eqv MAX 20

	.include "system.s"

	.data
origen:  .space MAX
destino:  .space MAX
msg1:	.string "Introduce numero en hexadecimal: "
msg2:   .string "Hexadecimal en mayusculas: "


	.text
	
	#-- t0: Puntero a la cadena fuente
	la t0, origen
	
	#-- t1: Puntero a la cadena destino
	la t1, destino
	
	#-- 1. Imprimir cadena para pedir numero hexadecimal al usuario
	la a0, msg1
	li a7, PRINT_STRING
	ecall
	
	#-- 2. Pedir cadena al usuario
	la a0, origen
	li a1, MAX
	li a7, READ_STRING
	ecall

	#-- BONUS! Almacenar constantes en registros t3 y t4
	li t3, '\n'  #-- Salto de linea
	li t4, '9'   #-- Digito '9'
	
punto_3:
	#-- 3. Leer digito actual (car)
	lb t2, 0(t0)
	
	#-- 4. Si car es '\n', saltar al punto 11
	beq t2, t3, punto_11
	
	#-- 5. Si car <= '9' saltar al punto 7
	ble t2, t4, punto_7
	
	#-- 6. Convertir el digito a minúsculas. car = car - 32
	addi t2, t2, -32
	
punto_7:
	#-- 7. Almacenar digito en cadena destino
	sb t2, 0(t1)
	
	#-- 8. Apuntar al siguiente caracter de la cadena origen
	addi t0, t0, 1
	
	#-- 9. Apuntar al siguiente caracter de la cadena destino
	addi t1, t1, 1
	
	#-- 10. Saltar al punto 3
	j punto_3
	
punto_11:

	#-- 11. Imprimir mensaje para el usuario
	la a0, msg2
	li a7, PRINT_STRING
	ecall

	#-- 12. Imprimir numero convertido (cadena destino)
	la a0, destino
	li a7, PRINT_STRING
	ecall

	#-- 13. Terminar
	li a7, EXIT
	ecall
```

Por especificaciones, las constantes del sistema operativo las debes situar en el fichero **system.s**

* **Fichero**: [system.s](https://github.com/myTeachingURJC/2019-20-LAB-AO/raw/refs/heads/master/wiki/Examenes/2026-11-19-P2-Teleco/system.s)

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

Este programa tarda **86 ciclos**. ¡Cumple los BONUS!

## Evaluación

🚧 TODO 🚧

# Autores
* [Juan González-Gómez](https://github.com/Obijuan) (Obijuan)
* [Jesús Antonio García-Parrado Alameda](https://github.com/jesusgpa)  

![](https://raw.githubusercontent.com/myTeachingURJC/2019-20-LAB-AO/master/wiki/Portada/logos-urjc-gsyc-peloto.png)

# Licencia

![](https://github.com/Obijuan/digital-electronics-with-open-FPGAs-tutorial/raw/master/wiki/portada/attribution-share-alike-creative-commons-license.png)

# Enlaces

* [Arquitbot](https://github.com/Obijuan/arquibot)  
* [Documentación de la ABI del RISCV](https://github.com/riscv/riscv-elf-psabi-doc/blob/master/riscv-elf.md)
* [Simulador RARS, en github](https://github.com/TheThirdOne/rars)
* [Universidad Rey Juan Carlos de Madrid](https://www.urjc.es/)
* [Escuela Técnica Superior de Ingeniería de Telecomunicaciones (URJC)](https://www.urjc.es/universidad/facultades/escuela-tecnica-superior-de-ingenieria-de-las-telecomunicaciones/content/etsit-escuela-tecnica-superior-de-ingenieria-de-telecomunicacion)