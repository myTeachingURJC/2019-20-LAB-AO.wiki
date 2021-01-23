![](https://github.com/myTeachingURJC/2019-20-LAB-AO/raw/master/wiki/Examenes/2019-12-11-Examen-practicas-ASA2/Portada/Portada.png)

# Examen convocatoria ordinaria: 2021-01-21. GISAM

* **Tiempo**: 2h 
* **Objetivo**:
  *  Resolver el problema de examen de la convocatoria ordinadira de GISAM, con fecha 21/Enero/2021
  
## Contenido

* [Enunciado](#enunciado)  
* [Solución comentada](#soluci%C3%B3n-comentada)  
  * [Pregunta 1: Función max(a,b)](#pregunta-1-funci%C3%B3n-maxab)  
* [Autores](#autores)
* [Licencia](#licencia)
* [Enlaces](#enlaces)

## Enunciado

* Aquí está disponible el [Enunciado en PDF](https://github.com/myTeachingURJC/2019-20-LAB-AO/raw/master/wiki/Examenes/2021-01-21-Examen-practicas-ASA2/2021-01-21-exam1-Enunciado.pdf)
* Esta es las plantilla proporcionada: [Plantilla.zip](https://github.com/myTeachingURJC/2019-20-LAB-AO/raw/master/wiki/Examenes/2021-01-21-Examen-practicas-ASA2/Plantilla/Plantilla.zip). Contiene los ficheros que hay que entregar

## Solución comentada

**Antes** de empezar a implementar las funciones y programas pedidos hay que dar un **vistazo general** y hacerse un **mapa de la situación**. Pensar sobre ello. Determinar las **relaciones** que hay entre las funciones que nos piden. Quién hace qué. Quién llama a quién. Quien imprime en la consola y quién no. Esto nos aclarará muchas dudas. Y nos ayudará a NO cometer errores de violaciones de especificaciones (Si me piden explícitamente que en un programa principal se imprima un mensaje en la consola, y lo imprimimos desde una función, seá un error grave de violación de especificaciones). Recordad que no se puede programar lo que uno quiera, sino lo que le especifiquen. Si algo no está especificado, entonces tendremos que tomar una decisión, usando el sentido común del ingeniero. Nosotros somos los ingenieros, y nosotros tenemos que resolver los problemas

![](https://github.com/myTeachingURJC/2019-20-LAB-AO/raw/master/wiki/Examenes/2021-01-21-Examen-practicas-ASA2/solucion/mapa.png)

En total hay **6 elementos**. Tres de ellos son **programas principales**, y tres son **funciones**, de las cuales hay **2 funciones hoja** y **1** es una **función intermedia**

Así por ejemplo, desde el programa principal del **ichero test_pesomax.s** hay que llamar a la **función pesomax()** y por la especificación sabemos que esta función debe llamar a su vez a las funciones **peso()** y **max()**

Una vez que tenemos esto claro, ya podemos empezar a implementar todo lo que nos piden

### Pregunta 1: Función max(a,b)



TODO

Los **cuatro ficheros** pedidos son los siguientes:

* **Fichero len.s**

```asm
#------------------------------------------------------------------
#- SUBRUTINA: len(cad)
#-- Calcular la longitud de una cadena
#-- Como final de cadena se usa \0 y \n
#-- ENTRADAS:
#--    a0: Puntero a la cadena
#-- SALIDAS:
#--    a0: Longitud de la cadena
#------------------------------------------------------------------

	.globl len
	
	.text
	
len:

	#-- Es una subrutina hoja: no hace falta guardar la direccion de retorno
	#-- en la pila (ya está en ra)
	
	#-- Usamos t0 como contador de caracteres
	li t0, 0
	
bucle:
	#-- Leer el caracter
	lb t1, 0(a0)
	
	#-- Si es 0 terminar
	beq t1, zero, fin
	
	#-- Si es '\n', terminar
	li t2, '\n'
	beq t1, t2, fin
	
	#-- Es un caracter diferente de 0 y '\n'
	#-- Incrementar el contador de caracteres
	addi t0, t0, 1
	
	#-- Apuntar al siguiente caracter
	addi a0, a0, 1
	
	#-- Repetir
	b bucle

fin:
	#-- Devolver la longitud de la cadena por a0
	mv a0, t0

	ret
```

* **Fichero reverse.s**

```asm
#-------------------------------------------------------
#--  SUBRUTINA: Reverse(cad)
#--  
#--  ENTRADA:
#--   a0: Puntero a la cadena a imprimir al reves
#--
#--  SALIDAS:
#--   Ninguna
#-------------------------------------------------------

	.eqv PRINT_CHAR 11

	.globl reverse

	.text
	
reverse:  

	#-- Ultimo nivel: Si la cadena es "'\n'" o "" 
	lb t0, 0(a0)      ### DEBUG: REVERSE
	beq t0, zero, terminar
	
	li t1, '\n'
	beq t0, t1, terminar
	
	#------- Algoritmo recursivo
	
	#-- Es necesario crear la pila
	addi sp, sp, -16
	
	#-- Guardar la direccion de retonro
	sw ra, 12(sp)


	#-- Guardar el puntero a la cadena actual, para no
	#-- perderlo al llamar a reverse
	sw a0, 8(sp)

	#-- Obtener la subcadena
	addi a0, a0, 1
	
	#-- Imprimir la subcadena al reves
	jal reverse
	

	#-- Recuperar puntero de la pila
	lw a0, 8(sp)
		
	#-- Imprimir el primer caracter
	lb a0, 0(a0)
	li a7, PRINT_CHAR
	ecall

	#-- Recuperar la direccion de retorno
	lw ra, 12(sp)
	
	#-- Liberar la pila
	addi sp, sp, 16

	b fin

	#-- Ultimo nivel
terminar:
        #-- Aqui llega en el ultimo nivel
        #-- ESta es una instruccion nula, que se usa para poner un breakpoint
        #-- y saber el valor del sp en este último nivel
        addi zero, zero, 0  #--- ULTIMO NIVEL
        #-- El valor del sp es: 0x7fffefac
fin:
	#-- Imprimir la cadena 

	ret
```

* **Fichero procesar.s**

```asm
#-------------------------------------------------------------------------
#-- SUBRUTINA: Procesar(cad)
#--
#-- Imprimir a longitud de la cadena y la cadena al revés
#-- Para obtener la longitud se invoca a la funcion len()
#-- Para imprimir del revés se llama a la función reverse()
#--
#--  ENTRADAS:
#--    a0: Puntero a la cadena a procesar
#--
#--  SALIDAS:
#--    Ninguna
#------------------------------------------------------------------------

	.globl procesar

	.eqv PRINT_STRING  4
	.eqv PRINT_INT     1

	.data
msg1:   .string "\nLongitud cadena: "
msg2:   .string "\nCadena invertida: "
	.text
	
procesar:

	#-- Es una funcion intermedia
	#-- Hay que crear la pila para guardar la direccion de retorno
	addi sp, sp, -16

	#-- Guardar la direccion de retorno
	sw ra, 12(sp)
	
	#-- Almacenar la direccion de la cadena para no perderla
	sw a0, 8(sp)
    	
    	#---- Imprimir mensaje 1
    	la a0, msg1
    	li a7, PRINT_STRING
    	ecall
    	
    	#------ Calcular la longitud de la cadena, llamandando a la funcion len()
    	lw a0, 8(sp)
    	jal len
    	
    	#-- Imprimir la longitud
    	li a7, PRINT_INT
    	ecall
    	
    	#--- Imprimir mensaje 2
    	la a0, msg2
    	li a7, PRINT_STRING
    	ecall
    	
    	#-- Recuperar el puntero de la cadena
    	lw a0, 8(sp)
    	
    	#-- Imprimir la cadena invertida
    	jal reverse

	#-- Recuperar la direccion de retorno
	lw ra, 12(sp)
	
	#-- Liberar la pila
	addi sp, sp, 16

	ret
```

* Fichero: **main.s**

```asm
#----- PROGRAMA PRINCIPAL

         #-- Servicios del sistema operativo
         .eqv EXIT          10
         .eqv PRINT_STRING  4
         .eqv READ_STRING   8
         .eqv MAX 100
    
         .data
msg1:    .string "\n\nIntroduce cadena: "        
cad:     .space MAX
        
    .text

    #-- Repetir el bucle hasta que se introduzca la cadena nula "\n"
    #-- (Pulsar enter sin introducir nada)
    
bucle:        
    #-- Imprimir mensaje 1
    la a0, msg1
    li a7, PRINT_STRING
    ecall 
    
    #-- Pedir cadena al usuario
    la a0, cad
    li a1, MAX
    li a7, READ_STRING
    ecall
    
    #-- Si el primer caracter es '\n' terminar
    lb t0, 0(a0)
    li t1, '\n'
    beq t0, t1, fin 
    
    #-- Llamar a la funcion de procesar
    la a0, cad
    jal procesar
            
    #-- Repetir
    b bucle
    
fin:    
    
    #--- Terminar
    li a7, EXIT
    ecall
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