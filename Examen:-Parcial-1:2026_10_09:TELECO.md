![](https://github.com/myTeachingURJC/2019-20-LAB-AO/raw/master/wiki/Examenes/2019-12-11-Examen-practicas-ASA2/Portada/Portada.png)

# Examen Parcial 1: 2026-10-09. Teleco

* **Tiempo**: 50 minutos 
* **Descripción**: Examen Parcial 1. Laboratorio. Grados de Telecomunicaciones
* **Fecha**: 2026/Oct/09
* **Temario**: Sesiones L1-L4
  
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

Un rayo cósmico ha bloqueado los sistemas de tu nave. Desarrolla un programa en RISC-V para recuperar el comando de reinicio y mostrarlo en el display de control.

Descarga [Reinicio-de-emergencia-enunciado.pdf](https://github.com/myTeachingURJC/2019-20-LAB-AO/blob/master/wiki/Examenes/2026-10-09-P1-Teleco/Reinicio-de-emergencia-enunciado-2.pdf?raw=true), donde encontrarás el enunciado completo y las instrucciones de entrega.


## Solución al programa

* **FICHERO**: reinicio.s  (ESPECIFICACIONES)

```asm
#-- Reinicio de emergencia
#-- Comando recuperado: BOOT, representado como bOOt en el display.
#-- Ejecutar paso a paso con Digital Lab Sim conectado para ver la secuencia.

#-- Dirección del display derecho: cada bit del byte enviado controla
#-- un segmento. Este identificador representa una constante, no una variable.
    .eqv DISP_R 0xFFFF0010

    .data
#-- Cada pareja contiene: valor alterado, corrección que debemos restarle.
#-- Cada .word ocupa 4 bytes; cada pareja ocupa 8 y la tabla completa, 32.
comando:
    .word 0x81, 0x05
    .word 0x49, 0x0A
    .word 0x42, 0x03
    .word 0x80, 0x08

    .text
#-- Guardar las direcciones de lectura y escritura.
#-- x5 apunta al inicio de la tabla; x6 contiene la dirección del display.
#-- Ambos registros mantienen estas direcciones durante todo el programa.
    la x5, comando
    li x6, DISP_R

#-- Primera pareja: recuperar y mostrar b.
#-- Los desplazamientos se expresan en bytes: la segunda palabra empieza
#-- 4 bytes después de la primera. lw carga los datos, sin modificar x5.
    lw x10, 0(x5)       # Valor alterado: 0x81.
    lw x11, 4(x5)      # Corrección: 0x05.

#-- El orden importa: resultado = valor alterado - corrección.
#-- 0x81 - 0x05 = 0x7C: activa los segmentos c, d, e, f y g.
    sub x12, x10, x11

#-- El display necesita un byte: sb escribe los 8 bits inferiores de x12.
#-- El valor enviado es un patrón de segmentos, no un código ASCII.
    sb x12, 0(x6)

#-- Segunda pareja: recuperar y mostrar O.
#-- Empieza en el desplazamiento 8, después de las dos primeras palabras.
#-- Reutilizamos x10, x11 y x12 porque el carácter anterior ya se ha mostrado.
    lw x10, 8(x5)      # Valor alterado: 0x49.
    lw x11, 12(x5)     # Corrección: 0x0A.
    sub x12, x10, x11  # 0x49 - 0x0A = 0x3F: patrón de O.
    sb x12, 0(x6)

#-- Tercera pareja: recuperar y mostrar otra O.
#-- Aunque los datos son distintos, obtenemos el mismo patrón (0x3F).
#-- Esta escritura se ejecuta, pero no cambia la imagen del display.
    lw x10, 16(x5)     # Valor alterado: 0x42.
    lw x11, 20(x5)     # Corrección: 0x03.
    sub x12, x10, x11  # 0x42 - 0x03 = 0x3F: patrón de O.
    sb x12, 0(x6)

#-- Cuarta pareja: recuperar y mostrar t.
#-- La última palabra comienza en el desplazamiento 28 y ocupa hasta el 31.
    lw x10, 24(x5)     # Valor alterado: 0x80.
    lw x11, 28(x5)     # Corrección: 0x08.
    sub x12, x10, x11  # 0x80 - 0x08 = 0x78: activa d, e, f y g.
    sb x12, 0(x6)

#-- Terminar: a7 selecciona el servicio de salida de RARS y ecall lo solicita.
#-- La última escritura deja el patrón de t en el display.
    li a7, 10
    ecall
```

## Evaluación

🚧 TODO 🚧

La **evaluación** del programa se hace en **dos fases**:

* **Funcionalidad** (2.5 ptos): Se comprueba si el programa funciona, y si **cumple con las especificaciones** (Nombre del fichero correcto, ensablado sin errores, sin errores en tiempo de ejecución, resultado correcto, variables definidas en sus posiciones de memoria especificadas, etc). Esto se hace mediante un **script de test**, que automatiza el proceso. Se quitan puntos según los **errores** encontrados:
  * Violación de especificaciones: -0.5
  * Programa no ensambla: -0.5
  * Error en tiempo de ejecución al pasar las pruebas: Runtime error: -0.5
  * Retraso en la entrega: -0.5 
  * No hay segmento de código: -0.5  
  * Variable no contiene el valor correcto: -0.5
  * El programa no termina (-0.5): No se llama al servicio exit del sistema operativo para terminar el programa de forma controlada


* **Código** (2.5 ptos): Se inspecciona visualmente cómo está hecho el código: código limpio, claro, con comentarios, instrucciones correctas, fallos de programación, etc... Se restan puntos por **errores** encontrados en el código:
  * No hay instrucción sw para escribir en variable (-0.5)
  * Registros inicializados con CONSTANTES cuando el enunciado pide leerlos de memoria (variables) (-0.5)
  * Código sin sentido (-0.5): Se ha introducido una instrucción, o directiva, que no tiene relación con el enunciado y no se da una explicación explícita de porqué se ha puesto
  * Comentario contradictorio (-0.5): La instrucción hace una cosa, pero en los comentarios se indica otra distinta
  * Comentarios no coherentes (-0.5): Se indica algo en los comentarios que no tiene nada que ver con el código que se está escribiendo
  * Uso de un registro NO inicializado (-0.5)
  * Violacion de especificaciones (-0.5)
  * Dato inventado (-0.5). El código añade algo, o supone algo que no tiene sentido según lo que dice el enunciado
  * Error en calculos (-0.5)
  * No hay comentarios, o son muy escasos (-0.5)



# Autores
* Jesús Antonio García-Parrado Alameda

![](https://raw.githubusercontent.com/myTeachingURJC/2019-20-LAB-AO/master/wiki/Portada/logos-urjc-gsyc-peloto.png)

# Licencia

![](https://github.com/Obijuan/digital-electronics-with-open-FPGAs-tutorial/raw/master/wiki/portada/attribution-share-alike-creative-commons-license.png)

# Enlaces

* [Arquitbot](https://github.com/Obijuan/arquibot)  
* [Documentación de la ABI del RISCV](https://github.com/riscv/riscv-elf-psabi-doc/blob/master/riscv-elf.md)
* [Simulador RARS, en github](https://github.com/TheThirdOne/rars)
* [Universidad Rey Juan Carlos de Madrid](https://www.urjc.es/)
* [Escuela Técnica Superior de Ingeniería de Telecomunicaciones (URJC)](https://www.urjc.es/universidad/facultades/escuela-tecnica-superior-de-ingenieria-de-las-telecomunicaciones/content/etsit-escuela-tecnica-superior-de-ingenieria-de-telecomunicacion)