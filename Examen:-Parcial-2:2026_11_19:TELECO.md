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

Obtendrás este bonus si tienes el programa perfecto (Ningún error en la corrección) y tarda **MENOS de 89 ciclos** en ejecutarse cuando se 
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

La **evaluación del programa** tiene una puntuación máxima de **5 puntos**: **2,5 de funcionalidad** y **2,5 de código**. Se utiliza `a1b2c3d4` como cadena de prueba y se revisa el código fuente para comprobar el cumplimiento del enunciado. Cada defecto se valora una sola vez dentro de su apartado, con descuentos de **0,5 puntos** y un mínimo de **0 puntos por apartado**. Una salida incorrecta puede afectar a funcionalidad y al criterio de código que explica su causa.

### Funcionalidad (2,5 puntos)

| Código | Criterio de penalización | Descuento |
| --- | --- | --- |
| **F01** | **Nombre de fichero incorrecto:** el programa debe llamarse `hextoHEX.s` y las constantes deben estar en `system.s`. | −0,5 |
| **F02** | **No ensambla:** errores de sintaxis, directivas, etiquetas, constantes o inclusión de ficheros impiden ejecutar la entrega. | −0,5 |
| **F03** | **Falta el segmento de código:** no incluye `.text`. | −0,5 |
| **F04** | **Error en tiempo de ejecución:** RARS interrumpe el programa, por ejemplo, por un acceso inválido a memoria. | −0,5 |
| **F05** | **Salida incorrecta o incompleta:** con `a1b2c3d4` no muestra `A1B2C3D4` como cadena convertida. | −0,5 |
| **F06** | **No termina de forma controlada:** no llega a la llamada al servicio EXIT. | −0,5 |
| **F07** | **Entrega fuera de plazo:** según el registro de Aula Virtual. | −0,5 |

### Código (2,5 puntos)

| Código | Criterio de penalización | Descuento |
| --- | --- | --- |
| **C01** | **Cadenas o tamaño incorrectos:** no reserva origen y destino independientes, no utiliza un tamaño adecuado para las cadenas o modifica el origen en lugar de construir el destino. Se aceptan tamaños de reserva de 20, 21 o 22 bytes. | −0,5 |
| **C02** | **Servicios del sistema incorrectos:** no sitúa las constantes de los servicios en `system.s`, no lo incluye correctamente o emplea números de servicio equivocados. | −0,5 |
| **C03** | **Lectura o recorrido incorrectos:** no lee la entrada, pierde el puntero al origen, utiliza una dirección incorrecta o no avanza por sus caracteres. | −0,5 |
| **C04** | **Condición de fin incorrecta:** no detecta el salto de línea según el algoritmo y no detiene correctamente el recorrido. | −0,5 |
| **C05** | **Comparación de dígitos incorrecta:** no conserva los caracteres entre `'0'` y `'9'`, incluido el propio `'9'`; confunde el código ASCII de `'9'` con el número 9 o salta a una instrucción equivocada. | −0,5 |
| **C06** | **Conversión incorrecta:** omite la resta de 32, suma 32 o aplica la conversión a caracteres que debe conservar. | −0,5 |
| **C07** | **Escritura o impresión incorrectas:** guarda en una dirección distinta del destino, pierde su puntero, no avanza por él o no imprime la cadena convertida. | −0,5 |
| **C08** | **Registros sin inicializar o sobrescritos:** utiliza como dato o dirección un registro sin el valor necesario o destruye un valor que todavía necesita. | −0,5 |
| **C09** | **Código ajeno o contradictorio:** añade operaciones sin relación con el ejercicio o comentarios que describen algo distinto de lo implementado. Las erratas aisladas se indican como observación. | −0,5 |

### Aplicación de los criterios y bonus

- Si el programa **no ensambla**, se valora el trabajo visible en el código, pero no se presuponen resultados ni ciclos de una ejecución inexistente. El mismo error no se descuenta varias veces dentro de un apartado.
- Se acepta la salida **con o sin salto de línea final**. La solución de referencia no escribe explícitamente el carácter nulo al terminar la cadena destino: no se penaliza su ausencia si la prueba y el algoritmo exigido funcionan correctamente.
- El bonus exige una solución **sin errores de corrección** y **menos de 89 ciclos**, medidos con el ejemplo de la animación. **89 ciclos exactos no cumplen** el umbral. El bonus se registra aparte de los 5 puntos del programa.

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