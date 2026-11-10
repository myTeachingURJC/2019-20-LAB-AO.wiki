![](https://github.com/myTeachingURJC/2019-20-LAB-AO/raw/master/wiki/Examenes/2019-12-11-Examen-practicas-ASA2/Portada/Portada.png)

# Examen Parcial 1: 2026-10-28. Ciencia e Ingeniería de Datos

* **Tiempo**: 50 minutos 
* **Descripción**: Examen Parcial 1. Laboratorio. Grado de Ciencia e Ingeniería de Datos
* **Fecha**: 2026/Octubre/28
* **Temario**: Sesiones L1, L2, L3 y L4
  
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
* Las respuesats incorrectas restan un 33% del valor de la pregunta
* Solución disponible en Aula virtual

### Programa (5 ptos)

Enunciado

El objetivo de este ejercicio es desarrollar un programa en lenguaje ensamblador para el simulador RARS que realice un efecto de barrido de izquierda a derecha tal y como se muestra en la siguiente imagen.

<img width="365" height="298" alt="Screencast from 2026-10-20 11-50-48" src="https://github.com/user-attachments/assets/72e9ccf5-753a-4e5a-9fc0-3f4b7371a805" />

Para ello, deberás hacer lo siguiente:

1. Calcular el valor que falta

El programa debe partir de la siguiente declaración en memoria dentro del segmento de datos (copia y pégala en tu programa): 

```asm
    .data
nums:
    .word 48, XX, 6, 128
```

    Observa la siguiente imagen y calcula el valor necesario para encender exactamente esos segmentos en el visualizador. Debes sustituir XX en tu código por el número calculado.

<img width="63" height="111" alt="Screenshot from 2026-10-20 12-20-51" src="https://github.com/user-attachments/assets/316a19ca-4773-4cf1-831c-9b536e3f026b" />


2. Lectura de los valores:

    Recorre los valores almacenados en memoria y guárdalos en tu banco de registros

3. Muestra los valores por los displays de la siguiente manera:

    - Muestra secuencialmente los 4 valores leídos por el display izquierdo.
    - Apaga el display izquierdo
    - Muestra secuencialmente los 4 valores leídos por el display derecho.
    - Apaga el display derecho

4. Finalización limpia:

    El programa debe concluir su ejecución de forma adecuada

**Bonificación** (Bonus)

Se otorgará una puntuación adicional si el programa cumple todos los requisitos anteriores empleando 20 instrucciones básicas o menos. 


## Solución al programa

Como siempre ocurre al programar, existen **infinitas soluciones**. Pero en todas ellas se debe **respetar la especificación**

Este es el contenido del programa:

```asm
# Barrido de izquierda a derecha en los displays de 7 segmentos (Digital Lab Sim)
# Display derecho:   0xFFFF0010
# Display izquierdo: 0xFFFF0011

    .data
nums:
    .word 48, 73, 6, 128  # El número que faltaba era el 73 -> a,g,d

    .text
main:
    # --- Lectura de los valores en registros ---
    la   t0, nums            # dirección del vector
    lw   s0, 0(t0)           # 48  -> e,f
    lw   s1, 4(t0)           # 73  -> a,g,d
    lw   s2, 8(t0)           # 6   -> b,c
    lw   s3, 12(t0)          # 128 -> dp

    li  t1, 0xFFFF0010       # t1 = 0xFFFF0000 (base de los displays)

    # --- Display izquierdo ---
    sb   s0, 1(t1)
    sb   s1, 1(t1)
    sb   s2, 1(t1)
    sb   s3, 1(t1)
    sb   zero, 1(t1)      # apagar display izquierdo

    # --- Display derecho ---
    sb   s0, 0(t1)
    sb   s1, 0(t1)
    sb   s2, 0(t1)
    sb   s3, 0(t1)
    sb   zero, 0(t1)      # apagar display derecho

    # --- Finalización limpia ---
    li   a7, 10              # syscall exit
    ecall
```


# Autores

* Miguel Ángel de Miguel
* Julio Vega

# Licencia

![](https://github.com/Obijuan/digital-electronics-with-open-FPGAs-tutorial/raw/master/wiki/portada/attribution-share-alike-creative-commons-license.png)

# Enlaces

* [Documentación de la ABI del RISCV](https://github.com/riscv/riscv-elf-psabi-doc/blob/master/riscv-elf.md)
* [Simulador RARS, en github](https://github.com/TheThirdOne/rars)
* [Universidad Rey Juan Carlos de Madrid](https://www.urjc.es/)
* [Escuela Técnica Superior de Ingeniería de Telecomunicaciones (URJC)](https://www.urjc.es/universidad/facultades/escuela-tecnica-superior-de-ingenieria-de-las-telecomunicaciones/content/etsit-escuela-tecnica-superior-de-ingenieria-de-telecomunicacion)