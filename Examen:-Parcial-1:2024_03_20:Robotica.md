![](https://github.com/myTeachingURJC/2019-20-LAB-AO/raw/master/wiki/Examenes/2019-12-11-Examen-practicas-ASA2/Portada/Portada.png)

# Examen Parcial 2: 2024-03-20. Robotica

* **Tiempo**: 50 minutos 
* **Descripción**: Examen Parcial 2. Laboratorio. Grado en Ingeniería de Robótica Software
* **Fecha**: 2024/Marzo/20
* **Temario**: Sesiones L5,L6 y L7
  
## Contenido

* [Enunciado](#enunciado)  
  * [Test (5 Ptos)](#test-5-ptos)  
  * [Programa (5 Ptos)](#programa-5-ptos)  
* [Solución al programa](#soluci%C3%B3n-al-programa)  
* [Evaluación](#evaluaci%C3%B3n)  
  * [Test automático](#test-autom%C3%A1tico)  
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

Escribe un programa en ensamblador del RISC-V, en un fichero llamado `cuenta.s`, que pida al usuario de la aplicación dos números enteros:

```
Primer numero: <input>
Segundo numero: <input>
```

La lógica de la aplicación será la siguiente: 
* En el caso de que sea el mismo número, la aplicación deberá imprimir el mensaje "Iguales" en una línea
* En el caso de que el segundo número sea mayor que el primero, se imprimirá a continuación en una nueva línea un mensaje que diga: "Cuenta hacia delante" y en la siguiente línea la secuencia de números desde el primero hasta el segundo ambos incluidos separados por espacios.
* En el caso contrario en el que el segundo es menor que el primero, se imprimirá un mensaje en una nueva línea que diga: "Cuenta atrás" y en la siguiente línea la secuencia de números desde el primero hasta el segundo, ambos incluidos,  separados por espacios.

Ejemplo de tres ejecuciones consecutivas en RARS:

![](https://github.com/myTeachingURJC/2019-20-LAB-AO/blob/master/wiki/Examenes/2024-03-20-P2-Robotica/pantallazo.png)  

#### Bonus

El programa completo debe ocupar menos de 52 instrucciones

**NOTA**: Define todas las constantes de los servicios del sistema operativo dentro del propio fichero `cuenta.s`

## Solución al programa

Como siempre ocurre al programar, existen **infinitas soluciones**. Pero en todas ellas se debe **respetar la especificación**

Este es el contenido del fichero **cuenta.s**:

 ```asm

```

TODO

Además este programa tiene **13 instrucciones**. Se cumple el BONUS! (13 < 16)


## Evaluación

La **evaluación** del programa se hace en **dos fases**:

* **Funcionalidad** (2.5 ptos): Se comprueba si el programa funciona, y si cumple con las especificaciones (Nombre del fichero correcto, ensablado sin errores, sin errores en tiempo de ejecución, resultado correcto, variables definidas en sus posiciones de memoria especificadas, etc). Esto se hace mediante un **script de test**, que automatiza el proceso  

* **Código** (2.5 ptos): Se inspecciona visualmente cómo está hecho el código: código limpio, claro, con comentarios, instrucciones correctas, fallos de programación, etc...

### TEST automático

TODO

# Autores

* Juan Ignacio Pérez

![](https://raw.githubusercontent.com/myTeachingURJC/2019-20-LAB-AO/master/wiki/Portada/logos-urjc-gsyc-peloto.png)

# Licencia

![](https://github.com/Obijuan/digital-electronics-with-open-FPGAs-tutorial/raw/master/wiki/portada/attribution-share-alike-creative-commons-license.png)

# Enlaces

* [Documentación de la ABI del RISCV](https://github.com/riscv/riscv-elf-psabi-doc/blob/master/riscv-elf.md)
* [Simulador RARS, en github](https://github.com/TheThirdOne/rars)
* [Universidad Rey Juan Carlos de Madrid](https://www.urjc.es/)
* [Escuela Técnica Superior de Ingeniería de Telecomunicaciones (URJC)](https://www.urjc.es/universidad/facultades/escuela-tecnica-superior-de-ingenieria-de-las-telecomunicaciones/content/etsit-escuela-tecnica-superior-de-ingenieria-de-telecomunicacion)