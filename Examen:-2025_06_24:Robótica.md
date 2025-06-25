![](https://github.com/myTeachingURJC/2019-20-LAB-AO/raw/master/wiki/Portada/portada.png)

# Examen convocatoria extraordinaria: 2025-06-24. Ingeniería en Robótica Software

* **Tiempo**: 2h 
* **Descripción**: Examen del Laboratorio del grado de Ingeniería en Robótica Software. Convocatoria extraordinaria
* **Fecha**: 2025/Junio/24
  
## Contenido

* [Enunciado](#enunciado)  
* [Solución](#soluci%C3%B3n)
* [Autores](#autores)
* [Licencia](#licencia)
* [Enlaces](#enlaces)

## Enunciado

Partiendo de la solución al **examen del parcial 3 de la convocatoria de mayo**, que se proporciona en la plantilla, se pide la realización de una serie de modificaciones.
El programa tiene una subrutina intermedia **cambio_contrasena** que se utiliza para solicitar un cambio de contraseña. Dicha subrutina ha de:

* pedir contraseña al usuario
* comprobar que tiene entre 6 y 12 caracteres
* comprobar que no es igual que la almacenada (se recibe como argumento)
* comprobar que aplica la política de caracteres garantizando que la contraseña contiene un dígito, una mayúscula, una minúscula y un carácter especial.


El examen consta de varios ejercicios, aunque entre todos suman 12 puntos, se valorará sobre 10 puntos, dejando la opción de no implementar alguno de los mismos. 

## Ejercicio 1 (2,5 puntos)

**Confirmación de nueva contraseña**. En una aplicación real, la nueva contraseña no suele ser visible para el usuario cuando la introduce, por lo que antes de establecer la nueva contraseña conviene **pedirle al usuario de nuevo la contraseña** que quiere establecer por si acaso tuvo un error al introducir la contraseña deseada en el primer intento.
En la subrutina **cambia_contrasena**, utilizando la misma subrutina que pide la contraseña, se ha de pedir de nuevo la contraseña, con el mensaje al usuario: “Reintroduzca la contraseña deseada:  y comprobar que es igual que la introducida anteriormente. En caso de que no sean iguales, se ha de mostrar el siguiente mensaje: “Las contraseñas introducidas no son iguales” (que ha de definirse en el module inputoutput) y retornar error al cambiar la contraseña.

## Ejercicio 2 (2,5 puntos)
**Refactorización** (cambiar estructura de código sin cambiar la funcionalidad) de la subrutina **cambia_contrasena** extrayendo a otra subrutina intermedia toda la lógica que se encarga de comprobar que la contraseña contiene los diferentes tipos de caracteres (una mayúscula, una minúscula, un dígito y un carácter especial).
La nueva subrutina ha de recibir como argumento la contraseña a analizar y ha de retornar si cumple las políticas (1) o si no las cumple (0).

Consejo: La subrutina original guarda en pila varias variables temporales. Por simplicidad, se recomienda no actualizar los índices de los elementos que se guardan en la pila en la nueva subrutina, aunque eso suponga dejar algún hueco en la pila.

## Ejercicio 3 (1,5 punto)
**Modificar el programa** para permitir que el usuario pueda introducir **contraseñas de al menos 20 caracteres** (aunque no se modifica la política del tamaño de las contraseñas).
También añadir mensajes específicos por cada tipo de error, a modo de ejemplo se pueden utilizar los siguientes:
- “Longitud de contraseña incorrecta”
- “Incumplimiento de políticas de caracteres”
- “Contraseña introducida es igual a la almacenada”
- “Fallo en confirmación de contraseña”
Se ha de respetar arquitectura de programa e incluir en modulo inputoutput.asm todas las funciones relacionadas con la entrada/salida de la aplicación.

## Ejercicio 4 (1,5 puntos)
**Establecimiento de contraseña**. En el caso de que en la llamada a cambio contraseña no se reciba la contraseña antigua, se considera como el caso de establecimiento de contraseña.
En la subrutina cambia_contrasena, se ha de asegurar que se cumplen todas las políticas que aplican a las contraseñas salvo que sea igual que la anteriormente almacenada.

## Ejercicio 5 (4 puntos)
**Establecimiento de una nueva política** respecto a la nueva contraseña: La nueva contraseña no debe parecerse a la anterior, la nueva contraseña ha de variar en al menos dos caracteres respecto a la almacenada
Esta nueva política ha de implementarse en una subrutina intermedia nueva que reciba las dos contraseñas como argumento y retorne el número de diferencias entre las dos cadenas. Dicha subrutina ha de ser invocada por cambia_contrasena, la cual en el caso de que no se cumpla la misma ha de dar un mensaje de error especifico.

Ejemplos:
1. “Amanecer" comparado con “AmanecerXYZ" tiene 3 diferencias, por lo que ha de retornar 3
2. “Sal34/gas” comparado con “Sal23/gas” tiene 2 diferencias, por lo que ha de retornar 0
3. “Sal34/gas” comparado con “sAl34/gas” tiene 3 diferencias, por lo que ha de retornar 3.


## Entrega
Se ha de entregar un **fichero comprimido** conteniendo todos los ficheros del programa, **sin crear ningún fichero nuevo** y **sin cambiar el nombre de los ficheros provistos**.
El nombre del fichero comprimido ha de seguir la siguiente norma:
**entrega_x_y_z_v_w.zip** 

A modo de ejemplo: Si solo se entregasen los ejercicios 1, 3 y 4, el nombre debería ser entrega_1_3_4.zip
Adicionalmente, si se deja algún ejercicio incompleto se puede indicar con el sufijo "in" tras el número. Es decir, si se ha implementado 1, 3 y 4; y además el 5 está incompleto, el nombre del fichero ha de ser entrega_1_3_4_5in.zip.

Aunque el ejercicio esté incompleto, ha de ensamblar. Considere la posibilidad de comentar el código que no ensambla o no funciona correctamente indicando lo realizado y los problemas vigentes.

* Descarga de la plantilla: [Plantilla.zip](https://github.com/myTeachingURJC/2019-20-LAB-AO/blob/master/wiki/Examenes/2025-06-24-Extra-Robotica/Plantilla.zip)  

## Solución



# Autor

* Juan Ignacio Pérez

![](https://raw.githubusercontent.com/myTeachingURJC/2019-20-LAB-AO/master/wiki/Portada/logos-urjc-gsyc-peloto.png)

# Licencia

![](https://github.com/Obijuan/digital-electronics-with-open-FPGAs-tutorial/raw/master/wiki/portada/attribution-share-alike-creative-commons-license.png)

# Enlaces

* [Documentación de la ABI del RISCV](https://github.com/riscv/riscv-elf-psabi-doc/blob/master/riscv-elf.md)
* [Simulador RARS, en github](https://github.com/TheThirdOne/rars)
* [Universidad Rey Juan Carlos de Madrid](https://www.urjc.es/)
* [Escuela Técnica Superior de Ingeniería de Telecomunicaciones (URJC)](https://www.urjc.es/universidad/facultades/escuela-tecnica-superior-de-ingenieria-de-las-telecomunicaciones/content/etsit-escuela-tecnica-superior-de-ingenieria-de-telecomunicacion)