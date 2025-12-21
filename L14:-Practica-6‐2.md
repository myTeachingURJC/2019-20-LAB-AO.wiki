![](https://github.com/myTeachingURJC/2019-20-LAB-AO/blob/master/wiki/L13/Portada/Portada.svg)

# L14: Macros

* **Objetivos de la sesión**:  
🚧 TODO 🚧

# Contenido

* [Introducción](#introducci%C3%B3n)  
🚧 TODO 🚧

# Introducción

🚧 TODO 🚧

# Primer ejemplo

Vamos a comenzar con una versión del programa **Hola mundo**, que imprime una cadena en la consola y termina. Este programa ya lo conocemos y tenemos totalmente controlado

```asm
	.include "servicios.s"

	.data
msg:	.string "Esto es una prueba"

	.text
	#-- Imprimir mensaje
	la a0, msg
	li a7, PRINT_STRING
	ecall
	
	#-- Terminar
	li a7, EXIT
	ecall
```




