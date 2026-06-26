![](https://github.com/myTeachingURJC/2019-20-LAB-AO/raw/master/wiki/Examenes/2019-12-11-Examen-practicas-ASA2/Portada/Portada.png)

# Examen convocatoria extraordinaria: 2026-06-25. TELECO

* Asignatura: Arquitectura de computadores
* Grado: Teleco
* Tiempo: 2h
* Ficheros a entregar:
  * Del ejercicio 1:
    - **main1.s**
  * Del ejercicio 2:
    - **polinomio.s**
    - **main2.s**
* Utiliza la plantilla que se proporciona: [Plantilla.zip](https://github.com/myTeachingURJC/2019-20-LAB-AO/raw/refs/heads/master/wiki/Examenes/2026-06-25-Extra-Teleco/Plantilla/Plantilla.zip)
* Utiliza el fichero so.s proporcionado para las constantes de los servicios del sistema operativo

# Ejercicio 1 (5 ptos)

Estamos desarrollando un proyecto software para un procesador RV32I, que NO incluye la instrucción de multiplicación. Para poder realizar multiplicaciones nuestro jefe de proyecto nos proporciona la funcion `mul2u(a,b)`, que realiza la multiplicación de dos operandos sin signo, y devuelve el resultado. Por ejemplo, `mul2u(2,3)` devuelve `6`

El jefe de proyecto necesita que implementemos **un programa principal** para comprobar si `mul2u(a,b)`  funciona correctamente. Este programa de prueba debe funcionar siguiendo este algoritmo:

1. Pedir un numero al usuario (a)
2. Si `a` es un número negativo, saltar al punto 8
3. Pedir un segundo número al usuario (b)
4. Si `b` es un número negativo, saltar al punto 8
5. Realizar la multiplicacion: `res = mul2u(a,b)`
6. Mostrar el mensaje `a * b = res` en la consola
7. Repetir desde el punto 1
8. Terminar

En este pantallazo se muestra un ejemplo de funcionamiento de este programa, cuando el usuario realiza las operaciones `2 * 3`, `8 * 4` y luego introduce `-1` para terminar

![](https://github.com/myTeachingURJC/2019-20-LAB-AO/blob/master/wiki/Examenes/2026-06-25-Extra-Teleco/Ej1.png)

Se pide:

**a)** (5 ptos) Implementar el programa principal de prueba en el fichero `main1.s`

# Ejercicio 2 (5 ptos)

Ahora que ya sabemos que `mul2u(a,b)` funciona, nuestro jefe de proyecto necesita que implementemos la función `polinomio(x)` que evalúa el polinomio x² + x + 1 y devuelve el resultado. Así, polinomio(1) = 3 y polinomio(2) = 7. La función `poliniomio(x)` se debe implementar llamando a la función `mul2u(a,b)`

Para comprobar que `polinomio(x)` funciona, se necesita un programa principal de prueba que evalúe el polinomio para los valores desde `x=0` hasta `x=5`. La salida en la consola de este programa debe ser como se indica en este pantallazo:

![](https://github.com/myTeachingURJC/2019-20-LAB-AO/blob/master/wiki/Examenes/2026-06-25-Extra-Teleco/Ej2.png)

Se pide:

**a)** (3 ptos) Implementar la funcion para evaluar el polinomio (`polinomio`) en el fichero `polinomio.s`

**b)** (2 ptos) Implementar el programa de pruebas para evaluar el polinomio en el fichero `main2.s`


