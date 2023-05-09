![](https://github.com/myTeachingURJC/2019-20-LAB-AO/raw/master/wiki/Examenes/2019-12-11-Examen-practicas-ASA2/Portada/Portada.png)

# Examen Parcial 3: 2023-05-08. Ingeniería en Robótica Software

* **Tiempo**: 60 minutos 
* **Descripción**: Examen Parcial 3. Laboratorio. Grado de Ingeniería en Robótica Software
* **Fecha**: 2023/Mayo/8
* **Temario**: Sesiones L8, L9 y L10
  
## Contenido

* [Enunciado](#enunciado)  
  * [Programa 1 (6 ptos)](#programa-1-6-ptos)  
  * [Programa 2 (5 Ptos)](#programa-2-4-ptos)  
* [Soluciones](#soluciones)  
  * [Solución al Programa 1](#soluci%C3%B3n-al-programa-1)  
  * [Solución al Programa 2](#soluci%C3%B3n-al-programa-2)  
* [Evaluación](#evaluaci%C3%B3n)  
  * [Test automático](#test-autom%C3%A1ticos)  
* [Autores](#autores)
* [Licencia](#licencia)
* [Enlaces](#enlaces)

## Enunciado

* Enunciado (PDF): [Enunciado.pdf](https://raw.githubusercontent.com/myTeachingURJC/2019-20-LAB-AO/794f0e3435b291dc8a91e9d7611715ca88e3862a/wiki/Examenes/2023-05-08-P3-Robotica/Enunciado.pdf)
* Plantilla (Zip): [Plantillas.zip](https://github.com/myTeachingURJC/2019-20-LAB-AO/raw/master/wiki/Examenes/2023-05-08-P3-Robotica/Plantillas.zip)
* Tiempo: 1 hora

* Ficheros a entregar:
  * Del ejercicio 1:
    * **random.s**
    * **1_main.s**
  * Del ejercicio 2:
    * **countdown.s**

* Tus programas deben funcionar con sólo esos 3 archivos. No deben depender de ninguno otro (Por tanto, las constantes del sistema operativo las debes definir dentro de ellos)


### Programa 1 (6 ptos)

La generación de números aleatorios ha sido uno de los grandes problemas de la computación.
Una solución es utilizar sucesiones de números pseudoaleatorios generados a partir de esta expresión:

```Xn+1 = (a*Xn + b) mod c```

Donde **a**,**b** y **c** son constantes. **Xn** es un número pseudoaleatorio a partir del cual se calcula el siguiente (xn+1).
El valor inicial **Xo** se denomina **semilla**

Las operaciones necesarias son la multiplicación, adición y **resto** (operación módulo).
Todas ellas están disponibles en los procesadores RV32IM. Las instrucciones correspondientes son mul, add y **rem**

Queremos escribir la función **random(Xn)** que implementa esta expresión. Tiene un único parámetro de entrada, Xn, que es el número pseudoaleatorio actual, y calcula el siguiente usando los coeficientes a=37, b=1373 y c=16

Para probar esta función se utiliza un **programa principal** que imprime en la consola los **20 primeros números pseudoaleatorios** 
separados por el carácter '-'. Se utiliza como **semilla** el valor Xo = 3

La salida en la consola debe ser la siguiente:

![Figura-1](https://raw.githubusercontent.com/myTeachingURJC/2019-20-LAB-AO/master/wiki/Examenes/2023-05-08-P3-Robotica/prog1.png)

El código se escribirá en lenguaje ensamblador del procesador RV32IM

**Se pide**:

**a)** (3 ptos) Implementar la **función** *random(Xn)* en el fichero `random.s`. Los coeficientes deben estar definidos 
como las constantes CA, CB y CC en el código. Utilizar la instrucción `rem` (ver manual) para calcular la operación de módulo

**b)** (3 ptos) Implementar el **programa principal** en el fichero `1_main.s`. Todas las constantes necesarias para acceder 
a los servicios del sistema operativo deben estar definidas dentro de este fichero

### Programa 2 (4 Ptos)

Nos han contratado como ingenieros software para trabajar en el proyecto Artemis II, que enviará una tripulación a la orbita lunar en 2024. El centro de control de lanzamiento está actualizando sus consolas para usar procesadores RISC-V. Nuestro equipo de ingeniería es el encargado de construir y programar estas nuevas consolas

Nuestro jefe de proyecto nos ha dado la tarea de implementar la función **countdown(ini)** que muestra una cuenta atrás en un display de 7 segmentos comenzando por el digito ini (0-9). Sólo tiene un parámetro de entrada, y no devuelve ningún valor. Así, si llamamos a la función countdown(3), en el display de 7 segmentos se verán los números 3, 2, 1 y 0. Cada vez que se muestra un dígito, hay que realizar una espera de 500 ms llamando al servicio **sleep** del sistema operativo

Para mostrar números en el display, otro ingeniero nos ha proporcionado la función **digit(n)**, que muestra el número *n* en el display (n debe estar en el rango 0-9). Así, digit(7) muestra el número 7 en el display. Esta función se encuentra en el fichero **digit.s**

Otro ingeniero nos ha proporcionado un programa de pruebas, en el fichero **2_main.s**. Este programa pide al usuario el numero de comienzo de la cuenta atrás (0-9), llama a la función countdown() con este número, para iniciar la cuenta atrás en el display, muestra mensajes en la consola y termina.  En esta imágen se muestra el resultado una vez finalizada una cuenta atrás de 9:

![Figura 2](https://raw.githubusercontent.com/myTeachingURJC/2019-20-LAB-AO/master/wiki/Examenes/2023-05-08-P3-Robotica/prog2.png)

Y en esta **animación** se muestra el funcionamiento:

![Animacion](https://github.com/myTeachingURJC/2019-20-LAB-AO/blob/master/wiki/Examenes/2023-05-08-P3-Robotica/prog2-anim.gif?raw=true)


**Se pide**:

* (4 ptos) Implementa la función countdown(ini) en el fichero `countdown.s`. Todas las constantes que uses deben estar definidas en el mismo fichero. Usa los ficheros `digit.s` y `2_main.s` para probar tu función, pero NO puedes modificarlos

## Soluciones

### Solución al programa 1





-------------------------------
* Fichero **01_fib.s**:

```asm
#------------------------------------------------
#-- Funcion de fibonacci
#-- ENTRADA:
#--   a0:  Termino a calcular (n > 1)
#--
#-- SALIDA:
#--   a0: Termino de fibonacci pedido fib(n)
#------------------------------------------------

    .globl fib
	.text
	
fib:
	#-- Meter en t6 el termino a calcular
	mv t6, a0  
	
	#-- El registro t5 se usa para indicar el numero del termino 
	#-- de fibonacci actual (n)
	li t5, 1  #-- Termino final a calcular
	
	
	#-- Los registros t0 y t1 contienen fib(n) y fib(n+1)
	li t0, 0
	li t1, 1

bucle:		
	#-- Comprobar si hemos calculado el termino pedido
	beq t5,t6, fin
	
	#-- Calcular el siguiente termino: t2 = t1 + t0
	add t2, t1, t0
	
	#-- Actualizar los valores recordados
	mv t0, t1   #-- t0 = t1 (termino anterior)
	mv t1, t2   #-- t1 = t2 (nuevo termino)
	
	#-- Incrementar el termino actual
	addi t5, t5, 1
	
	#-- Repetir bucle
	b bucle
	
	
	#-- Devolver el numero de fibonacci
	#-- calculado
fin:
	mv a0, t2
	
	ret
```

* Fichero **01_main.s**:

```asm
#---------------------------
#-- Sucesion de Fibonacci
#-- Calcular el término n
#---------------------------
#-- fib(0) = 0
#-- fib(1) = 1
#-- fib(2) = 1
#-- fib(3) = 2
#-- fib(4) = 3
#-- fib(5) = 5
#-- fib(6) = 8
#-- fib(n) = fib(n-1) + fib(n-2)

	#-- Servicios del sistema operativo
  	.eqv PRINT_INT    1
	.eqv PRINT_STRING 4
	.eqv EXIT         10
	
	#-- Termino de fibonacci a Calcular: fib(N)
	#-- (Debe ser > 1)
	.eqv N 7

	.data
msg1: .string "\nFibonacci de "
msg2: .string " ---> "

	.text
	
	#-- Calcular el termino N de fibonacci
	li a0, N
	jal fib
	
	#-- a0 contiene fib(N)
	#-- Guadar a0 en t0
	mv t0, a0
	
	
	#-- Mostrar el termino calculado
fin:
	#-- Imprimir mensaje en consola
	la a0, msg1
	li a7, PRINT_STRING
	ecall
	
	#-- Imprimir n
	li a0, N
	li a7, PRINT_INT
	ecall
	
	#-- Mensaje 2
	la a0, msg2
	li a7, PRINT_STRING
	ecall 
	
	#-- Imprimir el numero de fibonacci
	mv a0, t0
	li a7, PRINT_INT
	ecall
	
	#-- Terminar
	li a7, EXIT
	ecall
```

### Solución al programa 2

* Fichero **02_bloque.s**:

```asm
#--------------------------------------------------
#-- Funcion bloque(car, lineas)
#--
#-- ENTRADAS:
#--
#--   a0: (car) Caracter a usar en la linea
#--   a1: (lineas) Numero de lineas del bloque
#--
#-- SALIDAS:
#--   Ninguna
#--------------------------------------------------

	.globl bloque

	.text
	
bloque:
	#-- Es una funcion intermedia
	#-- Hay que crear la pila para guardar la direccion de retorno
	addi sp,sp,-16
	
	#-- Guardar la direccion de retorno
	sw ra, 12(sp)
	
	#-- Usamos registros estaticos para no perder la informacion
	#-- al llamar a la funcion linea
	#-- Para cumplir el convenio guardamos estos registros
	#-- en la pila
	sw s0, 0(sp)
	sw s1, 4(sp)
	sw s2, 8(sp)


	mv s0,a0  #-- Guardar el caracter de la linea
	mv s1,a1  #-- Guardar el numero de lineas
	
	#-- Contador de lineas
	li s2,0  
	
bucle:
	#-- Comprobar si se han impreso todas las lineas del bloque
	beq s2,s1,fin
	
	#-- Imprimir la linea
	mv a0,s0
	jal linea
	
	#-- Incrementar contador de linea
	addi s2,s2,1
	
	b bucle

fin:

	#-- Recuperar los registros estáticos para no violar
	#-- el convenio de uso de registros
	lw s0, 0(sp)
	lw s1, 4(sp)
	lw s2, 8(sp)

	#-- Recueprar la direccion de retorno
	lw ra, 12(sp)
	
    #-- Recuperar la pila
	addi sp,sp,16
	ret
```

* Fichero **02_main.s**:

```asm
	#-- Servicios del sistema operativo
	.eqv PRINT_CHAR   11
	.eqv EXIT         10

	.text
	
	#-- Imprimir primer bloque
	li a0, '*'
	li a1, 3
	jal bloque
	
	#-- Imprimir salto de linea
	li a0, '\n'
	li a7, PRINT_CHAR
	ecall
	
	#-- Imprimir segundo bloque
	li a0, 'X'
	li a1, 4
	jal bloque
	
	#-- Terminar
	li a7,EXIT
	ecall
```



## Evaluación

La **evaluación** de los programas se hace en **dos fases**:

* **Funcionalidad** (2.5 ptos): Se comprueba si el programa funciona, y si cumple con las especificaciones (Nombre del fichero correcto, ensablado sin errores, sin errores en tiempo de ejecución, resultado correcto, variables definidas en sus posiciones de memoria especificadas, etc). Esto se hace mediante un **script de test**, que automatiza el proceso  

* **Código** (2.5 ptos): Se inspecciona visualmente cómo está hecho el código: código limpio, claro, con comentarios, instrucciones correctas, fallos de programación, etc...

### TEST automáticos

La comprobación de las especificaciones se hace mediante **programas de test independientes**. Cada apartado se prueba de forma independiente. Si por ejemplo en un apartado me piden que implemente una función, esta se prueba contra un programa principal de prueba (NO el proporcionado por el estudiante). Y al revés, si se pide un programa principal, se prueba contra las funciones correctas (no las proporcionadas por el estudiante). Esto permite determiar si la interfaz implementada es al correcta, así como si se ha violado algún convenio

Para hacer ejecutar los scripts de prueba se deben descomprimir los ficheros test1.zip y test2.zip en el directorio donde están nuestros programas. La estrucutra de directorios será la siguiente:

```
> Mis programas.s
  +-- TEST1
  |   +-- Scripts de prueba para problema 1
  +-- TEST2
      +-- Scripts de prueba para problema 2
```

####  Ficheros a descargar:
* [test1.zip](https://github.com/myTeachingURJC/2019-20-LAB-AO/raw/master/wiki/Examenes/2022-05-06-P3-Lab-Robotica/Programa1/test1.zip)
* [test2.zip](https://github.com/myTeachingURJC/2019-20-LAB-AO/raw/master/wiki/Examenes/2022-05-06-P3-Lab-Robotica/Programa2/test2.zip)

#### Ejemplo

Por ejemplo, supongamos que tenemos los ficheros el programa 1 en la carpeta `programa-1`. Para comprobar el apartado a ejecutamos este comando:

```bash
obijuan@Hoth:~/Examen/Programa-1/TEST1$ bash TEST-a.sh
```

La salida que aparecerá en la pantalla, si el fichero del apartado a es correcto, será similar a esta:

```bash
-----Ejecutando TEST-a-1-----
> ✅️ rars1_5.jar existe
> ✅️ 01_fib.s existe

> ➡️  PROBANDO: 01_fib.s
java -jar rars1_5.jar nc me ic 10000 01_main_TB.s ../01_fib.s

> COMPROBANDO VALORES recibidos
> ✅️ Fib(3)=2. OK!
> ✅️ Convenio OK!
> ✅️ Fib(6)=8. OK!
> ✅️ Convenio OK!
> ✅️ Fib(10)=55. OK!
> ✅️ Convenio OK!

> Salida en consola: 
2
Convenio OK!!
8
Convenio OK!!
55
Convenio OK!!
> Ciclos de ejecución: 407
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