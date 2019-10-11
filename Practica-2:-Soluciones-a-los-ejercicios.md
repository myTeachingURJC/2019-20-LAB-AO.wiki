![](https://github.com/myTeachingURJC/2019-20-LAB-AO/raw/master/wiki/Soluciones-ejercicios/Portada/Portada-P2.png)

# Práctica 2: Soluciones a los ejercicios

**Soluciones** comentadas a los **ejercicios propuestos** en las **sesiones de la práctica 2**. Antes de ver las soluciones es importante que hayas **intentado hacer** los ejercicios por tu cuenta
  
## Contenido

* [Práctica 2](#pr%C3%A1ctica-2)
  * [Sesión 4](#sesi%C3%B3n-4)  
    * [Ejercicio 1](#ejercicio-1)  
    * [Ejercicio 2](#ejercicio-2)  
    * [Ejercicio 3](#ejercicio-3)
TODO
* [Autores](#autores)
* [Licencia](#licencia)
* [Enlaces](#enlaces)

## Práctica 2

### Sesión 4

Solución a los ejercicios de la [Sesión de laboratorio L4:2-1](https://github.com/myTeachingURJC/2019-20-LAB-AO/wiki/L4:-Practica-2)

#### Ejercicio 1

Tenemos que implementar un programa en el que haya un **contador** en la variable *contador*, inicializada con la **constante INICIO**, y que se incremente según la **constante INC**

```asm
#-- Ejercicio 1
#-- Contador con valor incial e incremento

	#-- DEFINICION de constantes
	.eqv INICIO 100   #-- Valor de inicio del contador
	.eqv INC 10       #-- Incremento del contador
	
	#-- Variables
	.data
	
contador:  .word 0

	#-- Código
	.text
	
	#-- Usamos el registro x5 como contador
	#-- x5 = INICIO (Inicializacion)
	li x5, INICIO
	
	#-- PUntero a la variale contador: x6
	la x6, contador

bucle:	
	#-- Actualizar la variable contador
	#-- Almacenar el valor de x5 en contador
	sw x5, 0(x6)
	
	#-- Incrementar el contador
	addi x5, x5, INC
	
	#-- Bucle infinito
	b bucle
```
 
#### Ejercicio 2

Al ejecutar el programa, observamos que los **4 elementos de la tabla**, que tienen los
valores 0xBEBECAFE, 0xFACEB00C, 0x00FABADA, 0xCACABACA se han **cargado** en los
**registros** x10, x11, x12 y x13 respectivamente

![](https://github.com/myTeachingURJC/2019-20-LAB-AO/raw/master/wiki/Soluciones-ejercicios/Sesion-4/Ej01-1.png)

Este programa nos enseña **cómo definir una tabla** y **cómo acceder** de manera sencilla a sus elementos, usando **identificadores**. Si en vez de el identificador utilizásemos directamente los números de desplazamiento, el programa sería mucho más difícil de entender. Somo humanos. Necesitamos que los programas tengan información para humanos

Así, con la instrucción:

```
lw x10, E1(x5)
```
hemos cargado el **elemento** 1 de la tabla en el registro x10, y con

```
lw x13, E4(x5)
```
cargamos el **elemento 4** en el registro x13

#### Ejercicio 3

#### Ejercicio 4

#### Ejercicio 5

#### Ejercicio 6

#### Ejercicio 7

#### Ejercicio 8

#### Ejercicio 9

#### Ejercicio 10


# Autores

* [Katia Leal Algara](https://gsyc.urjc.es/~katia/)
* [Juan González-Gómez](https://github.com/Obijuan) (Obijuan)

![](https://raw.githubusercontent.com/myTeachingURJC/2019-20-LAB-AO/master/wiki/Portada/logos-urjc-gsyc-peloto.png)

# Licencia

![](https://github.com/Obijuan/digital-electronics-with-open-FPGAs-tutorial/raw/master/wiki/portada/attribution-share-alike-creative-commons-license.png)

# Enlaces

* [Simulador RARS, en github](https://github.com/TheThirdOne/rars)
* [Universidad Rey Juan Carlos de Madrid](https://www.urjc.es/)
* [Escuela Técnica Superior de Ingeniería de Telecomunicaciones (URJC)](https://www.urjc.es/universidad/facultades/escuela-tecnica-superior-de-ingenieria-de-las-telecomunicaciones/content/etsit-escuela-tecnica-superior-de-ingenieria-de-telecomunicacion)