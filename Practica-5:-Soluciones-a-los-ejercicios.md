* [Práctica 5](#pr%C3%A1ctica-5)  
  * [Sesión 12](#sesi%C3%B3n-12)
    * [Ejercicio 1](#ejercicio-1)  
    * [Ejercicio 2](#ejercicio-2)  
    * [Ejercicio 3](#ejercicio-3)  
    * [Ejercicio 4](#ejercicio-4)  
    * [Ejercicio 5](#ejercicio-5)  
    * [Ejercicio 6](#ejercicio-6)  
    * [Ejercicio 7](#ejercicio-7)  
    * [Ejercicio 8](#ejercicio-8)  
    * [Ejercicio 9](#ejercicio-9)  
    * [Ejercicio 10](#ejercicio-10)    
* [Autores](#autores)
* [Licencia](#licencia)
* [Enlaces](#enlaces)

## Práctica 5

### Sesión 10

Solución a los ejercicios de la [Sesión de laboratorio L12:5-1](https://github.com/myTeachingURJC/2019-20-LAB-AO/wiki/L12:-Practica-5)

#### Ejercicio 1

```asm
#-- Solución al ejericico 1
#-- Programa principal

	.include "servicios.asm"

	.data
msg:	.string "Introduce numeros enteros positivos:\n"	
msg2:   .string "\nLISTA:\n"
			
	.text
	
	#-- Usamos s0 como puntero de acceso a la lista
	#-- Inicialmente es NULL
	li s0, 0
	
	#-- Imprimir mensaje
	la a0, msg
	li a7, PRINT_STRING
	ecall
	
	#-- Pedir números hasta que se introduzca uno negativo
next:	
	#-- Pedir Numero entero
	li a7, READ_INT
	ecall
	
	#-- Si el a0 < 0, finalizar la introduccion de numeros
	blt a0, zero, fin
	
	#-- Guardar el numero en la lista
	mv a1, a0
	mv a0, s0
	jal create
	
	#-- Guardamos en s0 la cabeza de la lista
	mv s0, a0
	
	#-- repetir
	b next
	
fin:
	#----- Mensaje 2
	la a0, msg2
	li a7, PRINT_STRING
	ecall 
	
	#-- Imprimir la lista
	mv a0, s0
	jal print
	
	#-- Terminar
	li a7, EXIT
	ecall
```

#### Ejercicio 2


#### Ejercicio 3  


#### Ejercicio 4  


#### Ejercicio 5  


#### Ejercicio 6  


#### Ejercicio 7  


#### Ejercicio 8  

#### Ejercicio 9  


#### Ejercicio 10  


# Autores

* [Katia Leal Algara](https://gsyc.urjc.es/~katia/)
* [Juan González-Gómez](https://github.com/Obijuan) (Obijuan)

![](https://raw.githubusercontent.com/myTeachingURJC/2019-20-LAB-AO/master/wiki/Portada/logos-urjc-gsyc-peloto.png)

# Licencia

![](https://github.com/Obijuan/digital-electronics-with-open-FPGAs-tutorial/raw/master/wiki/portada/attribution-share-alike-creative-commons-license.png)

# Enlaces

* [Simulador RARS, en github](https://github.com/TheThirdOne/rars)
* [Universidad Rey Juan Carlos de Madrid](https://www.urjc.es/)
* [Escuela Técnica Superior de Ingeniería de Telecomunicaciones (URJC)](https://www.urjc.es/universidad/facultades/escuela-tecnica-superior-de-ingenieria-de-las-telecomunicaciones/content/etsit-escuela-tecnica-superior-de-ingenieria-de-telecomunicacion)