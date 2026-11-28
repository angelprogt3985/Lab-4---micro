# Laboratorio 4 — Microprocesadores

Práctica de **C y ensamblador ARM Thumb** para trabajar con cadenas mediante subrutinas en ensamblador.

## Funcionalidad

- `my_strcpy`: copia una cadena terminada en nulo.
- `my_capitalize`: convierte letras minúsculas ASCII a mayúsculas.
- `Project/main.c`: invoca ambas funciones con el texto `Hola Mundo!`.

## Contenido

- `Project/main.c`: programa principal en C.
- `Project/my_functions.s`: implementación de las subrutinas.
- `Lab4 - Microprocesadores.pdf`: reporte de la práctica.
- Archivos `.csolution.yml` y `.cproject.yml`: configuración del proyecto CMSIS.

## Requisitos y compilación

Se requiere CMSIS-Toolbox 2.12 o compatible y ARM Compiler 6 (AC6). El proyecto usa el target ARMCM4.

```bash
csolution convert Lab4_Angel_24003664.csolution.yml
cbuild Lab4_Angel_24003664.csolution.yml -c Project.Debug+ARMCM4
```
