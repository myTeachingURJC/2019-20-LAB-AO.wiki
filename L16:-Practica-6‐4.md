![](https://github.com/myTeachingURJC/2019-20-LAB-AO/blob/master/wiki/L13/Portada/Portada.svg)

# L16: Biblioteca stdio: Salida a alto nivel

* **Objetivos de la sesión**: 
  * 🚧 TODO 🚧

# Contenido

* [Introducción](#introducci%C3%B3n)  
* [Depuración](#depuraci%C3%B3n)  
  * [Encendido de un LED](#encendido-de-un-led)  
  * [Encendido de varios LEDs](#encendido-de-varios-leds-n%C3%BAmeros-en-binario)  

🚧 TODO 🚧

# Introducción

En la [sesión anterior](https://github.com/myTeachingURJC/2019-20-LAB-AO/wiki/L15:-Practica-6%E2%80%903) vimos cómo funciona la entrada/salida a **bajo nivel**, a través de una **UART**, y cómo al final nos proporciona dos funciones de interfaz: *putchar()* y *getchar()* para realizar la entrada/salida de un carácter. Los **caracteres** son la base de la comunicación hombre-máquina

También vimos cómo implementar la función *puts()*, de **alto nivel**, para imprimir una cadena de caracteres en la pantalla. Esta función la situamos en una biblioteca denominada **stdio.s**

En esta sesión ampliaremos la **biblioteca stdio.s** para imprimir **números** en diferentes bases: unario, binario, octal, decimal y hexadecimal. Todas estas funciones son de alto nivel y en última instancia tienen que llamar a *putchar()*. Nos centraremos únicamente en **la salida**

Nuestra misión es **implementar desde cero** todo el software para convertir un computador RISCV en una herramienta útil. Cuando trabajos en **sistemas reales**, todos las bibliotecas de entrada/salidas nos las proporciona el **fabricante**. Nuestro interés es **crearlas nosotros mismos**, desde cero, para comprenderlas perfectamente

# Depuración

Supongamos que estamos programando un **sistema desde cero**, basado en el RISCV, por ejemplo una **raspberry pi pico 2**. Una de las primeras cosas que hay que implementar es la comunicación mínima con el exterior para indicar que **estamos vivos**. Necesitamos una confirmación de que nuestro software se está ejecutando, y que, por tanto, el hardware está funcionando. Esto típicamente se realiza mediante **el encendido de un LED**

## Encendido de un LED

Esta es la forma más básica de **depuración**. Una vez que somos capaces de encender un LED, ya podemos saber qué parte de nuestro código se ha ejecutado, y cuáles no. También podemos hacer que parpadee a diferentes frecuencas para indicas diferentes situaciones. Para encender un LED ya sabemos que basta con conocer la dirección del puerto se salida y escribir un valor en ella

## Encendido de varios LEDs: Números en binario

Sin embargo, con un LED nuestra **capacidad de depuración** es todavía **muy limitada**. Si queremos saber el valor de un registro, o de una variable, necesitamos **varios LEDs**. Típicamente los LEDs se conectan a un **puerto de salida de 8 bits**, por lo que podemos conocer el valor de un **byte** en **binario**

## Depuración mediante consola

Utilizar 8 LEDs es todavía muy limitado. Sólo podemos observar valores de 8 bits en binario. Tanto los registros como las direcciones son de 32-bits, por lo que se queda corto. Podríamos conectar 32 LEDs. Sin embargo en la mayoría de sistemas empotrados no hay suficientes pines libres para esto



🚧 TODO 🚧

* Pruebas unitarias
* Depuración --> Una de las primeras cosas es conocer el valor de los registros, o de ciertas posiciones de memoria. También el valor de nuestras variables. Antes de implementar cualquier otra cosa, necesitas implementar la salida, para ayudarnos con la depuración




