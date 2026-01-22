![](https://github.com/myTeachingURJC/2019-20-LAB-AO/raw/master/wiki/Examenes/2019-12-11-Examen-practicas-ASA2/Portada/Portada.png)

# Examen Parcial 3: 2026-01-21. Teleco

* **Tiempo**: 50 minutos 
* **Descripción**: Examen Parcial 3. Laboratorio. Grados de Telecomunicaciones
* **Fecha**: 2026/Enero/21
* **Temario**: Sesiones L9,L10,L11
  
## Contenido

* [Enunciado](#enunciado)  
  * [Programa (5 Ptos)](#programa-5-ptos)  
* [Solución al programa](#soluci%C3%B3n-al-programa)  
* [Evaluación](#evaluaci%C3%B3n)  
  * [Test automático](#test-autom%C3%A1tico)  
* [Autores](#autores)
* [Licencia](#licencia)
* [Enlaces](#enlaces)

## Enunciado

El examen se ha realizado a través de Aula virtual

### Programa (10 ptos)

#### Especificaciones

Implementar las 2 siguientes funciones y el programa principal en ensamblador de un RV32I

* Función **cadbin(cad, n)**: Convertir el número entero **n** a binario. El parámetro cad contiene la dirección de la cadena donde depositar el número binario calculado. Por ejemplo, la llamada a cadbin(cad, 255) deposita en la direccion indicada en cad los siguientes caracteres: "11111111". La llamada a cadbin(cad, 2) obtiene la cadena "00000010"

  Esta función se debe implementar siguiendo **al pie de la letra** este algoritmo:
	
	* Paso 1: Inicializar el contador de digitos: cont=8
	* Paso 2: Si cont es 0, saltar al paso 12 (fin) 
	* Paso 3: Si n >= 128 salta al paso 6
	* Paso 4: Almacenar el caracter '0' en la posicion actual de la cadena
	* Paso 5: Saltar al paso 8
  * Paso_6: Almacenar el caracter '1' en la posicion actual de la cadena (cad)
	* Paso_7: n = n - 128
	* Paso 8: Apuntar al siguiente caracter de la cadena (cad = cad + 1)
	* Paso 9: n = n + n
  * Paso 10: cont = cont - 1
	* Paso 11: Saltar al paso 2
  * Paso 12: Fin


* Función **print_bin(n)**: Imprimir en la consola un número binario de 8 dígitos. Esta función recibe como parámetro el número n y lo imprime en la consola en binario, colocando delante el prefijo "0b". La implementación de la función se debe hacer siguiendo este pseudo-codigo:

  * Reserva en el segmento de datos una cadena (cad) con espacio para 10 caracteres
  * Imprimir el prefijo "0b"
  * Llamar a cadbin(cad, n) para obtener la cadena con el numero n convertido a binario
  * Imprimir la cadena cad llamando al servicio PRINT_STRING del sistema operativo
  * Retornar

* **Programa principal**. Debe imprimir los números binarios del 0 al 15, uno por línea, utilizando un bucle. En cada pasada del bucle debe llamar a la función print_bin() para imprimir el número correspondiente en binario. La implementación se debe realizar siguiente este pseudo-codigo:

  1. Inicializar contador a 0. cont = 0
  2. Cuando cont es 16, terminar
  3. Llamar a la funcion print_bin(cont), para imprimir en binario el valor actual del contador
  4. Imprimir un salto de linea
  5. Incrementar contador
  6. Repetir desde el punto 2

En este pantallazo se muestra su salida al ejecutarlo:

![](main.png)


Se pide:

**a)** (4 ptos). Implementar la **función** *cadbin(cad, n)* en el fichero `cadbin.s`

**b)** (3 ptos). Implementar la **función**  *print_bin(n)* en el fichero `print_bin.s`. Las constantes del sistema operativo utilizadas se deben definir dentro de este fichero

**c)** (3 ptos). Implementar el **programa principal** en el fichero `main.s`. Las constantes del sistema operativo utilizadas se deben definir dentro de este fichero

* Ficheros a entregar:
  * **cadbin.s**
  * **print_bin.s**
  * **main.s**

* **NOTA**: No hay ningún fichero externo con las constantes del sistema operativo. Se definen dentro de cada función y programa principal que los necesite. El programa principal debe funcionar sólo con los ficheros entregados, y ninguno más


## Solución al programa

* Fichero **cabin.s**:

```asm

```

* Fichero **print_bin.s**:

```asm

```

* Fichero **main.s**:

```asm

```

## Evaluación

La **evaluación** del programa se hace en **dos fases**:

* **Funcionalidad** (2.5 ptos): Se comprueba si el programa funciona, y si **cumple con las especificaciones** (Nombre del fichero correcto, ensablado sin errores, sin errores en tiempo de ejecución, resultado correcto, variables definidas en sus posiciones de memoria especificadas, etc). Esto se hace mediante un **script de test**, que automatiza el proceso. Se quitan puntos según los **errores** encontrados:
  * Violación de especificaciones: -0.5
  * Programa no ensambla: -0.5
  * Warning en el ensamblado (-0.5)
  * Error en tiempo de ejecución al pasar las pruebas: Runtime error: -0.5
  * Retraso en la entrega: -0.5 
  * No hay segmento de código: -0.5  
  * Variable no contiene el valor correcto: -0.5
  * El programa no termina (-0.5): No se llama al servicio exit del sistema operativo para terminar el programa de forma controlada
  * VIOLACION DEL CONVENIO DE USO DE REGISTROS (-0.5). Algún registro estático se ha modificado al ejecutar la función
  * La función no pasa ninguno de los test de funcionalidad (Nota 0 en apartado de funcionalidad)
  * ...


* **Código** (2.5 ptos): Se inspecciona visualmente cómo está hecho el código: código limpio, claro, con comentarios, instrucciones correctas, fallos de programación, etc... Se restan puntos por **errores** encontrados en el código:
  * Código sin sentido (-0.5): Se ha introducido una instrucción, o directiva, que no tiene relación con el enunciado y no se da una explicación explícita de porqué se ha puesto
  * Comentario contradictorio (-0.5): La instrucción hace una cosa, pero en los comentarios se indica otra distinta
  * Comentarios no coherentes (-0.5): Se indica algo en los comentarios que no tiene nada que ver con el código que se está escribiendo
  * Uso de un registro NO inicializado (-0.5)
  * Violacion de especificaciones (-0.5)
  * VIOLACION DEL CONVENIO DE USO DE REGISTROS (-0.5)
  * Instrucción incorrecta (-0.5)
  * Instrucción innecesaria (-0.5)
  * Etiqueta no definida como global (-0.5)
  * Dato inventado (-0.5). El código añade algo, o supone algo que no tiene sentido según lo que dice el enunciado
  * No hay comentarios, o son muy escasos (-0.5)
  * Función con 2 puntos de salida (-0.5)
  * VIOLACION DE LA ABI: (-0.5)
  * Uso de número mágico (-0.5)
  * ...

### Errata en el enunciado



### TEST automático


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