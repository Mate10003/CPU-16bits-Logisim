# Arquitectura CPU 16-bit

## 1. Componentes Principales

### 1.1 ALU (Unidad Aritmético-Lógica)
**Entradas:**
- A (16 bits) - Primer operando
- B (16 bits) - Segundo operando
- Opcode (4 bits) - Selecciona operación

**Salidas:**
- Result (16 bits) - Resultado de la operación
- Flags (4 bits) - Zero, Overflow, Carry, Negative

**Operaciones soportadas:**
```
0000: ADD   (A + B)
0001: SUB   (A - B)
0010: AND   (A & B)
0011: OR    (A | B)
0100: XOR   (A ^ B)
0101: INC   (A + 1)
0110: DEC   (A - 1)
0111: SHL   (A << 1)
1000: SHR   (A >> 1)
1001: NOR   (~(A | B))
1010: NAND  (~(A & B))
1011: MUL   (A * B)
```

### 1.2 Control Unit (Unidad de Control)
**Funciones:**
- Decodifica instrucciones (Instruction Register)
- Genera señales de control (16 bits)
- Maneja el Program Counter
- Controla ciclos de fetch-decode-execute

**Entrada:**
- Instrucción (16 bits)

**Salidas:**
- Señales de control para cada componente
- Address para memoria
- Read/Write enable

### 1.3 Registros (8 registros x 16 bits)
```
R0: Acumulador
R1: Contador temporal
R2: Dirección base
R3: Índice
R4: Bandera de estado
R5: Contador de programa (PC)
R6: Stack pointer
R7: Propósito general
```

### 1.4 Memoria
**RAM1 (64KB):** Contiene el SO y programas
**RAM2 (32KB):** Pila y datos temporales

## 2. Ciclo de Ejecución

```
┌─────────────┐
│   FETCH     │  - Obtiene instrucción de memoria
├─────────────┤
│   DECODE    │  - Decodifica la instrucción
├─────────────┤
│  EXECUTE    │  - Ejecuta operación en ALU
├─────────────┤
│  MEMORY     │  - Accede a memoria si es necesario
├─────────────┤
│ WRITE-BACK  │  - Escribe resultado en registro
└─────────────┘
```

## 3. Set de Instrucciones (ISA)

### Formato de Instrucción (16 bits)
```
15-14 | 13-10 | 9-6 | 5-2 | 1-0
OPCODE|  RD   | RS1 | RS2 | FLAGS
```

### Tipos de Instrucción

**Tipo R (Registro-Registro):**
```
OPCODE RD RS1 RS2
```
Ejemplo: ADD R1, R2, R3

**Tipo I (Registro-Inmediato):**
```
OPCODE RD RS1 IMM
```
Ejemplo: ADDI R1, R2, 100

**Tipo J (Salto):**
```
OPCODE OFFSET
```
Ejemplo: JMP 0x1000

## 4. Bandera de Estados (Flags)

```
Bit 0: Zero (Z)      - Resultado es cero
Bit 1: Overflow (V)  - Desbordamiento
Bit 2: Carry (C)     - Acarreo
Bit 3: Negative (N)  - Resultado negativo
```

## 5. Diagrama de Datapath

```
┌────────────────────────────────────────────┐
│         MEMORIA ROM (Instrucciones)        │
└────────────────────────────────────────────┘
           ↓
┌────────────────────────────────────────────┐
│    INSTRUCTION REGISTER (IR)  [16 bits]    │
└────────────────────────────────────────────┘
           ↓
┌────────────────────────────────────────────┐
│      CONTROL UNIT (Decodificador)          │
└────────────────────────────────────────────┘
           ↓
      ┌────┴────┬────┬────┐
      ↓         ↓    ↓    ↓
┌──────────┐ ┌──────────┐ ┌──────────┐
│REGISTROS │ │   ALU    │ │ MEMORIA  │
│          │ │          │ │ RAM1/RAM2│
└──────────┘ └──────────┘ └──────────┘
      ↑         ↑    ↑
      └────┬────┴────┘
           ↓
┌────────────────────────────────────────────┐
│        PROGRAM COUNTER (PC) [16 bits]      │
└────────────────────────────────────────────┘
```

## 6. Timing

- **Frecuencia base:** 1 MHz (configurable en Logisim)
- **Ciclos por instrucción:** 5 ciclos (FETCH, DECODE, EXECUTE, MEMORY, WRITEBACK)
- **Tiempo de ciclo:** 5 µs

## 7. Interrupciones

```
Vector de Interrupciones (Dirección 0x0000-0x00FF):
0x00: Reset
0x01: Timer
0x02: I/O
0x03: Reserved
```

## 8. Convenciones de Llamadas

```
Argumentos:   R1, R2, R3, R4
Valor retorno: R1
Registros preservados: R5, R6, R7
```
