![](https://github.com/myTeachingURJC/2019-20-LAB-AO/raw/master/wiki/Examenes/2019-12-11-Examen-practicas-ASA2/Portada/Portada.png)

# Examen Parcial 2: 2026-11-25. Ciencia e Ingeniería de Datos

* **Tiempo**: 50 minutos 
* **Descripción**: Examen Parcial 2. Laboratorio. Grado de Ciencia e Ingeniería de Datos
* **Fecha**: 2026/Noviembre/25
* **Temario**: Sesiones L5, L6, L7 y L8
  
## Contenido

* [Enunciado](#enunciado)  
* [Solución al programa](#soluci%C3%B3n-al-programa)  
* [Evaluación](#evaluaci%C3%B3n)  
  * [Test automático](#test-autom%C3%A1tico)  
* [Autores](#autores)
* [Licencia](#licencia)
* [Enlaces](#enlaces)

## Enunciado

El examen se ha realizado a través de Aula virtual. Consta únicamente de un **programa** (100% de la nota).

### Programa (10 ptos)

Enunciado

Escribe un programa `comprobador.asm` en ensamblador de RISC-V que pida al usuario una cadena de texto de, como máximo, 50 caracteres. La cadena debe tener una palabra escrita en minúsculas seguida, sin espacios, de esa misma palabra escrita en mayúsculas.

Después de leer la cadena, el programa mostrará el mensaje `Procesando cadena...` y esperará un segundo antes de comprobarla.

Cuando termine la comprobación, el programa mostrará `Cadena correcta` si la segunda mitad de la cadena es exactamente la primera palabra en mayúsculas. En cualquier otro caso mostrará `Cadena incorrecta`. Después terminará.

Puedes suponer que la cadena solo contiene letras del alfabeto inglés, sin tildes ni ñ.

**Algoritmo a seguir:**

1. Reserva espacio en memoria para la cadena y define los mensajes que vas a mostrar.
2. Pide la cadena por teclado.
3. Muestra el mensaje `Procesando cadena...` y espera un segundo.
4. Inicializa dos punteros al principio la cadena introducida.
5. Avanza el primer puntero al primer carácter que sea una mayúscula (comprueba los valores en la tabla ascii adjunta).
6. Lee los valores a los que apuntan ambos punteros
7. Si el carácter leído por el primer puntero es `'\n'`, imprime `Cadena correcta` y termina, si no, continúa
8. Convierte el valor leído por el primer puntero a minúscula.
9. Compara el valor leido por el segundo puntero y el valor convertido, si no son iguales, imprime `Cadena incorrecta` y termina, si son iguales continúa
10. Incrementa ambos punteros
11. Vuelve al paso 6

Ejemplo de ejecución:

<img width="685" height="220" alt="ezgif-8ddc4cc19da86278" src="https://github.com/user-attachments/assets/134f9786-b5c4-47fa-af25-d3b0fd7f72b8" />

Entrega el archivo comprobador.asm junto con cualquier otro archivo que hayas utilizado e incluido en tu programa con la directiva .include.

## Solución al programa

Como siempre ocurre al programar, existen **infinitas soluciones**. Pero en todas ellas se debe **respetar la especificación**

Este es el contenido del programa:

```asm
.include "servicios.asm"

.eqv MAX 42
.eqv MAY_TO_MIN 32

	.data
cadena:		.space MAX			# 50 caracteres + '\n' + '\0'
msg_pedir:	.string "Introduce una cadena (max. 50 caracteres): "
msg_proc:	.string "Procesando cadena...\n"
msg_ok:		.string "Cadena correcta\n"
msg_error:	.string "Cadena incorrecta\n"
 
	.text
main:

# 2. Pedir la cadena por teclado
	la   a0, msg_pedir
	li   a7, PRINT_STRING			# PrintString
	ecall
 
	la   a0, cadena
	li   a1, MAX			# tamaño del buffer
	li   a7, READ_STRING			# ReadString
	ecall
 
# 3. Mostrar "Procesando cadena..." y esperar un segundo

	la   a0, msg_proc
	li   a7, PRINT_STRING			# PrintString
	ecall
 
	li   a0, 1000			# 1000 ms
	li   a7, SLEEP			# Sleep
	ecall
 
# 4. Inicializar los dos punteros al principio de la cadena
#    t0 -> primer puntero  (recorrerá la parte en mayúsculas)
#    t1 -> segundo puntero (recorrerá la parte en minúsculas)
	la   t0, cadena
	la   t1, cadena
 
	li   t4, 'Z'			# 90
	li   t5, '\n'			# 10
 
# 5. Avanzar el primer puntero hasta la primera mayúscula ('A'..'Z')

buscar_mayus:
	lb  t2, 0(t0)
	ble  t2, t4, comparar		# t2 <= 'Z'  -> es mayuscula
	addi t0, t0, 1
	j    buscar_mayus
 
# Bucle de comparación (pasos 6 a 11)

comparar:
	# 6. Leer los valores apuntados por ambos punteros
	lb  t2, 0(t0)			# carácter del primer puntero (mayúscula)
	lb  t6, 0(t1)			# carácter del segundo puntero (minúscula)
 
	# 7. Si el primer puntero ha llegado a '\n', la cadena es correcta
	beq  t2, t5, correcta
 
	# 8. Convertir a minúscula el carácter del primer puntero
	addi t2, t2, MAY_TO_MIN			# 'A' (65) + 32 = 'a' (97)
 
	# 9. Comparar con el carácter del segundo puntero
	bne  t2, t6, incorrecta
 
	# 10. Incrementar ambos punteros
	addi t0, t0, 1
	addi t1, t1, 1
 
	# 11. Volver al paso 6
	j    comparar
 
# ---------------------------------------------------------------------------
# Resultados y fin del programa
# ---------------------------------------------------------------------------
correcta:
	la   a0, msg_ok
	li   a7, PRINT_STRING			# PrintString
	ecall
	j    fin
 
incorrecta:
	la   a0, msg_error
	li   a7, PRINT_STRING			# PrintString
	ecall
 
fin:
	li   a7, EXIT			# Exit
	ecall
```

Fichero `servicios.asm`:

```asm
	.eqv EXIT 10
	.eqv SLEEP 32
	.eqv PRINT_STRING 4
	.eqv READ_STRING 8
```

### Explicación

* El primer puntero (`t0`) avanza hasta la primera mayúscula: como las minúsculas (97-122) son mayores que `'Z'` (90), el bucle `buscar_mayus` sigue avanzando mientras el carácter sea mayor que 90. Se detiene en la primera mayúscula (o en el `'\n'`, que vale 10, si no hay ninguna).
* El segundo puntero (`t1`) se queda al principio de la cadena, en la palabra en minúsculas.
* En cada iteración se pasa a minúscula el carácter de la mayúscula sumando 32 (`MAY_TO_MIN`) y se compara con el carácter de la primera mitad.
* Si el primer puntero llega a `'\n'` sin haber encontrado diferencias, la cadena es correcta.

# Autores

* Miguel Ángel de Miguel
* Julio Vega

# Licencia

![](https://github.com/Obijuan/digital-electronics-with-open-FPGAs-tutorial/raw/master/wiki/portada/attribution-share-alike-creative-commons-license.png)

# Enlaces

* [Documentación de la ABI del RISCV](https://github.com/riscv/riscv-elf-psabi-doc/blob/master/riscv-elf.md)
* [Simulador RARS, en github](https://github.com/TheThirdOne/rars)
* [Universidad Rey Juan Carlos de Madrid](https://www.urjc.es/)
* [Escuela Técnica Superior de Ingeniería de Telecomunicaciones (URJC)](https://www.urjc.es/universidad/facultades/escuela-tecnica-superior-de-ingenieria-de-las-telecomunicaciones/content/etsit-escuela-tecnica-superior-de-ingenieria-de-las-telecomunicaciones)
