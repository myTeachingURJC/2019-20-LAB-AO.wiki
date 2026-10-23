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


La **evaluación del programa** se realiza en **dos fases**, con una puntuación máxima de **5 puntos**.

Cada criterio incumplido supone una penalización de **0,5 puntos**, aplicada una sola vez aunque el error se repita. La puntuación mínima de cada fase es **0 puntos**.

### Funcionalidad (2,5 puntos)

Se comprueba que el programa ensambla, se ejecuta correctamente y cumple las especificaciones del enunciado. Un **script de test** automatiza parte de estas comprobaciones; el resultado se completa mediante revisión docente.

| Código | Criterio de penalización | Descuento |
| --- | --- | --- |
| **F01** | **Nombre del fichero incorrecto:** la entrega debe llamarse `reinicio.s`. | −0,5 |
| **F02** | **El programa no ensambla:** contiene errores que impiden generar el programa ejecutable. | −0,5 |
| **F03** | **Falta el segmento de código:** no incluye la directiva `.text`. | −0,5 |
| **F04** | **Error en tiempo de ejecución:** el simulador interrumpe el programa por un acceso inválido a memoria u otro error. | −0,5 |
| **F05** | **Secuencia incorrecta o incompleta:** no envía al display derecho los cuatro patrones esperados, en orden: `0x7C`, `0x3F`, `0x3F`, `0x78`. Las dos O requieren dos escrituras, aunque el display mantenga su aspecto. | −0,5 |
| **F06** | **No termina de forma controlada:** no alcanza una llamada al servicio EXIT (`li a7, 10` y `ecall`). | −0,5 |
| **F07** | **Entrega fuera de plazo:** según la información registrada en Aula Virtual. | −0,5 |

### Código (2,5 puntos)

Se revisa el código fuente para comprobar el uso de los datos, las instrucciones y los registros, así como la claridad y coherencia de los comentarios.

| Código | Criterio de penalización | Descuento |
| --- | --- | --- |
| **C01** | **Datos incorrectos o incompletos:** modifica u omite datos de la tabla `comando`, altera su orden o incumple su definición mediante palabras `.word`. | −0,5 |
| **C02** | **Constante del display incorrecta:** no define mediante `.eqv` el identificador `DISP_R` con el valor `0xFFFF0010`. | −0,5 |
| **C03** | **Constantes en lugar de lecturas de memoria:** introduce directamente valores que el enunciado exige obtener de la tabla. | −0,5 |
| **C04** | **Lecturas incorrectas o incompletas:** utiliza direcciones, desplazamientos o parejas incorrectos; pierde valores necesarios; o sobrescribe el puntero y después lo reutiliza para leer. | −0,5 |
| **C05** | **Cálculo incorrecto o incumplimiento de la operación exigida:** no utiliza `sub`, invierte los operandos u omite alguna resta. Debe calcular el valor alterado menos la corrección. | −0,5 |
| **C06** | **Escrituras incorrectas o incompletas:** no utiliza `sb`, omite alguna escritura, envía un registro equivocado o utiliza una dirección distinta de la del display derecho. | −0,5 |
| **C07** | **Uso de bucles o saltos condicionales:** incumple la restricción del enunciado. | −0,5 |
| **C08** | **Uso de registros sin inicializar:** emplea un registro como dato o dirección sin haberle asignado previamente el valor necesario. | −0,5 |
| **C09** | **Código sin relación con el ejercicio:** añade instrucciones, directivas u operaciones ajenas a lo solicitado, sin una justificación explícita. | −0,5 |
| **C10** | **Comentarios contradictorios o incoherentes:** describen una operación distinta de la realizada o muestran una interpretación incorrecta del código. Las erratas aisladas se señalan como observaciones cuando el resto permite entender correctamente la solución. | −0,5 |
| **C11** | **Comentarios ausentes o muy escasos:** no permiten seguir las principales fases de la solución. | −0,5 |
| **C12** | **Comando recuperado ausente, incorrecto o incompleto:** falta identificar `BOOT` o `bOOt` en un comentario. Se aceptan representaciones reconocibles de los caracteres o descripciones correctas de sus segmentos. | −0,5 |

### Aplicación de los criterios

- **Se distinguen el funcionamiento y la implementación.** Un resultado incorrecto puede suponer F05 y, además, el criterio de código que explica su causa, como C05 o C06.
- **Se evitan penalizaciones redundantes dentro de la revisión del código.** Un mismo defecto no se cuenta bajo varios criterios que describan la misma causa.
- **Si el programa no ensambla**, no se añaden errores de ejecución, de resultado o de terminación que no se hayan podido comprobar. Sí se revisan los defectos visibles en el código.
- **Si ocurre un error de ejecución**, no se penaliza automáticamente también la falta de EXIT. Una secuencia parcial requiere revisión antes de aplicar F05.
- **El comentario del comando no añade otra penalización cuando su error refleja directamente un cálculo o una salida incorrectos ya penalizados.** Cuando el programa muestra correctamente la secuencia, pero el comentario no identifica el comando, se aplica C12.
- **La ausencia total de comentarios se penaliza mediante C11**, sin añadir C12 por esa misma ausencia.
- **Los comentarios suficientes pueden explicar el programa por bloques.** No es necesario comentar cada instrucción ni repetir la misma explicación en las cuatro parejas.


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