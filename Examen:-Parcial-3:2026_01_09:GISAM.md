![](https://github.com/myTeachingURJC/2019-20-LAB-AO/raw/master/wiki/Examenes/2019-12-11-Examen-practicas-ASA2/Portada/Portada.png)

# Examen Parcial 3: 2026-1-9. GISAM

* **Tiempo**: 1 hora
* **Descripción**: Examen Parcial 3. Laboratorio. Grado en Ingeniería de Sistemas Audiovisuales y Multimedia
* **Fecha**: 2026/Enero/9
* **Temario**: Sesiones L9,L10
  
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

El examen se ha realizado a través de Aula virtual.
Hay que realizar un programa para el riscv, siguiendo las especificaciones
* Puntuación: 10 puntos
* Tiempo: 1 hora

### Especificaciones

Se deben implementar las siguientes funciones en un RV32I

* Función **hex_digit(n)**:  Recibe como parámetro de entrada un número entre
  0 y 15, y devuelve un carácter con el digito hexadecimal correspondiente ('0' - 'F'). Por ejemplo, hex_digit(5) devuelve el carácter '5' y hex_digit(10) devuelve 'A'

  Esta funcion se debe implementar siguiente este algoritmo:

  1. Si n > 9, saltar al paso 4
	2. Calcular: dig = n + '0	
	3. Saltar al paso 5
	4. Calcular: dig = n - 10 + 'A'
  5. Devolver dig y terminar

* Funcion **print_hex1(n)**: Recibe como parámetro de entrada un número entre 0 y 15 y lo imprime en hexadecimal, colocando el prefijo "0x" delante. Esta función NO retorna ningúna valor. Por ejemplo, print_hex1(5) imprime en la consola "0x5" y print_hex(10) imprime "0xA". NO se imprime ningún salto de línea al final

  La funcion **print_hex1(n)** debe llamar a hex_digit(n) para convertir el numero n a un carácter con el dígito hexadecimal, que es el que se imprime. El pseudo-código de esta función es el siguiente:

  * Imprimir prefijo "0x" en la consola
  * Llamar a hex_digit(n)
  * Imprimir el carácter devuelto
  * Terminar

Finalmente, necesitamos un **programa principal** que imprima los números del 0 al 15 en hexadecimal, llamando a la función print_hex1(n). Cada número se imprime en una linea separada. Este es el resultado que debe aparecer en la consola al ejecutarlo:

![](main.png)

Se pide:

**a)** (3 ptos). Implementar la **función** *hex_digit(n)* en el fichero `hex_digit.s`

**b)** (4 ptos). Implementar la **función**  *print_hex1(n)* en el fichero `print_hex1.s`. Las constantes del sistema operativo utilizadas se deben definir dentro de este fichero

**c)** (3 ptos). Implementar el **programa principal** en el fichero `main.s`. Las constantes del sistema operativo utilizadas se deben definir dentro de este fichero

* Ficheros a entregar:
  * **hex_digit.s**
  * **print_hex1.s**
  * **main.s**

* **NOTA**: No hay ningún fichero externo con las constantes del sistema operativo. Se definen dentro de cada función y programa principal que los necesite. El programa principal debe funcionar sólo con los ficheros entregados, y ninguno más


## Solución

* **Fichero so.s**

```asm

```

* **Fichero max.s**

```asm

```

* **Fichero print_max.s**

```asm


```

## Evaluación

La **evaluación** del programa se hace en **dos fases**:

* **Funcionalidad** (2.5 ptos): Se comprueba si el programa funciona, y si **cumple con las especificaciones** (Nombre del fichero correcto, ensablado sin errores, sin errores en tiempo de ejecución, resultado correcto, variables definidas en sus posiciones de memoria especificadas, etc). Esto se hace mediante un **script de test**, que automatiza el proceso  

* **Código** (2.5 ptos): Se inspecciona visualmente cómo está hecho el código: código limpio, claro, con comentarios, instrucciones correctas, fallos de programación, etc...

### TEST automático

🚧 TODO 🚧  


# Autores

* [Juan González-Gómez](https://github.com/Obijuan) (Obijuan)

![](https://raw.githubusercontent.com/myTeachingURJC/2019-20-LAB-AO/master/wiki/Portada/logos-urjc-gsyc-peloto.png)

# Licencia

![](https://github.com/Obijuan/digital-electronics-with-open-FPGAs-tutorial/raw/master/wiki/portada/attribution-share-alike-creative-commons-license.png)

# Enlaces

* [Documentación de la ABI del RISCV](https://github.com/riscv/riscv-elf-psabi-doc/blob/master/riscv-elf.md)
* [Simulador RARS, en github](https://github.com/TheThirdOne/rars)
* [Universidad Rey Juan Carlos de Madrid](https://www.urjc.es/)
* [Escuela Técnica Superior de Ingeniería de Telecomunicaciones (URJC)](https://www.urjc.es/universidad/facultades/escuela-tecnica-superior-de-ingenieria-de-las-telecomunicaciones/content/etsit-escuela-tecnica-superior-de-ingenieria-de-telecomunicacion)