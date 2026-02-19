![](https://github.com/myTeachingURJC/2019-20-LAB-AO/blob/master/wiki/L13/Portada/Portada.svg)

# L16: Biblioteca stdio: Salida a alto nivel

* **Objetivos de la sesión**: 
  * 🚧 TODO 🚧

# Contenido

* [Introducción](#introducci%C3%B3n)  
* [Depuración](#depuraci%C3%B3n)  
  * [Encendido de un LED](#encendido-de-un-led)  
  * [Encendido de varios LEDs](#encendido-de-varios-leds-n%C3%BAmeros-en-binario)  
  * [Depuración mediante consola](#depuraci%C3%B3n-mediante-consola)  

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

La siguiente opción de depuración es utilizar **la consola** a través de la **UART**. Si somos capaces de transmistir **un carácter** (un byte), entonces ya podemos construir **mensajes de texto**, lo que nos ayudará mucho con la tarea de depuración

Las consolas son de caracteres. Nos permiten mostrar caracteres fácilmente... sin embargo, **¿Cómo podemos mostrar números?** ¿Cómo podemos mostrar en la consola el valor de un registro?. Esto **NO es trivial**. Internamente, la información está almacenada en binario. Necesitamos **convertir** estos números binarios en **caracteres**. Así por ejemplo, supongamos que una determinada variable de memoria tiene almacenado el valor `200`. En realidad se trata de 1 byte, que está en binario `11001000`

Para mostrárselo al usuario, hay que convertir este byte en los **3 dígitos** que componen el número en decimal: `200`: el carácter '2' seguido de dos caracteres `0`. Pero también lo podríamos convertir en **8 digitos** en el caso de mostrarlo en binario, o en los dígitos `C8` para mostrarlo en hexadecimal. Al final, el binario 11001000 hay que convertilos a **una cadena**: "110010000" (cadena con dígitos binarios), "C8" (hexadecimal), ó "200" en decimal

![](https://github.com/myTeachingURJC/2019-20-LAB-AO/blob/master/wiki/L16/Intro-01-numeros-consola.svg)  

🚧 TODO 🚧

* Pruebas unitarias
* Depuración --> Una de las primeras cosas es conocer el valor de los registros, o de ciertas posiciones de memoria. También el valor de nuestras variables. Antes de implementar cualquier otra cosa, necesitas implementar la salida, para ayudarnos con la depuración




