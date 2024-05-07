![](https://github.com/myTeachingURJC/2019-20-LAB-AO/raw/master/wiki/Examenes/2019-12-11-Examen-practicas-ASA2/Portada/Portada.png)

# Examen Parcial 3: 2024-05-06. Ingeniería en Robótica Software

* **Tiempo**: 60 minutos 
* **Descripción**: Examen Parcial 3. Laboratorio. Grado de Ingeniería en Robótica Software
* **Fecha**: 2024/Mayo/6
* **Temario**: Sesiones L8, L9 y L10
  
## Contenido

* [Enunciado](#enunciado)  
* [Soluciones](#soluciones)  
* [Autores](#autores)
* [Licencia](#licencia)
* [Enlaces](#enlaces)

## Enunciado

Se debe implementar un programa en lenguaje ensamblador RISC-V que pida continuamente números en una línea de comandos y que se van a representar en formato texto en pantalla en tamaño 5x5.

Para terminar la ejecución del programa, se ha de introducir el comando ‘q’ (quit) que indica el final.
En caso de introducir algo que no sea un entero, se ha de mostrar un mensaje de error: “Formato de entero no reconocido”

Ejemplo:

```
numero> 234
===================
 ***** ***** *   *
     *     * *   *
 ***** ***** *****
 *         *     *
 ***** *****     *
===================

numero> 23j
Formato de entero no reconocido. Reintente
'q' para terminar

numero> 11
=============
     *     *
     *     *
     *     *
     *     *
     *     *
=============
numero> q
<fin>
```

### Consideraciones adicionales

Se adjuntan dos librerías que incluyen funciones de soporte para la realización del ejercicio (se recomienda la utilización de todas) que no se pueden modificar:

- `print_helper.s` tiene tres funciones/subrutinas finales: print_prompt, print_separator, print_line_big_number

- `positive_integer.s` contiene una única función/subrutina: is_positive_integer

Se debe implementar una subrutina `print_box` para imprimir la cadena leída en el prompt con caracteres de tamaño 5x5. Ha de cumplir con las siguientes características:

- Debe imprimir un separador al inicio y al final para delimitar la caja. Se ha de tener en cuenta el número de dígitos para hacer el marco superior e inferior (fila de caracteres ‘=’)

- Debe de haber un espacio a la izquierda antes de pintar el primer dígito

- Debe de haber un espacio de separación entre dígitos de tamaño 5x5

- Debe de haber un espacio a la derecha después de pintar el último dígito

* **Consideraciones adicionales**:
- Las librerías no se pueden modificar. No hay que entregarlas
- Se entregará al menos un fichero main.s que contiene el inicio del programa, pudiendo incluirse más ficheros con subrutinas y/o definiciones.

* **Ficheros entregados**:
  * [postivive_integer.s](https://github.com/myTeachingURJC/2019-20-LAB-AO/raw/master/wiki/Examenes/2024-05-06-P3-Robotica/positive_integer.s)
  * [print_helper.s](https://github.com/myTeachingURJC/2019-20-LAB-AO/raw/master/wiki/Examenes/2024-05-06-P3-Robotica/print_helper.s)   
  * [syscalls.asm](https://github.com/myTeachingURJC/2019-20-LAB-AO/raw/master/wiki/Examenes/2024-05-06-P3-Robotica/syscalls.asm)  

## Solución


* Fichero **random.s**:

```s
```

* Fichero `1_main.s`

```s

```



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