![](https://github.com/myTeachingURJC/2019-20-LAB-AO/blob/master/wiki/L13/Portada/Portada.svg)

# L16: Biblioteca stdio: Salida a alto nivel

* **Objetivos de la sesión**: 
  * 🚧 TODO 🚧

# Contenido

* [Introducción](#introducci%C3%B3n)  

🚧 TODO 🚧

# Introducción

En la [sesión anterior](https://github.com/myTeachingURJC/2019-20-LAB-AO/wiki/L15:-Practica-6%E2%80%903) vimos cómo funciona la entrada/salida a **bajo nivel**, a través de una **UART**, y cómo al final nos proporciona dos funciones de interfaz: *putchar()* y *getchar()* para realizar la entrada/salida de un carácter. Los **caracteres** son la base de la comunicación hombre-máquina

También vimos cómo implementar la función *puts()*, de **alto nivel**, para imprimir una cadena de caracteres en la pantalla. Esta función la situamos en una biblioteca denominada **stdio.s**

En esta sesión ampliaremos la **biblioteca stdio.s** para imprimir **números** en diferentes bases: unario, binario, octal, decimal y hexadecimal. Todas estas funciones son de alto nivel y en última instancia tienen que llamar a *putchar()*. Nos centraremos únicamente en **la salida**

Nuestra misión es **implementar desde cero** todo el software para convertir un computador RISCV en una herramienta útil. Cuando trabajos en **sistemas reales**, todos las bibliotecas de entrada/salidas nos las proporciona el **fabricante**. Nuestro interés es **crearlas nosotros mismos**, desde cero, para comprenderlas perfectamente

# Depuración

🚧 TODO 🚧

* Pruebas unitarias
* Depuración --> Una de las primeras cosas es conocer el valor de los registros, o de ciertas posiciones de memoria. También el valor de nuestras variables. Antes de implementar cualquier otra cosa, necesitas implementar la salida, para ayudarnos con la depuración




