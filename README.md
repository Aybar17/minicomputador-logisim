<img src="assets/portada.svg" width="100%" alt="Minicomputador: procesador de 8 bits construido desde cero en Logisim, de las puertas lógicas a una CPU que ejecuta un programa">

Un procesador de 8 bits montado pieza a pieza en Logisim-evolution. Empieza con puertas lógicas y sumadores de 1 bit y termina con un computador que lee instrucciones de una ROM, las decodifica y las ejecuta: carga datos de la memoria, opera con ellos en la ALU y guarda el resultado.

Lo hice en la asignatura Introducción a los Computadores, en 1.º del Grado en Ciencia de Datos e Inteligencia Artificial de la Universidad de Granada (curso 2026–27).

## De puertas lógicas a CPU

<img src="assets/capas.svg" width="100%" alt="Cuatro capas: componentes básicos, ALU y registros, memoria y control, y el computador completo">

| Archivo | Qué contiene |
|---|---|
| [`componentes.circ`](circuitos/componentes.circ) | Semisumador y sumador de 1 bit, sumador y restador de 8 bits, puertas AND/OR de 8 bits, multiplexores, biestables y registros de 8 bits. |
| [`alu_registros.circ`](circuitos/alu_registros.circ) | ALU de 8 bits (suma, OR, AND y resta), decodificadores 2→4 y 4→16 y banco de 4 registros de 8 bits. |
| [`minicomputador.circ`](circuitos/minicomputador.circ) | ROM de programa, RAM, contador de programa, unidad de control y el computador completo. |

## Arquitectura

<img src="assets/arquitectura.svg" width="100%" alt="Diagrama de la ruta de datos: PC, ROM, unidad de control, banco de registros, ALU, RAM y multiplexor de escritura">

En cada ciclo de reloj:

1. El **contador de programa (PC)** elige una de las 4 instrucciones de la **ROM**.
2. La instrucción se divide en campos. El **OpCode** va a la **unidad de control**, que activa las señales necesarias: qué operación hace la ALU (`AluOp`), si se escribe en un registro (`RegWrite`) o en memoria (`MemWrite`) y de dónde sale el dato que se guarda (`MemToReg`).
3. El **banco de registros** entrega los dos operandos a la **ALU**.
4. Un **multiplexor** elige qué se guarda en el registro destino: el resultado de la ALU o el dato leído de la **RAM**.
5. El PC avanza a la siguiente instrucción.

La RAM tiene 4 posiciones de 8 bits. M0 y M1 se cargan con los datos de entrada del programa y M2 y M3 son las posiciones en las que se puede escribir.

## Formato de instrucción

<img src="assets/instruccion.svg" width="100%" alt="Formato de instrucción de 16 bits con el ejemplo 0x0D80">

| OpCode | Instrucción | Qué hace |
|---|---|---|
| `0000` | `add  Rd, Rs1, Rs2` | Rd ← Rs1 + Rs2 |
| `0001` | `or   Rd, Rs1, Rs2` | Rd ← Rs1 OR Rs2 |
| `0010` | `and  Rd, Rs1, Rs2` | Rd ← Rs1 AND Rs2 |
| `0011` | `sub  Rd, Rs1, Rs2` | Rd ← Rs1 − Rs2 |
| `0100` | `load  Rd, M[addr]` | Rd ← M[addr] |
| `0101` | `store Rs1, M[addr]` | M[addr] ← Rs1 |

## Programa de ejemplo

<img src="assets/programa.svg" width="100%" alt="Traza del programa: load R1 M0, load R2 M1, add R3 R1 R2, store R3 M2; resultado M2 igual a 27">

Cambiando solo el OpCode de la tercera instrucción, el mismo programa hace las otras operaciones:

| Instrucción 3 | Operación | Con M0 = 12 y M1 = 15 | M2 al final |
|---|---|---|---|
| `0x0D80` | suma | 12 + 15 | `0x1B` (27) |
| `0x1D80` | OR | `0x0C` OR `0x0F` | `0x0F` |
| `0x2D80` | AND | `0x0C` AND `0x0F` | `0x0C` |
| `0x3D80` | resta | 12 − 15 | `0xFD` (−3 en complemento a 2) |

## Cómo probarlo

1. Instala [Logisim-evolution](https://github.com/logisim-evolution/logisim-evolution/releases) (los circuitos están guardados con la versión 5.0.0).
2. Descarga la carpeta [`circuitos`](circuitos) completa. Los tres archivos tienen que estar juntos, porque cada uno usa los circuitos de los anteriores como biblioteca.
3. Abre `minicomputador.circ`. El circuito principal, `main`, ya trae cargado el programa de la suma.
4. Activa el reloj desde el menú **Simular** (atajo `Ctrl+K`) y observa cómo cambian `PC`, `DataToWrite` y `M2`.

Para probar otro programa, cambia las constantes de 16 bits que entran por `W0`–`W3` (las instrucciones) y las de 8 bits que entran por `WM0` y `WM1` (los datos).

## Próximos pasos

- Instrucciones de salto, para poder escribir bucles.
- Una ROM más grande, con más de 4 instrucciones.
- Un pequeño ensamblador en Python que traduzca `add R3, R1, R2` a `0x0D80`.

---

<sub>José Luis Aybar Gutiérrez · [GitHub](https://github.com/Aybar17) · [LinkedIn](https://www.linkedin.com/in/joseluis-aybar-gutierrez-971215349)</sub>
