![](https://github.com/myTeachingURJC/2019-20-LAB-AO/raw/master/wiki/Examenes/2019-12-11-Examen-practicas-ASA2/Portada/Portada.png)

# Examen Parcial 3: 2024-12-19. Teleco

* **Tiempo**: 50 minutos 
* **Descripción**: Examen Parcial 3. Laboratorio. Grados de Telecomunicaciones
* **Fecha**: 2024/Dic/19
* **Temario**: Sesiones L9,L10
  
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

Escribe un programa en ensamblador del Riscv para calcular el mínimo entre dos números introducidos por el usuario. Este programa está compuesto por **un programa principal** y **2 funciones**

* Función **min(n1,n2)**: Esta función calcula el valor mínimo entre dos números enteros, y lo devuelve. Tiene, por tanto, dos parámetros de entrada y una salida. NO imprime nada en la consola

* Función **print_min(n1,n2)**. Función para imprimir en la consola el valor mínimo de dos números, en el formato: "Min(n1,n2)=min\n", donde n1 es el primer número introducido por el usuario, n2 el segundo y min es el valor mínimo entre ambos.  Se debe llamar a la función min(n1,n2) para calcular el valor mínimo, y luego imprimirlo en la consola en el formato indicado. La función NO tiene ningún parámetro de salida

El **programa principal** implementa el siguiente algoritmo:

1. Pedir el primer numero al usuario (n1)
2. Si este número es -1, terminar
3. Pedir segundo numero al usuario (n2)
4. Llamar a la funcion print_min(n1,n2) para imprimir el número mínimo
5. Repetir desde el paso 1

En este pantallazo se muestra el funcionamiento del programa cuando el usuario introduce tres pares de números y luego -1 para terminar

![alt text](https://github.com/myTeachingURJC/2019-20-LAB-AO/blob/master/wiki/Examenes/2024-12-19-P3-TELECO/animacion.gif)

Se Pide:

**a)** (3 ptos). Implementa la función **min(n1,n2)** en el fichero **min.s**

**b)** (3 ptos). Implementa la función **print_min(n1,n2)** en el fichero **print_min.s**

**c)** (4 ptos). Implementa el programa principal en el fichero **main.s**

**NOTA**: Todas las constantes necesarias para los servicios del sistema operativo deberán estar en el fichero **so.s**

**NOTA**: Ficheros a entregar:
* so.s
* min.s
* print_min.s
* main.s



## Solución al programa


```asm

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
  * Código sin sentido (-0.5): Se ha introducido una instrucción, o directiva, que no tiene relación con el enunciado y no se da una explicación explícita de porqué se ha puesto
  * Comentario contradictorio (-0.5): La instrucción hace una cosa, pero en los comentarios se indica otra distinta
  * Comentarios no coherentes (-0.5): Se indica algo en los comentarios que no tiene nada que ver con el código que se está escribiendo
  * Uso de un registro NO inicializado (-0.5)
  * Violacion de especificaciones (-0.5)
  * Dato inventado (-0.5). El código añade algo, o supone algo que no tiene sentido según lo que dice el enunciado
  * No hay comentarios, o son muy escasos (-0.5)

### TEST automático

🚧 TODO  🚧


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