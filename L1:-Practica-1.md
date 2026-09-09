![](https://github.com/myTeachingURJC/2019-20-LAB-AO/blob/master/wiki/L01/Portada/Portada.svg)

# L1: Sesión Laboratorio 1: El simulador RARS

* **Tiempo**: 2h  
* **Objetivos de la sesión**:
  * Toma de contacto con el simulador [RARS](https://github.com/TheThirdOne/rars), para el procesador **RISC-V**
  * Ejecutar y depurar los programas "hola mundo"
  * Instrucción de suma: addi

## Vídeos

### Vídeo 1/2: Simulando el "Hola Mundo" con el RARs

Haz click en la imagen para ver el **vídeo en Youtube**

[![Click to see the youtube video](http://img.youtube.com/vi/GYvBAHdkRwk/0.jpg)](https://www.youtube.com/watch?v=GYvBAHdkRwk&list=PLmnz0JqIMEzVxJhT6F046jaz7mObMujmx)

### Vídeo 2/2: Mi primer programa. Instrucción addi

Haz click en la imagen para ver el **vídeo en Youtube**

[![Click to see the youtube video](http://img.youtube.com/vi/79YWqV1Mi0s/0.jpg)](https://www.youtube.com/watch?v=79YWqV1Mi0s&list=PLmnz0JqIMEzVxJhT6F046jaz7mObMujmx&index=2)

## Contenido

* [Introducción](#introducci%C3%B3n)
* [Trabajando en los laboratorios de la EIF-URJC](#trabajando-en-los-laboratorios-de-la-eif-urjc)  
  * [Profesorado](#profesorado)  
  * [Personas estudiantes](#personas-estudiantes)  
* [El simulador RARS](#el-simulador-rars)
    * [Arrancando el simulador](#arrancando-el-simulador-en-el-laboratorio)  
      * [Arrancando RARs desde el terminal de Linux](#arrancando-rars-desde-el-terminal-de-linux)
    * [Instalando RARs en el ordenador de mi casa](#instalando-rars-en-el-ordenador-de-mi-casa)
        * [Instalación en ubuntu 24.04](#instalaci%C3%B3n-en-ubuntu-2404)
        * [Instalación en windows 10](#instalaci%C3%B3n-en-windows-10)
* [Mi primer programa: Hola mundo](#mi-primer-programa-hola-mundo)
  * [Ejecutando el Hola mundo](#ejecutando-el-hola-mundo)  
  * [Volver a ejecutar el programa](#volver-a-ejecutar-el-programa)  
  * [Reto 1: Modificar el texto a imprimir](#reto-1-modificar-el-texto-a-imprimir)
  * [Ejecución paso a paso](#ejecuci%C3%B3n-paso-a-paso)  
  * [Reto 2](#reto-2)
* [Los registros de la CPU](#los-registros-de-la-cpu)  
  * [El registro x0](#el-registro-x0)
  * [El registro PC: Contador de programa](#el-registro-pc-contador-de-programa)
  * [Mostrando los registros en decimal/hexadecimal](#mostrando-los-registros-en-decimalhexadecimal)  
* [Nuestra primera instrucción en ensamblador: addi](#nuestra-primera-instrucci%C3%B3n-en-ensamblador-addi)  
  * [Programa: Asignar un valor a un registro](#programa-asignar-un-valor-a-un-registro)  
  * [Programa: Incrementando un registro](#programa-incrementando-un-registro)  
  * [Programa: Un contador infinito](#programa-un-contador-infinito)  
    * [Ejecución a baja velocidad](#ejecuci%C3%B3n-a-baja-velocidad)  
* [Conclusiones](#conclusiones)  
  * [Recopilación de instrucciones hasta el momento](#recopilaci%C3%B3n-de-instrucciones-hasta-el-momento)  
* [Ejercicios para practicar](#ejercicios-para-practicar)  
  * [Ejercicio 1](#ejercicio-1)
  * [Ejercicio 2](#ejercicio-2)
  * [Ejercicio 3](#ejercicio-3)
  * [Ejercicio 4](#ejercicio-4)
  * [Ejercicio 5](#ejercicio-5)
  * [Ejercicio 6](#ejercicio-6)
  * [Ejercicio 7](#ejercicio-7)
* [SOLUCIONES](#soluciones)  
* [Notas para el profesorado](#notas-para-el-profesorado)  
* [Profesorado](#profesorado-1)  
* [Licencia](#licencia)
* [Enlaces](#enlaces)


# Introducción

En esta asignatura vamos a programar los [procesadores RISC-V](https://es.wikipedia.org/wiki/RISC-V) en **lenguaje ensamblador**, para entender su funcionamiento y su arquitectura. En las prácticas del laboratorio utilizaremos un **simulador** que ejecutaremos en el PC. Sin embargo, no hay que perder de vista que **estamos programando un procesador**, a bajo nivel

Esta es la pinta que tiene un RISC-V, sintetizado en una **FPGA Libre**. Está ejecutando un programa que realiza una **cuenta de 8 bits**, que se muestra por los LEDs. La placa usada es la [Alhambra II](https://github.com/FPGAwars/Alhambra-II-FPGA/wiki)

![](https://github.com/myTeachingURJC/2019-20-LAB-AO/raw/master/wiki/L01/intro-01.jpg)

Los detalles de la implementación del RISC-V en la FPGA no son de esta asignatura, pero si tienes curiosidad e interés, puedes encontrar más información en este repositorio: [RISC-V-FPGA](https://github.com/Obijuan/RISC-V-FPGA) (Proyecto en construcción). También en esta sesión de la asignatura de Mecatrónica del Grado de Robótica Software: [Procesadores en FPGA: RISC-V](https://github.com/myTeachingURJC/Mecatronica/wiki/S7:-Procesadores-en-FPGA:-RISC-V)  

La placa [Raspberry Pi Pico 2](https://www.raspberrypi.com/documentation/microcontrollers/pico-series.html) incluye 2 cores de RISC-V. Es una placa ideal para aprender y utilizarla en sistemas reales. Normalmente se programa en lenguaje C, pero se puede programar también en ensamblador del RISC-V

![](https://github.com/myTeachingURJC/2019-20-LAB-AO/blob/master/wiki/L01/intro-02-rasp-pico2.jpg)  

En esta [Bitácora en sucio](https://github.com/Obijuan/Learn-raspberry-pico2/wiki) documenté las pruebas que hice. En cuanto pueda crearé un tutorial sobre ello

# Trabajando en los laboratorios de la EIF-URJC

La información de este apartado concierne únicamente al **estudiantado** y al **profesorado** de la URJC de la [Escuela de Ingeniería de Fuenlabrada](https://www.urjc.es/eif) de la URJC

Las prácticas se realizan en los [Laboratorios Linux](https://labs.eif.urjc.es/)

![](https://github.com/myTeachingURJC/2019-20-LAB-AO/blob/master/wiki/L01/labs-urjc-01.jpg)  

## Profesorado

> [!NOTE]
> La información de este apartado es para el **profesorado**

La sesión la puedes dar a tu manera, como mejor te venga. Puedes utilizar **un ordenador portátil** conectado al proyector, o bien puedes usar **el ordenador Linux del puesto del profesorado**

Yo (Obijuan) normalmente utilizo este ordenador porque me permite **exportar mi pantalla** en sus ordenadores. De esta formas, las personas estudiantes pueden ver en detalle qué es lo que estoy haciendo, además de verlo proyectado en la pantalla grande

Para **exportar la pantalla** basta con abrir un terminal y ejecutar este comando en la shell:

```bash
share-screen
```

![](https://github.com/myTeachingURJC/2019-20-LAB-AO/blob/master/wiki/L01/labs-urjc-03.png)  

El ordenador del puesto del profesorado ya está configurado para realizar correctamente la exportación. Sin embargo, si es la primera vez que lo haces, **asegúrate** de que la sesión que tienes abierta está usando el sistema gráfico **X windows** (Con wayland hay problemas de momento). Esto lo puedes **verificar** fácilmente desde tu escritorio accediendo al **menú de configuración**: 

![](https://github.com/myTeachingURJC/2019-20-LAB-AO/blob/master/wiki/L01/labs-urjc-02.png)  

Desde ese menú pincha en la opción **System** y luego **About**

![](https://github.com/myTeachingURJC/2019-20-LAB-AO/blob/master/wiki/L01/labs-urjc-04.png)  

Ahora selecciona **System details** para ver todos los detalles

![](https://github.com/myTeachingURJC/2019-20-LAB-AO/blob/master/wiki/L01/labs-urjc-05.png)  

Verificamos que estamos usando el sistema gráfico de las X windows (x11)

![](https://github.com/myTeachingURJC/2019-20-LAB-AO/blob/master/wiki/L01/labs-urjc-06.png)  

Si tienes las X11 y has ejecutado el script anterior `share-screen`, todas las personas de sala que estén en los ordenadores podrán ver tu pantalla si se conectan

## Personas estudiantes

Para realizar las prácticas deberás entrar con tu **usuario** y **contraseña** específicos de este laboratorio (Que es diferente del que usas para acceder a Aula virtual). Si eres de **primero** y NO tienes la cuenta creada, **deberás crearte una**. Lo puedes hacer fácilmente desde este enlace: [Crear cuenta en los laboratorios Linux](https://labs.eif.urjc.es/cuentas/crea/)

Si llevas más de un año sin usar la cuenta linux, tendrás que **renovarla**: [Renovación de tu cuenta Linux](https://labs.eif.urjc.es/cuentas/renueva/)

Entra en tu escritorio linux, introduciendo tu usuario y contraseña. 

### Ver la pantalla del puesto del profesorado

Para visualizar el **escritorio del ordenador del profesorado** siguen los siguientes pasos:

* Ejecuta el programa **Visor de escritorio**:

![](https://github.com/myTeachingURJC/2019-20-LAB-AO/blob/master/wiki/L01/vnc-01-arranque.gif)  

* Introduce la dirección IP del ordenador del profesora. Sigue estos pasos:
  * Pincha en **Conectar**

![](https://github.com/myTeachingURJC/2019-20-LAB-AO/blob/master/wiki/L01/vnc-02-conexion1.png)  

  * Selecciona el **protocolo VNC**
  * Introduce la dirección IP en la caja que dice **Equipos**. Esta dirección te la tiene que decir el profesora la primera vez, luego se te quedará guardada y la podrás obtener simplemente pinchando en la flecha que apunta hacia abajo situado a la derecha del cajetín
  * Pincha en el botón **Conectar** en la parte inferior derecha

![](https://github.com/myTeachingURJC/2019-20-LAB-AO/blob/master/wiki/L01/vnc-03-conexion2.png)  

En esta animación se muestra el proceso:

![](https://github.com/myTeachingURJC/2019-20-LAB-AO/blob/master/wiki/L01/vnc-04-conexion.gif)  

En la ventana aparecerá el **escritorio del profesorado**. Podrás ver todo lo que está realizando la persona docente
 Mi recomendación es que dejes la ventana con el escritorio del profesorado a tu derecha, a **tamaño real** y que uses la parte izquierda para trabajar. El escritorio remoto es de baja resolución, por estar conectado al proyector. De esta forma verás claramente todos los detalles, y no te perderás nada 🙂

![](https://github.com/myTeachingURJC/2019-20-LAB-AO/blob/master/wiki/L01/vnc-05-pantalla-estudiante.png)  
(Pantallazo proporcionado por el estudiante **Pablo Gutierrez Tenorío***. ¡Muchas gracias!)  

¡¡Ya está todo listo para que puedas seguir la clase!!😎

# El simulador RARS

En esta asignatura trabajaremos con el [procesador RISC-V](https://es.wikipedia.org/wiki/RISC-V), aprendiendo a programarlo en **ensamblador** para comprender su **arquitectura interna**

Los programas los ejecutaremos en el [simulador RARS](https://github.com/TheThirdOne/rars), que es **libre** y **multiplataforma**

## Arrancando el simulador en el laboratorio

En **los laboratorios** ya está todo listo para ejecutar el simulador. Pincha en la parte superior izquierda, teclea **rars** y clica en el icono de la aplicación

![](https://github.com/myTeachingURJC/2019-20-LAB-AO/blob/master/wiki/L01/rars-00-arranque.gif)

Nos aparecerá una **pantalla** como la siguiente

![](https://github.com/myTeachingURJC/2019-20-LAB-AO/blob/master/wiki/L01/rars-03.png)

¡Listos para empezar a trabajar!

### Arrancando rars desde el terminal de linux

En los laboratorios también lo podemos arrancar desde el **terminal de Linux**. Abre un terminal y escribe el comando *rars*:

![](https://github.com/myTeachingURJC/2019-20-LAB-AO/blob/master/wiki/L01/rars-01.png)

## Instalando RARs en el ordenador de mi casa

Las **últimas versiones** del RARs las puedes descargar desde esta [página de github](https://github.com/TheThirdOne/rars/releases). Los vídeos de este curso se hicieron con la versión 1.1. Sin embargo ya van por la **versión 1.6**, que es la que instalaremos y utilizaremos nosotros

El RARs está programado en **Java**, y se ejecuta en la **máquina virtual de java**, por lo que el **archivo ejecutable** es el mismo para todas las plataformas: linux, Mac o Windows. 

Los **pasos** para la instalación son:

1. Descargar el rars: [rars1_6.jar](https://github.com/TheThirdOne/rars/releases/download/v1.6/rars1_6.jar)
2. Instalar JAVA. Aunque es muy probable que en tu ordenador ya lo tengas instalado
3. Arrancar RARs

### Instalación en Ubuntu 24.04

* Instala **Java 11**. Desde un terminal ejecuta:

```
sudo apt install default-jdk
```

* **Dar permisos de ejecución** al fichero rars.jar que hemos descargado antes 

```
chmod +x rars1_6.jar
```

* **Arranca el rars desde el terminal**:

```
java -jar rars.jar
```

### Instalación en Windows 10

Puedes [instalar JAVA desde este enlace](https://www.java.com/es/download/win10.jsp). Descarga el instalador pinchando en el botón rojo. Se bajará el fichero **JavaSetup8u221.exe**. 

* Haz doble click para ejecutarlo: es el instalador de JAVA.

![](https://github.com/myTeachingURJC/2019-20-LAB-AO/raw/master/wiki/L01/java-win-01.png)

* Pincha en **Instalar**. Comienza la instalación

![](https://github.com/myTeachingURJC/2019-20-LAB-AO/raw/master/wiki/L01/java-win-02.png)

* Al cabo de unos segundos se completará. Pinchamos en **Cerrar**

![](https://github.com/myTeachingURJC/2019-20-LAB-AO/raw/master/wiki/L01/java-win-03.png)

* Localiza el archivo descargado con el RARs

![](https://github.com/myTeachingURJC/2019-20-LAB-AO/raw/master/wiki/L01/java-win-04.png)

 * Haz doble click para **ejecutarlo**

![](https://github.com/myTeachingURJC/2019-20-LAB-AO/raw/master/wiki/L01/java-win-05.png)

¡Ya lo tienes operativo y listo para funcionar!

# Mi primer programa: "Hola mundo"

¡Comenzamos nuestra aventura!. Primero arrancamos el simulador. Todavía **NO lo sabemos manejar**, ni sabemos nada del **procesador RISC-V**, pero vamos a **ejecutar nuestro primer programa** para comprobar que todo está funcionando, y **familiarizarnos** un poco con el entorno

## Ejecutando el "Hola mundo"

Nuestro primer programa se muestra a continuacion:

```asm
#-- Programa hola mundo en RISC-V
#-- Esto son comentarios
	 .data
str: .string "Hola mundo en RISC-V!\n"
	
	 .text
main:	
	la a0, str
	li a7, 4   
	ecall
	
	li a7, 10
	ecall
```

Lo normal es que NO ENTENDAMOS prácticamente nada. No pasa nada. Para ponerlo en marcha **seguimos estos pasos**:

* **Paso 1:** Descargar el fichero en ensamblador con el programa hola mundo: [hola_mundo.s](https://github.com/myTeachingURJC/2019-20-LAB-AO/raw/refs/heads/master/wiki/L01/downloads/hola_mundo.s) (Pulsar el botón derecho y la opción "Save Link as..."). Los ficheros con programas en ensamblador tienen la **extensión** `.s` o `.asm`

* **Paso 2**: Abrir el fichero desde el entorno. Usamos la opción **File/Open** para cargar el fichero **hola_mundo.s** en el **editor** del simulador

![](https://github.com/myTeachingURJC/2019-20-LAB-AO/blob/master/wiki/L01/rars-05.gif)

* **Paso 3**: Ensamblamos el programa

Esta acción **analiza** el programa en **ensamblador** y genera el **código máquina**. Esto ya lo veremos, pero el código máquina es el verdadero programa que entiende el procesador, y que se **almacena en memoria**

Para ensamblar pinchamos en la herramienta **Assemble**. Si todo ha ido bien, y el programa no tiene errores de sintaxis, se nos cambia automáticamente a la **pestaña Execute** donde podemos ver el contenido de la **memoria** (aunque por ahora no entendamos nada)

![](https://github.com/myTeachingURJC/2019-20-LAB-AO/blob/master/wiki/L01/rars-06.gif)

Podemos volver a la pestaña donde estaba nuestro **programa original** pinchando en **Edit**. En la consola en la parte inferior nos aparece un **mensaje** indicando que el **ensamblado** se ha realizado **correctamente**:

```
Assemble: operation completed successfully.
```

* **Paso 4**: Ejecutar el programa

Para ejecutar el programa pinchamos en el botón de **Run** en la parte superior. En la parte inferior nos aparecen **dos mensajes**, uno que lo ha generado **nuestro programa**, y otro del simulador indicando que el **programa se ha terminado de ejecutar**

![](https://github.com/myTeachingURJC/2019-20-LAB-AO/blob/master/wiki/L01/rars-07.gif)

Sí, efectivamente, este programa Hola mundo **saca por pantalla** la cadena: 

```
Hola mundo en RISC-V!
```

**¡Hemos ejecutado nuestro primer programa en el procesador RISC-V!**

## Volver a ejecutar el programa

Normalmente, para probar nuestros programas tendremos que **ejecutarlos varias veces**. Para volver a ejecutarlo **borramos la consola** inferior (opcional) pulsando el **botón Clear**. A continuación pinchamos en el **botón RESET memory and registers**, en la parte superior, y volvemos a **ejecutar el programa** como en el paso anterior

![](https://github.com/myTeachingURJC/2019-20-LAB-AO/blob/master/wiki/L01/rars-08.gif)

## Reto 1: Modificar el texto a imprimir

Todavía no conoces las instrucciones del RISC-V, ni entiendes apenas nada del código del "Hola mundo"... pero... ¿Serías capaz de **modificar el programa** para que saque por pantalla **otra cadena diferente**? 

## Ejecución paso a paso

Una ventaja de usar el **simulador** es que podemos ejecutar las instrucciones **paso a paso** y entender todo lo que está ocurriendo. Para ejecutar paso a paso hacemos lo siguiente:

* Desde el editor (pestaña Edit) pinchamos en el **botón de ensamblar** (igual que antes)

![](https://github.com/myTeachingURJC/2019-20-LAB-AO/blob/master/wiki/L01/rars-paso-paso-01.png)

Se resalta en **amarillo** la primera instrucción. Será la primera que se ejecute

* Pinchamos en el **botón "Run one step at a time"**, justo a la derecha del botón de ejecutar que ya conocemos. Se ejecuta la instrucción actual y se resalta en amarillo la siguiente. También vemos en la derecha un **resaltado en verde**: nos indica el registro que se ha modificado

![](https://github.com/myTeachingURJC/2019-20-LAB-AO/blob/master/wiki/L01/rars-paso-paso-02.png)

* Seguimos pulsando el botón anterior hasta que el **programa termina**

En esta **animación** se muestra el proceso completo de ejecución paso a paso

![](https://github.com/myTeachingURJC/2019-20-LAB-AO/blob/master/wiki/L01/rars-paso-paso-03.gif)

## Reto 2

Todavía sabemos muy poco del RISC-V. No sabemos programar ni entendemos las instrucciones... Ejecuta de nuevo el programa hola mundo, paso a paso, y trata de responder las siguientes preguntas:

* ¿Qué instrucción es la que hace que aparezca el mensaje de texto en la consola?
* ¿Qué instrucción es la que hace que el programa termine?
* ¿Sabes cuál es el código máquina de esta instrucción?
* ¿Cuantos bits tiene esta instrucción?
* ¿Cuántas instrucciones se ejecuten hasta que el programa termina?
* ¿Cuál crees que es la dirección donde está situada la primera instrucción?

## Los registros de la CPU

El **RISC-V** que usamos en las prácticas es de **32-bits**. En su interior tiene **32 registros de propósito general**, de 32-bits. Se numeran desde el **0** al **31** y de forma genérica se denotan por la **letra x**. Así, el registro **x5** es el registro número 5

Los **registros** se encuentran en la **parte derecha** del simulador. Podemos ver su **número** y su **valor**

![](https://github.com/myTeachingURJC/2019-20-LAB-AO/blob/master/wiki/L01/regs-01.png)

### El registro x0

El **registro x0** es especial. Siempre **vale 0** y NO le podemos asignar otro valor. Lo utilizamos para inicializar otros registros a 0, o cuando no queremos alterar otros registros al hacer operaciones de suma

![](https://github.com/myTeachingURJC/2019-20-LAB-AO/blob/master/wiki/L01/regs-08.png)

### El registro PC: Contador de programa

Además, hay un registro especial llamado **PC**, que se encuentra abajo del todo. Este registro se denomina **contador de programa** (program counter) y contiene la **dirección** de la **siguiente instrucción a ejecutar**

Arrancamos la ejecución del "hola mundo", paso a paso. Antes de ejecutar ninguna instrucción, el PC tiene la dirección de la **primera instrucción**

![](https://github.com/myTeachingURJC/2019-20-LAB-AO/blob/master/wiki/L01/regs-02.png)

Ejecutamos la instrucción (damos un paso). Ahora el PC tiene la dirección de la siguiente instrucción a ejecutar:

![](https://github.com/myTeachingURJC/2019-20-LAB-AO/blob/master/wiki/L01/regs-03.png)

Repetimos el proceso hasta llegar a la **última instrucción**:

![](https://github.com/myTeachingURJC/2019-20-LAB-AO/blob/master/wiki/L01/regs-04.png)

### Mostrando los registros en decimal/hexadecimal

Por defecto, los registros los vemos en **hexadecimal**. Pero lo puedes cambiar a decimal desmarcando la casilla **Hexadecimal Value**, o bien desde el menú, en la opción **Settings/Values displayed in hexadecimal**

![](https://github.com/myTeachingURJC/2019-20-LAB-AO/blob/master/wiki/L01/regs-05.png)

# Nuestra primera instrucción en ensamblador: addi

Vamos a estudiar nuestra **primera instrucción** del RISC-V: **addi**. Sirve para asignar a un registro la **suma** de otro **registro** con **una constante**. La **sintaxis** de la instrucción es:

![](https://github.com/myTeachingURJC/2019-20-LAB-AO/raw/master/wiki/L01/addi-01.png)

El **valor** a sumar puede ser **positivo** o **negativo**

Estos son algunos **ejemplos** de utilización:

* Asignar al registro x3 el valor del registro x2 + 50

```asm
addi x3, x2, 50
```

* Asignar al registro x4 el valor de x3 - 5

```asm
addi x4, x3, -5
```

* Incrementar el registro x5. Se usa el propio registro x5 como origen y destino

```asm
addi x5, x5, 1
```

* Decrementar el registro x5 en dos unidades

```asm
addi x5, x5, -2
```

* Assignar el valor 30 al registro x6. Usamos el registro 0 para hacer x6 = x0 + 30 = 30 (porque x0 siempre vale 0)

```asm
addi x6, x0, 30
```

## Programa: Asignar un valor a un registro

Vamos a escribir nuestro primero programa **desde 0**. Será muy sencillo. Simplemente **asignaremos** el **valor 30** al **registro x3** y terminaremos. El programa se muestra a continuación, pero en vez de hacer copy & paste, vamos a **escribirlo** directamente en el simulador

 Se han incluido explicaciones adicionales para entenderlo mejor

```asm
#-- Nuestro primer programa escrito desde cero
#-- Esto que sale en verde son COMENTARIOS
#-- y siempre es lo primero que tenemos que hacer
#-- ¡Somos ingenieros! ¡Hay que documentar!

#-- Programa para asignar el valor 30 al registro x3,
#-- y terminar

	#-- Esto NO es una instruccion. Lo veremos mas
	#-- adelante. Es una Directiva. Se usa para 
	#-- indicar al ensamblador que lo que va a 
	#-- continuacion es codigo
	.text

	#-- Mi primera instruccion
	addi x3, x0, 30   #-- x3 = 0 + 30 = 30
	
	#-- Terminar. Estas instrucciones no saben
	#-- que significan. Lo veremos mas adelante
	#-- Las usamos para terminar el programa y 
	#-- devolver el control al sistema operativo
	li a7, 10
	ecall
```

Para comenzar a escribir un programa **pinchamos** en el icono superior izquierdo: "Create a new file for editing"

![](https://github.com/myTeachingURJC/2019-20-LAB-AO/blob/master/wiki/L01/addi-02.png)

Se crea una pestaña nueva con el nombre **riscv1.asm**, que es el nombre que le da el simulador por defecto a los nuevos programas

![](https://github.com/myTeachingURJC/2019-20-LAB-AO/blob/master/wiki/L01/addi-03.png)

¡Ya podemos empezar a escribir nuestro primer programa!

![](https://github.com/myTeachingURJC/2019-20-LAB-AO/blob/master/wiki/L01/addi-04.gif)

Una vez terminado pinchamos en el **icono de grabar**. Si no lo tenemos grabado no podremos ejecutarlo

![](https://github.com/myTeachingURJC/2019-20-LAB-AO/blob/master/wiki/L01/addi-06.png)

Ahora lo **ejecutamos paso a paso** y comprobamos que efectivamente al ejecutar la instrucción **addi** el registro x3 cambia su valor a 30 (0x1e en hexadecimal)

![](https://github.com/myTeachingURJC/2019-20-LAB-AO/blob/master/wiki/L01/addi-05.gif)

### Programa: Incrementando un registro

En el siguiente programa inicializamos el **registro x5** a 1, y lo incrementamos varias veces, para practicar. La operación de **incremento** la realizamos con la instrucción `addi x5, x5, 1`. El programa lo puedes bajar de este enlace: [cont3.s](https://github.com/myTeachingURJC/2019-20-LAB-AO/blob/master/wiki/L01/downloads/cont3.s)

```asm
# --- Incrementar el registro x5 varias veces

	.text
	
	#-- Inicializar contador
	addi x5, x0, 1  #-- x5 = 1
	
	#-- Primer incremento
	addi x5, x5, 1
	
	#-- Segundo incremento
	addi x5, x5, 1
	
	#-- Tercer incremento
	addi x5, x5, 1
	
	#-- Terminar
	li a7, 10
	ecall
```

Ensambla este programa, **ejecútalo paso a paso** y comprueba que el **registro x5** se **incrementa en una unidad** cada vez que se ejecuta la instrucción `addi x5, x5, 1`

En esta **animación** se muestra su funcionamiento

![](https://github.com/myTeachingURJC/2019-20-LAB-AO/blob/master/wiki/L01/prog-cont3.gif)  

### Programa: un contador infinito

En el programa anterior hemos utilizado la misma instrucción `addi x5, x5, 1` varias veces. En el siguiente programa repetimos esta operación **indefinidamente**, creando lo que llamamos un **bucle infinito**: la instrucción se repite hasta que se haga un reset de la placa, o se le quite la alimentación

Los bucles los veremos más adelante ([Sesión L7](https://github.com/myTeachingURJC/2019-20-LAB-AO/wiki/L7:-Practica-3)). Se presenta este ejemplo aquí para practicar con el **simulador rars**, y en las siguientes sesiones aprender a poner **puntos de ruptura** 

* **Programa**: [contador.s](https://github.com/myTeachingURJC/2019-20-LAB-AO/blob/master/wiki/L01/downloads/contador.s)

```asm
# --- Programa contador
# --- Se implementa un contador en el registro x5
# --- que se ejecuta indefinidamente
# --- El contador se inicializa con el valor 1

	.text
	
	#-- Inicializar contador
	addi x5, x0, 1  #-- x5 = 1
	
	# -- Repetir indefinidamente las siguientes
	# -- instrucciones	
bucle:

	#-- Incrementar contador
	addi x5, x5, 1
	
	#-- Repetir!
	j bucle
```

Como este programa **NO TERMINA NUNCA**, no hemos añadido al final las instrucciones para que termine:

```asm
  li a7, 10
  ecall
```

Pero esto es un caso especial. En todos los programas que hagamos tiene **que haber SIEMPRE un final** usando estas instrucciones. Ahora no entendemos qué es lo que hacen, pero lo sabremos más adelante ([Sesión L5](https://github.com/myTeachingURJC/2019-20-LAB-AO/wiki/L5:-Practica-2)). Para las personas más curiosas, su misión es llamar al sistema operativo para indicar que el programa ha terminado

Vamos a **comprobar el funcionamiento** del programa:

* Ejecuta el programa paso a paso
* Observa cómo el registro x5 se incrementa cada vez

El resultado lo vemos en esta **animación**:

![](https://github.com/myTeachingURJC/2019-20-LAB-AO/blob/master/wiki/L01/prog-contador-01.gif)  

Configuramos el simulador para ver los registros en **decimal**, y así entender mejor el contador

#### Ejecución a baja velocidad

Para ver el contador en funcionamiento tenemos otra posibilidad: **Ejecutar el programa a baja velocidad**, en vez de a paso a paso. Como se trata de un bucle infinito, si le damos al botón de ejecutar, el programa se ejecuta a su máxima velocidad, y **el simulador NO REFRESCA los registros**. El registro x5 sí que está cambiando, pero el simulador no lo muestra

La mejor alternativa es **bajar la velocidad** de ejecución desplazando el deslizador de la parte superior derecha, donde pone **run speed**

![](https://github.com/myTeachingURJC/2019-20-LAB-AO/blob/master/wiki/L01/prog-contador-02.png)  

Bajamos la velocidad a **2 instrucciones por segundo** y ejecutamos el programa. En cualquier momento podemos pinchar en el botón de **pausa** para **volver** al modo de ejecución **paso a paso**. Pinchando en **Run** continuamos la ejecución, a baja velocidad. Por último, si pinchamos en el botón de **Stop**, detenemos la ejecución

En esta **animación** vemos el funcionamiento

![](https://github.com/myTeachingURJC/2019-20-LAB-AO/blob/master/wiki/L01/prog-contador-03.gif)  

# Conclusiones

Ya sabemos manejar el **simulador del RISC-V**. Somos capaces de **ensamblar** un programa, **ejecutarlo** completamente, ejecutarlo **paso a paso** o a **baja velocidad**. El RISC-V que veremos en el laboratorio es de **32-Bits**. Esto significa que **sus registros internos** son de 32-bits. En total tiene **32 registros de 32-bits**, que se denominan x0, x1, x2...x31, donde el registro x0 **SIEMPRE** vale `0`. Además dispone del **registro PC** que contiene la dirección de la instrucción a ejecutar

También hemos aprendido nuestra primera instrucción: `addi`, que nos permite **sumar** un **registro** con un **valor constante**, y el resultado asignárselo a otro registro. Esta instrucción la utilizamos con los siguientes propósitos:
* **Inicializar un registro** (Ej. x5=2). Para ello hacemos que el registro fuente sea x0 (Ej. addi x5, x0, 2)
* **Incrementar un registro una cantidad** (Ej. x5=x5+VALOR). Tanto el registro fuente como el registro destino son el mismo (Ej. addi x5, x5, VALOR)
* **Sumar a un registro un valor constante** y dejar el resultado en otro registro. Este es el caso más general

En la siguiente sesión aprenderemos más sobre la memoria, e introduciremos nuevas instrucciones que nos permitirán calcular expresiones sencillas

## Recopilación de instrucciones hasta el momento

* **Instrucciones básicas**: Son las que se transforman a código máquina y que ejecuta el procesador

![](https://github.com/myTeachingURJC/2019-20-LAB-AO/raw/master/wiki/L01/instrucciones.png)

# Ejercicios para practicar

Estas actividades están pensadas para que las **hagas por tu cuenta**, sin guía del profesor. Queremos que **pienses**. Habrá muchas cosas que no sepas, o que no entiendas: investiga, lee, prueba, practica

**Recuerda**: El objetivo es que aprendas. No tienes que entregar nada

## Ejercicio 1

**Escribe** un programa para RISC-V que asigne los siguientes valores a los registros indicados: x3=3, x4=4, x5=5, x6=6, x7=7 y x8=8. **Ejecútalo paso a paso** y comprueba que funciona correctamente  
([Ver solución](https://github.com/myTeachingURJC/2019-20-LAB-AO/wiki/L1:-SOLUCIONES#ejercicio-1))  


## Ejercicio 2

**Modifica** el [programa del contador infinito](#programa-un-contador-infinito) para que se incremente el registro x5 en dos unidades, en vez de en una. Haz que el contador comience en 0. Ejecútalo paso a paso para comprobar que funciona bien. Como empieza en 0 y se incrementa en 2 unidades cada vez, lo que se debe ver es que x5 toma los valores de los **números pares**: 0, 2, 4...

¿Cuál es la dirección de la primera instrucción?  
([Ver solución](https://github.com/myTeachingURJC/2019-20-LAB-AO/wiki/L1:-SOLUCIONES#ejercicio-2))  

## Ejercicio 3

**Escribe** un programa para el RISC-V para que el registro x3 tome los valores 0,1,2,3,4,5..., el x4 0,3,6,9,12,15... y el x5 0,5,10,15,20,25.... indefinidamente. Ejecútalo paso a paso para comprobarlo  
([Ver solución](https://github.com/myTeachingURJC/2019-20-LAB-AO/wiki/L1:-SOLUCIONES#ejercicio-3))  

## Ejercicio 4

**Escribe** un programa que ejecute las siguientes acciones:
  * Inicializar el registro x6 a 0
  * Restarle 1
  * Terminar  
  ¿Cuál es el valor hexadecimal del registro x6 al terminar el programa?  
([Ver solución](https://github.com/myTeachingURJC/2019-20-LAB-AO/wiki/L1:-SOLUCIONES#ejercicio-4))  

## Ejercicio 5

**Ejecuta** este código paso a paso. ¿Qué es lo que hace?. No te preocupes por las instrucciones que no conozcas. Intenta deducir el funcionamiento del programa a partir de su ejecución

```asm
	.text
	
	addi x3, x0, 10
a:
	addi x3,x3,-1
	bgt x3,x0, a
	
	li a7, 10
	ecall
```
([Ver solución](https://github.com/myTeachingURJC/2019-20-LAB-AO/wiki/L1:-SOLUCIONES#ejercicio-5))  

## Ejercicio 6

**Ejecuta** este código paso a paso. ¿Qué es lo que hace?

```asm
	.text
	
	addi x5, x0, 5
	addi x6, x0, 6
	addi x7, x0, 0
a:
	beq x5,x0,fin
	add x7, x7, x6
	addi x5, x5, -1
	j a
fin:
	li a7, 10
	ecall
```
([Ver solución](https://github.com/myTeachingURJC/2019-20-LAB-AO/wiki/L1:-SOLUCIONES#ejercicio-6))  

## Ejercicio 7

El siguiente código **NO** se ensambla correctamente porque tiene **errores**. Introdúcelo en el simulador y soluciona los problemas para que ensamble correctamente y se pueda ejecutar paso a paso. ¿Qué es lo que hace este programa?

```asm

        .text

	addi x17, x0, 10
	addi x12, x0, 8
	addii x7, x0, 0
a:
	beq x17,x0,fin  ;-- Comprueba terminacion
	add x7, xx7, x12
	addi x17, x17, -1
	
	;-- repetir 
	
	j hola
	
fin:
	li a7, 10
	ecall
```
([Ver solución](https://github.com/myTeachingURJC/2019-20-LAB-AO/wiki/L1:-SOLUCIONES#ejercicio-7))  

# SOLUCIONES

Las soluciones a los Ejercicios de las actividades NO guidas de esta sesión las tienes aquí: [Soluciones L1](https://github.com/myTeachingURJC/2019-20-LAB-AO/wiki/L1:-SOLUCIONES)

Nuestra **recomendación** es que intentes hacer los ejercicios por tu cuenta, sin mirar las soluciones. El objetivo es que aprendas, y que pienses. Una vez que tengas un ejercicio resuelto, contrástalo con la solución, para comprobar si lo has hecho bien, y sobre todo, para comprobar si tienes claros todos los conceptos

Ten también en cuenta que ¡¡Hay múltiples soluciones!!. Nosotros te proponemos una solución, pero no es la única. Puede haber muchas más formas de resolver el ejercicio

# Notas para el profesorado

* Título informal de la clase: "Comienza la aventura..."
* Nos interesa que tengan una visión física, y de bajo nivel, del computador: La cpu es un chip (que se puede tocar). La memoria también. La E/S en los sistemas empotrados es rudimentaria (ejemplo del contador binario en los LEDs)
* Para aprender usaremos un simulador, que nos permite "parar el tiempo" y ejecutar instrucciones paso a paso
* En los sistemas (empotrados) reales el procesador ejecuta millones de instrucciones por segundo. Depurar es un infierno...

# Profesorado  
* [Juan González-Gómez](https://obijuan.github.io/) (Obijuan)
* [Miguel Ángel de Miguel Paraíso](https://github.com/midemig)  
* [Javier Macias del Campo](https://github.com/javierMaciasGMAIL)  
* [Juan Ignacio Pérez](https://github.com/jipandres)  
* [Katia Leal Algara](https://gsyc.urjc.es/~katia/)

![](https://github.com/myTeachingURJC/2019-20-LAB-AO/blob/master/wiki/Portada/Logo-urjc-gsyc.svg)  

# Licencia

[![](https://github.com/myTeachingURJC/2019-20-LAB-AO/blob/master/wiki/Portada/Logo-cc-by-sa.svg)](https://creativecommons.org/licenses/by-sa/4.0/deed.en)  

# Enlaces
* [Procesadores RISC-V](https://es.wikipedia.org/wiki/RISC-V)  
* [Alhambra II](https://github.com/FPGAwars/Alhambra-II-FPGA/wiki): Tarjeta con FPGA Libre, donde se puede sintentizar un RISC-V  
* [Raspberry Pi Pico 2](https://www.raspberrypi.com/documentation/microcontrollers/pico-series.html): Tarjeta que incluye 2 cores de RISC-V. Ideal para practicar con un RISC-V Real  
* [Simulador RARs](https://github.com/TheThirdOne/rars): Simulador de RISC-V utilizado en este curso  




