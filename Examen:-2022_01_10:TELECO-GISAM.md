![](https://github.com/myTeachingURJC/2019-20-LAB-AO/raw/master/wiki/Examenes/2019-12-11-Examen-practicas-ASA2/Portada/Portada.png)

# Examen convocatoria ordinaria: 2022-01-10. TELECO-GISAM

* **Tiempo**: 2h
* **Tipo de examen**: Presencial, en los Laboratorios Linux de la URJC. Entrega realizada a través de Aula Virtual 
* **Grados**: El examen fue el mismo para los grados de GISAM y TELECO
* **Objetivo**:
  *  Resolver el problema de examen de la convocatoria ordinadira de GISAM, con fecha 10/Enero/2022
  
## Contenido

* [Enunciado](#enunciado)  
* [Solución](#soluci%C3%B3n)  
  * [Pregunta 1: función printbin()](#pregunta-1-funci%C3%B3n-printbin)  
TODO
* [Autores](#autores)
* [Licencia](#licencia)
* [Enlaces](#enlaces)

## Enunciado

* Aquí está disponible el Enunciado:
  * Teleco: [Enunciado en PDF](https://github.com/myTeachingURJC/2019-20-LAB-AO/raw/master/wiki/Examenes/2022-01-10-Gisam-Teleco-Examen-Practicas/2022-01-10-exam-Enunciado-Teleco.pdf)
  * Gisam: [Enunciado en PDF](https://github.com/myTeachingURJC/2019-20-LAB-AO/raw/master/wiki/Examenes/2022-01-10-Gisam-Teleco-Examen-Practicas/2022-01-10-exam-Enunciado.pdf)
* Esta es las plantilla proporcionada: [Plantilla.zip](https://github.com/myTeachingURJC/2019-20-LAB-AO/raw/master/wiki/Examenes/2022-01-10-Gisam-Teleco-Examen-Practicas/Plantillas.zip). Contiene los ficheros que hay que entregar

## Solución 

### Pregunta 1: Función printbin()

Está implementada en el fichero **printbin.s**:

```asm
	

#-------------------------------------------
# PrintBin(num)
# Entradas:
#   a0: Numero a imprimir en binario
# Devuelve:
#   nada
#-------------------------------------------

	.eqv PRINT_CHAR   11
	.eqv PRINT_BIN    35

	.globl printbin
	.text

printbin:

	#-- Es una funcion hoja. No es necesario guardar
	#-- la direccion de retorno en la pila
	
	# -- Imprimir numero en binario
	li a7, PRINT_BIN
	ecall
	
	# -- Imprimir Salto de linea
	li a0, '\n'
	li a7, PRINT_CHAR
	ecall
	
    # -- 

	#-- Retornar
	ret
```

# Autores

* [Katia Leal Algara](https://gsyc.urjc.es/~katia/)
* [Juan González-Gómez](https://github.com/Obijuan) (Obijuan)

![](https://raw.githubusercontent.com/myTeachingURJC/2019-20-LAB-AO/master/wiki/Portada/logos-urjc-gsyc-peloto.png)

# Licencia

![](https://github.com/Obijuan/digital-electronics-with-open-FPGAs-tutorial/raw/master/wiki/portada/attribution-share-alike-creative-commons-license.png)

# Enlaces

* [Documentación de la ABI del RISCV](https://github.com/riscv/riscv-elf-psabi-doc/blob/master/riscv-elf.md)
* [Simulador RARS, en github](https://github.com/TheThirdOne/rars)
* [Universidad Rey Juan Carlos de Madrid](https://www.urjc.es/)
* [Escuela Técnica Superior de Ingeniería de Telecomunicaciones (URJC)](https://www.urjc.es/universidad/facultades/escuela-tecnica-superior-de-ingenieria-de-las-telecomunicaciones/content/etsit-escuela-tecnica-superior-de-ingenieria-de-telecomunicacion)