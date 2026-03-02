![](https://github.com/myTeachingURJC/2019-20-LAB-AO/raw/master/wiki/Examenes/2019-12-11-Examen-practicas-ASA2/Portada/Portada.png)

# Examen Parcial 1: 2025-02-24. Robotica

* **Tiempo**: 50 minutos 
* **Descripción**: Examen Parcial 1. Laboratorio. Grado en Ingeniería de Robótica Software
* **Fecha**: 2025/Feb/24
* **Temario**: Sesiones L1-L4
  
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

Escribe un programa en ensamblador del RISC-V que realice un “lamp test” avanzado de un display de siete segmentos.
Las características que ha de cumplir el programa son:

- Se ha de cargar un conjunto de tres palabras en las primeras posiciones de memoria del sistema. El contenido de las palabras debe ser: 0x4F, 0x5B, 0x06
- El test ha de mostrar en el display de siete segmentos las tres palabras cargadas en memoria secuencialmente apagando el display entre las muestras
- A continuación, el test debe iniciar un bucle infinito que encienda y apague consecutivamente todos los segmentos del display.

El programa se ha de entregar con el nombre lamptest.s.
 
Nota: El display de 7 segmentos está mapeado en la memoria principal, en la dirección **0xFFFF0010**

## Solución al programa

* **Fichero**: lamptest.s  (ESPECIFICACION)
```asm
# Probando un display de 7 segmentos
      .eqv RIGHT_DISPLAY 0xFFFF0010
      .eqv LAMP_TEST_ON 0xFF
      .eqv LAMP_TEST_OFF 0x00
      
      .data
      
      #Tres:   01001111
      #dos:    01011011
      #uno:    00000110
seq:  .word 0x4F, 0x5B, 0x06


      .text

      li x5, RIGHT_DISPLAY #Cargando direccion de memoria donde está display 7 segmentos

      la x7, seq    # Carga de direccion de memoria donde están los digitos a imprimir

      # Primera palabra se envia a display      
      lw x8, 0(x7)  
      sw x8, 0(x5)
      
      # Se limpia palabra
      li x6, LAMP_TEST_OFF
      sw x6, 0(x5) #Lamp test off

      # Segunda palabra se envia a display      
      lw x8, 4(x7)
      sw x8, 0(x5)

      li x6, LAMP_TEST_OFF
      sw x6, 0(x5) #Lamp test off

      # Tercera palabra se envia a display      
      lw x8, 8(x7)
      sw x8, 0(x5)

      li x6, LAMP_TEST_OFF
      sw x6, 0(x5) #Lamp test off

bucle:      #encendido y apagado de todos los segmentos del display (en bucle)

      li x6, LAMP_TEST_ON
      sw x6, 0(x5) #Lamp test on

      li x6, LAMP_TEST_OFF
      sw x6, 0(x5) #Lamp test off

      j bucle
      
      li a7, 10
      ecall
```


# Autores

* Juan Ignacio Pérez
* Miguel Ángel de Miguel
* [Juan González-Gómez](https://github.com/Obijuan) (Obijuan)

![](https://raw.githubusercontent.com/myTeachingURJC/2019-20-LAB-AO/master/wiki/Portada/logos-urjc-gsyc-peloto.png)

# Licencia

![](https://github.com/Obijuan/digital-electronics-with-open-FPGAs-tutorial/raw/master/wiki/portada/attribution-share-alike-creative-commons-license.png)

# Enlaces

* [Documentación de la ABI del RISCV](https://github.com/riscv/riscv-elf-psabi-doc/blob/master/riscv-elf.md)
* [Simulador RARS, en github](https://github.com/TheThirdOne/rars)
* [Universidad Rey Juan Carlos de Madrid](https://www.urjc.es/)
* [Escuela Técnica Superior de Ingeniería de Telecomunicaciones (URJC)](https://www.urjc.es/universidad/facultades/escuela-tecnica-superior-de-ingenieria-de-las-telecomunicaciones/content/etsit-escuela-tecnica-superior-de-ingenieria-de-telecomunicacion)