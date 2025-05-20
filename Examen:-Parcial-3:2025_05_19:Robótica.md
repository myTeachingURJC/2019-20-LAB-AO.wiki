![](https://github.com/myTeachingURJC/2019-20-LAB-AO/raw/master/wiki/Examenes/2019-12-11-Examen-practicas-ASA2/Portada/Portada.png)

# Examen Parcial 3: 2025-05-19. Ingeniería en Robótica Software

* **Tiempo**: 60 minutos 
* **Descripción**: Examen Parcial 3. Laboratorio. Grado de Ingeniería en Robótica Software
* **Fecha**: 2025/Mayo/6
* **Temario**: Sesiones L8, L9 y L10
  
## Contenido

* [Enunciado](#enunciado)  
* [Solución](#soluci%C3%B3n)  
* [Autores](#autores)
* [Licencia](#licencia)
* [Enlaces](#enlaces)

## Enunciado

Implementar en lenguaje ensamblador del RISC-V la subrutina **cambia_contrasena**, en el fichero **cambia_contrasena.asm**, que pida una nueva contraseña para el usuario

### Especificaciones de la funcion

* **Nombre**: cambia_contrasena
* **Descripción**: Subrutina que pide al usuario una **nueva contraseña**
* **Fichero**: cambia_contrasena.asm
* **Restricciones de la contraseña**:
  * La nueva contraseña **no** puede ser igual a la anterior
  * El tamaño de la contraseña puede ir de 6 a 12 caracteres
  * Ha de tener al menos un dígito (0-9),
  * Ha de tener al menos una mayúscula (A-Z)
  * Ha de tener al menos una minúscula (a-z)
  * Ha de tener al menos un carácter especial ( !"#$%&'()*+,-./)

* **Argumentos de entrada**
    * a0: (string) Contraseña antigua

* **Argumentos de salida**
    * a0: (int) 1: Nueva contraseña disponible, 0: Error
    * a1: (string): Contraseña nueva

Es decir, ha de retornar la nueva contraseña en un string, siempre que sea correcta. En caso contrario se indicará que se ha producido un error (no es necesario especificar los diferentes tipos de errores que pudieran ocurrir)

### Ficheros proporcionados

La subrutina ha de hacer uso de las funciones proporcionadas en los siguientes ficheros, sin realizar **ninguna modificación** en los mismos

* **Ficheros entregados**:

    * **main.asm**: Invoca a la subrutina **cambia_contrasena**, que en caso de retornar una nueva contraseña la escribe en la variable global donde se almacena
    * **servicios.asm**: Constantes definidas con las llamadas al sistema
    * **inputoutput.asm**: Incluye todas las subrutinas para escribir en consola (salida estándar) y leer entradas solicitadas al usuario
    * **ascii_chars.asm**: Incluye funciones de ayuda para determinar si un carácter es de un determinado tipo
    * **string_operations.asm**: Incluye funciones de manejo de cadenas de caracteres (strings)

###  Recomendación para la implementación

Implementa la subrutina en pequeños pasos asegurando que cada uno de ellos funciona

Posibles pasos:

1. Petición de contraseña a usuario y retorno de la misma en la subrutina 
2. Comparación para comprobar que no es la misma contraseña almacenada
3. Obtención de la longitud de la cadena, comprobación de que está en el intervalo esperado. 
   Gestión de error en el caso de que no cumpla las condiciones
4. Comprobación de primera restricción respecto a los caracteres: existencia de un carácter especial en la nueva contraseña.
   -Definición de un contador para los caracteres especiales
   -Iteración, carácter a carácter, sobre la cadena que contiene la contraseña y comprobación si se trata de un 
    carácter especial. En cuyo caso, el contador se incrementaría
   - Si el contador se ha incrementado, la contraseña es válida. En caso contrario, gestión el error.
5. Se continúa con el resto de restricciones

Otras consideraciones:
 - Es necesario respetar ABI de RISC-V, especialmente con el manejo de los registros

### Entrega

* Fichero **cambia_contrasena.asm** (subrutina cambia_contrasena + subrutinas de apoyo)

### Plantilla

* Plantilla proporcionada: [Plantilla.zip](https://github.com/myTeachingURJC/2019-20-LAB-AO/raw/refs/heads/master/wiki/Examenes/2025-05-19-P3-ROBOTICA/Plantilla.zip)  


## Solución



## Evaluación

TODO

# Autor
* Juan Ignacio Pérez Andrés (Nacho)

![](https://raw.githubusercontent.com/myTeachingURJC/2019-20-LAB-AO/master/wiki/Portada/logos-urjc-gsyc-peloto.png)

# Licencia

![](https://github.com/Obijuan/digital-electronics-with-open-FPGAs-tutorial/raw/master/wiki/portada/attribution-share-alike-creative-commons-license.png)

# Enlaces

* [Documentación de la ABI del RISCV](https://github.com/riscv/riscv-elf-psabi-doc/blob/master/riscv-elf.md)
* [Simulador RARS, en github](https://github.com/TheThirdOne/rars)
* [Universidad Rey Juan Carlos de Madrid](https://www.urjc.es/)
* [Escuela Técnica Superior de Ingeniería de Telecomunicaciones (URJC)](https://www.urjc.es/universidad/facultades/escuela-tecnica-superior-de-ingenieria-de-las-telecomunicaciones/content/etsit-escuela-tecnica-superior-de-ingenieria-de-telecomunicacion)