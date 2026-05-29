# Guía Completa: Construir Circuitos en Logisim

## 📋 Requisitos
- Logisim 2.7.1+ instalado
- RAM mínima: 2GB
- Tiempo: ~3-4 horas para todos los circuitos

---

## 🔧 CIRCUITO 1: ALU (Unidad Aritmético-Lógica)

### Paso 1: Crear nuevo proyecto
```
1. Abre Logisim
2. File > New
3. Project > Edit Circuit Template
   - Nombre: "ALU"
   - Ancho: 32
   - Altura: 24
```

### Paso 2: Definir puertos de entrada/salida
```
Entradas (lado izquierdo):
- A[15:0]      (16 bits) - Operando A
- B[15:0]      (16 bits) - Operando B  
- Op[3:0]      (4 bits)  - Código de operación

Salidas (lado derecho):
- Result[15:0] (16 bits) - Resultado
- Flags[3:0]   (4 bits)  - Zero, Overflow, Carry, Negative
```

### Paso 3: Agregar componentes (Wiring)

```
A. Sumador de 16 bits (para ADD y SUB):
   - Arrastra: Arithmetic > Adder
   - Tamaño: 16 bits
   - Conecta: A → Adder.in1, B → Adder.in2
   - Salida: Adder.out → temp_sum

B. Restador (para SUB):
   - Negar B: Arithmetic > Negator
   - Tamaño: 16 bits
   - Conecta: B → Negator.in
   - Luego suma: A + (-B)

C. Operaciones Lógicas:
   - AND: Gates > AND Gate (16 instancias o AND multi-bit)
   - OR: Gates > OR Gate
   - XOR: Gates > XOR Gate
   - Conecta cada operación

D. Multiplexor (para seleccionar operación):
   - Arithmetic > Multiplexer
   - Entradas: 8 (para 8 operaciones)
   - Selector: Op[3:0]
   - Conecta todas las operaciones a las entradas
```

### Paso 4: Generador de Flags

```
Zero Flag:
- NOR reduction de todos los bits del resultado
- Conecta: Result[15:0] → NOR → Zero_flag

Carry Flag:
- Del sumador/restador (carry out)
- Conecta: Adder.carry_out → Carry_flag

Negative Flag:
- MSB del resultado
- Conecta: Result[15] → Negative_flag

Overflow Flag:
- Para suma: if ((A[15] == B[15]) && (A[15] != Result[15]))
- Conecta: Lógica de detección → Overflow_flag
```

### Paso 5: Verificación
```
Pruebas:
□ 5 + 3 = 8 (Op=0000)
□ 5 - 3 = 2 (Op=0001)
□ 5 & 3 = 1 (Op=0010)
□ 5 | 3 = 7 (Op=0011)
```

**Guardarlo como:** `ALU.circ`

---

## 🔧 CIRCUITO 2: Banco de Registros (8x16 bits)

### Paso 1: Crear circuito
```
File > New > Subcircuit
Nombre: "RegisterBank"
Tamaño: 40x24
```

### Paso 2: Puertos
```
Entradas:
- Data_In[15:0]   (16 bits) - Datos a escribir
- RegAddr[2:0]    (3 bits)  - Dirección de registro (0-7)
- WriteEnable     (1 bit)   - Habilitar escritura
- Clock           (1 bit)   - Señal de reloj

Salidas:
- Data_Out[15:0]  (16 bits) - Datos leídos
```

### Paso 3: Registros individuales
```
Para cada registro (8 registros totales):
1. Memory > Register (16 bits)
2. Conecta:
   - Clock → todas los registros
   - Data_In → todas los registros
   - WriteEnable → demultiplexor (según RegAddr)

Demultiplexor:
- Arithmetic > Demultiplexer
- Selector: RegAddr[2:0]
- Entradas de escritura: WriteEnable
```

### Paso 4: Lectura
```
Multiplexor para lectura:
- Arithmetic > Multiplexer
- Entradas: salida de los 8 registros
- Selector: RegAddr[2:0]
- Salida: Data_Out[15:0]
```

**Guardarlo como:** `RegisterBank.circ`

---

## 🔧 CIRCUITO 3: Unidad de Control (Control Unit)

### Paso 1: Crear circuito
```
File > New > Subcircuit
Nombre: "ControlUnit"
Tamaño: 48x28
```

### Paso 2: Puertos
```
Entrada:
- Instruction[15:0]  (16 bits) - Instrucción completa

Salidas:
- ALU_Op[3:0]        (4 bits)  - Operación ALU
- RegWrite           (1 bit)   - Habilitar escritura en registro
- RegRead            (1 bit)   - Habilitar lectura de registro
- MemWrite           (1 bit)   - Habilitar escritura en memoria
- MemRead            (1 bit)   - Habilitar lectura de memoria
- PCIncrement        (1 bit)   - Incrementar contador de programa
- ALU_SrcB[1:0]      (2 bits)  - Seleccionar fuente B (registro/inmediato)
```

### Paso 3: Decodificador de instrucción
```
Extrae campos de instrucción:
- Opcode = Instruction[15:12]
- Rd = Instruction[11:9]
- Rs1 = Instruction[8:6]
- Rs2 = Instruction[5:3]
- Flags = Instruction[2:0]

Usa: Wiring > Splitter
```

### Paso 4: Tabla de verdad (ROM para decodificación)
```
Memory > ROM
Contenido de ejemplo:

Opcode | ALU_Op | RegW | MemW | MemR | PCInc
-------|--------|------|------|------|-------
0000   | 0000   | 1    | 0    | 0    | 1     (ADD)
0001   | 0001   | 1    | 0    | 0    | 1     (SUB)
0010   | 0010   | 1    | 0    | 0    | 1     (AND)
0011   | 0011   | 1    | 0    | 0    | 1     (OR)
0100   | 0100   | 1    | 0    | 0    | 1     (XOR)
1000   | 1000   | 1    | 0    | 0    | 0     (LOAD)
1001   | 1001   | 0    | 1    | 0    | 1     (STORE)
```

**Guardarlo como:** `ControlUnit.circ`

---

## 🔧 CIRCUITO 4: Memoria RAM

### Paso 1: Crear circuito
```
File > New > Subcircuit
Nombre: "RAM"
Tamaño: 40x24
```

### Paso 2: Puertos
```
Entradas:
- Address[15:0]   (16 bits) - Dirección de memoria
- Data_In[15:0]   (16 bits) - Datos a escribir
- WriteEnable     (1 bit)   - Habilitar escritura
- ReadEnable      (1 bit)   - Habilitar lectura
- Clock           (1 bit)   - Señal de reloj

Salidas:
- Data_Out[15:0]  (16 bits) - Datos leídos
```

### Paso 3: Memoria
```
1. Memory > RAM (size = 64K x 16 bits)
2. Configurar:
   - Dirección: 16 bits
   - Datos: 16 bits
   - Profundidad: 65536 (64K)

3. Conectar:
   - Address → RAM address
   - Data_In → RAM data input
   - WriteEnable → RAM write enable
   - Clock → RAM clock
   - Data_Out ← RAM data output
```

### Paso 4: Agregar decodificador de chip select (opcional)
```
Para múltiples bancos de RAM:
- Address[15:14] → Chip Select
- Address[13:0] → Dirección local
```

**Guardarlo como:** `RAM.circ`

---

## 🔧 CIRCUITO 5: Contador de Programa (PC)

### Paso 1: Crear circuito
```
File > New > Subcircuit
Nombre: "ProgramCounter"
Tamaño: 30x16
```

### Paso 2: Puertos
```
Entradas:
- Next_PC[15:0]    (16 bits) - Siguiente dirección
- Load             (1 bit)   - Cargar nueva dirección
- Clock            (1 bit)   - Reloj
- Reset            (1 bit)   - Reset

Salidas:
- PC[15:0]         (16 bits) - PC actual
```

### Paso 3: Implementación
```
1. Registro de 16 bits
   - Memory > Register (16 bits)
   - Clock → reloj del registro

2. Multiplexor (para elegir entre cargar/incrementar)
   - Si Load=1: cargar Next_PC
   - Si Load=0: incrementar PC

3. Incrementador (+1)
   - Arithmetic > Adder
   - Entrada: PC actual
   - Constante: 1
   - Salida: PC + 1

4. Conexiones:
   - Si Load=1 → Next_PC → Registro
   - Si Load=0 → PC+1 → Registro
```

**Guardarlo como:** `ProgramCounter.circ`

---

## 🔧 CIRCUITO 6: CPU Principal

### Paso 1: Crear proyecto principal
```
File > New
Nombre: "CPU-16bit"
Tamaño: 60x40
```

### Paso 2: Importar subcircuitos
```
Project > Add Circuit
- Selecciona: ALU.circ
- Selecciona: RegisterBank.circ
- Selecciona: ControlUnit.circ
- Selecciona: RAM.circ
- Selecciona: ProgramCounter.circ
```

### Paso 3: Datapath completo
```
┌─────────────────────────────────────────────────┐
│                  CPU-16bit                      │
├─────────────────────────────────────────────────┤
│                                                 │
│  ┌──────────────────────────────────────────┐  │
│  │          Instruction Memory (ROM)        │  │
│  └────────────────┬─────────────────────────┘  │
│                   │ Instruction[15:0]          │
│  ┌────────────────▼──────────────────────────┐ │
│  │          Control Unit                    │ │
│  │  ┌──────────────────────────────────┐   │ │
│  │  │  Decodificador de Instrucción    │   │ │
│  │  └──────────────────────────────────┘   │ │
│  └────────────────┬──────────────────────────┘ │
│                   │ Señales de Control        │
│  ┌────────────────▼──────────────────────────┐ │
│  │     Registro de Instrucción (IR)         │ │
│  └────────────────┬──────────────────────────┘ │
│                   │                            │
│  ┌────────────────┴──────────────────────────┐ │
│  │         Banco de Registros                │ │
│  │   ┌──────────────────────────────────┐   │ │
│  │   │ R0-R7 (16 bits cada uno)         │   │ │
│  │   └──────────────────────────────────┘   │ │
│  └────────────────┬──────────────────────────┘ │
│                   │ Data_Out[15:0]            │
│  ┌────────────────┴──────────────────────────┐ │
│  │              ALU                         │ │
│  │   ┌──────────────────────────────────┐   │ │
│  │   │ Resultado[15:0]                  │   │ │
│  │   │ Flags[3:0]                       │   │ │
│  │   └──────────────────────────────────┘   │ │
│  └────────────────┬──────────────────────────┘ │
│                   │                            │
│  ┌────────────────▼──────────────────────────┐ │
│  │         Memoria RAM (64KB)               │ │
│  │   ┌──────────────────────────────────┐   │ │
│  │   │ Dirección: 16 bits               │   │ │
│  │   │ Datos: 16 bits                   │   │ │
│  │   └──────────────────────────────────┘   │ │
│  └────────────────┬──────────────────────────┘ │
│                   │                            │
│  ┌────────────────▼──────────────────────────┐ │
│  │    Contador de Programa (PC)             │ │
│  │   ┌──────────────────────────────────┐   │ │
│  │   │ Valor actual: [15:0]             │   │ │
│  │   └──────────────────────────────────┘   │ │
│  └────────────────────────────────────────────┘ │
│                                                 │
└─────────────────────────────────────────────────┘
```

### Paso 4: Conexiones principales
```
1. Fetch:
   PC → Instruction Memory Address
   ROM Output → Instruction Register

2. Decode:
   Instruction Register → Control Unit
   Control Unit → todas las señales de control

3. Execute:
   Registro Bank Output A,B → ALU
   Control Unit Op → ALU Operation
   ALU Output → Registro Bank Input

4. Memory:
   ALU Output → RAM Address
   RAM Output → Registro Bank o ALU

5. Write-Back:
   ALU Result o RAM Output → Registro seleccionado
```

### Paso 5: Agregad entrada/salida simulada
```
1. Input:
   - Pin de entrada numérica para instrucciones
   - Pin de entrada para datos

2. Output:
   - Salida de resultado (16 bits hexadecimal)
   - Display de estado del programa
   - LEDs indicadores de flags
```

**Guardarlo como:** `CPU-16bit.circ`

---

## 🧪 Pruebas de Verificación

### Test 1: ALU Básica
```
Entrada: A=5, B=3, Op=0000 (ADD)
Esperado: Result=8, Zero=0, Overflow=0
```

### Test 2: Suma y Resta
```
Test ADD: 100 + 50 = 150
Test SUB: 100 - 50 = 50
```

### Test 3: Operaciones Lógicas
```
Test AND: 0xFF & 0x0F = 0x0F
Test OR:  0xF0 | 0x0F = 0xFF
```

### Test 4: Banco de Registros
```
Escribir en R1: Dato=42
Leer R1: Esperado=42
```

### Test 5: Ciclo Completo
```
1. Cargar instrucción desde ROM
2. Decodificar en Control Unit
3. Ejecutar en ALU
4. Guardar resultado en registro
5. Incrementar PC
```

---

## 📚 Recursos Adicionales

- **Tutorial oficial Logisim**: http://cburch.com/logisim/
- **Tablas de instrucciones**: Ver `architecture/ARCHITECTURE.md`
- **Ejemplos en YouTube**: Buscar "Logisim CPU tutorial"

---

## ✅ Checklist de Finalización

- [ ] ALU.circ creado y probado
- [ ] RegisterBank.circ creado y probado
- [ ] ControlUnit.circ creado y probado
- [ ] RAM.circ creado y probado
- [ ] ProgramCounter.circ creado y probado
- [ ] CPU-16bit.circ con todos los componentes integrados
- [ ] Pruebas básicas pasadas
- [ ] Carga exitosa de OS_Text_v2 en RAM

---

**Tiempo estimado total: 3-4 horas**
**Dificultad: Media**
