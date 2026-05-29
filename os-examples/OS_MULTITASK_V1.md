# Sistema Operativo Multitarea - OS_MultiTask_v1

## 🎯 Concepto Avanzado

OS_MultiTask_v1 implementa multitarea cooperativa permitiendo que múltiples programas compartan tiempo de CPU.

## 📋 Funcionalidades (4 Aplicaciones + Kernel)

### 1️⃣ Editor de Texto Multitarea
- Escritura en tiempo real
- Búsqueda y reemplazo
- Múltiples buffers abiertos
- Historial de deshacer/rehacer

### 2️⃣ Calculadora Avanzada
- Operaciones complejas
- Gráficos de funciones
- Variables almacenadas
- Historial de cálculos

### 3️⃣ Monitor de Sistema en Tiempo Real
- CPU Usage Graph
- Memory Leak Detector
- Temperature Monitor
- Performance Metrics

### 4️⃣ Debugger Integrado
- Breakpoints
- Paso a paso (step-into)
- Inspección de registros
- Análisis de memoria

## 🏗️ Arquitectura del Kernel

```
┌─────────────────────────────────────┐
│      SCHEDULER (Round Robin)        │
├─────────────────────────────────────┤
│  Proc[0]  Proc[1]  Proc[2]  Proc[3]│
│  (Text)   (Calc)   (Monitor)(Debug) │
├─────────────────────────────────────┤
│      CONTEXT SWITCHER               │
├─────────────────────────────────────┤
│      INTERRUPT HANDLER              │
├─────────────────────────────────────┤
│      MEMORY MANAGER                 │
└─────────────────────────────────────┘
```

## 📊 Tabla de Procesos (PCB)

```
PCB[0]:
  PID: 1
  STATE: RUNNING
  PC: 0x1000
  SP: 0x8000
  Registers: R0-R7 saved
  Priority: 2

PCB[1]:
  PID: 2
  STATE: READY
  PC: 0x2000
  SP: 0x9000
  Registers: R0-R7 saved
  Priority: 2

PCB[2]:
  PID: 3
  STATE: READY
  PC: 0x3000
  SP: 0xA000
  Registers: R0-R7 saved
  Priority: 3

PCB[3]:
  PID: 4
  STATE: BLOCKED
  PC: 0x4000
  SP: 0xB000
  Registers: R0-R7 saved
  Priority: 1
```

## ⏱️ Scheduling

**Algoritmo:** Round Robin con preemption
**Time Slice:** 100 ms
**Contexto:** 8 registros x 16 bits = 128 bits

```
Tiempo: 0ms
┌─ Proc0 (100ms) ─┐
100ms
├─ Proc1 (100ms) ─┤
200ms
├─ Proc2 (100ms) ─┤
300ms
├─ Proc3 (100ms) ─┤
400ms
└─ Proc0 (100ms) ─┘
500ms
```

## 💾 Memoria

```
0x0000-0x00FF: Vectores (256 bytes)
0x0100-0x0800: Kernel & Scheduler (2 KB)
0x0800-0x2000: Proc0 Code (5 KB)
0x2000-0x3800: Proc1 Code (5 KB)
0x3800-0x5000: Proc2 Code (5 KB)
0x5000-0x6800: Proc3 Code (5 KB)
0x6800-0x7000: PCB Tables (2 KB)
0x7000-0xFFFF: Stack Shared (35 KB)
```

## 🔄 Context Switch

```assembly
; CONTEXT_SWITCH(from_proc, to_proc)
; 1. Guardar estado actual
   SAVE_REGS R0-R7 → PCB[from_proc].regs
   SAVE_PC   PC    → PCB[from_proc].pc
   SAVE_SP   SP    → PCB[from_proc].sp
   
; 2. Cambiar estado del proceso
   PCB[from_proc].state = READY
   PCB[to_proc].state = RUNNING
   
; 3. Cargar nuevo contexto
   LOAD_REGS PCB[to_proc].regs → R0-R7
   LOAD_PC   PCB[to_proc].pc   → PC
   LOAD_SP   PCB[to_proc].sp   → SP
   
; 4. Reanudar ejecución
   JMP new_pc
```

## 🎯 IPC (Inter-Process Communication)

### Message Queue
```
QUEUE[0]:
  ├─ Message[0]: "Type=1, Data=0x1234"
  ├─ Message[1]: "Type=2, Data=0x5678"
  └─ Message[2]: "Type=3, Data=0x9ABC"
```

### Shared Memory
```
SHARED_MEM[0x7000-0x7400]:
  Global_Var[0] = 0x1000
  Global_Var[1] = 0x2000
  Lock[0] = 0 (unlocked)
```

## 🔐 Sincronización

### Mutex (Mutual Exclusion)
```
LOCK(mutex):
  if (mutex.owner == NULL):
    mutex.owner = current_proc
  else:
    current_proc.state = BLOCKED
    add_to_wait_queue(mutex.waiters, current_proc)

UNLOCK(mutex):
  mutex.owner = NULL
  wakeup(mutex.waiters[0])
```

## 📈 Estadísticas

| Métrica | Valor |
|---------|-------|
| Procesos máx | 4 |
| Time Slice | 100 ms |
| Context Size | 128 bits |
| Overhead | ~5% |
| Tamaño SO | ~400 KB |
| Aplicaciones | 4 |

## 🚀 Características Avanzadas

✅ Multitarea cooperativa
✅ Context switching
✅ Message queue
✅ Shared memory
✅ Mutex locks
✅ Priority scheduling
✅ Event handling
✅ Estadísticas en vivo

## 🔧 Compilación

```bash
# Compilar kernel
assembler --output kernel.bin OS_MultiTask_kernel.asm

# Compilar procesos
assembler --output proc0.bin text_editor.asm
assembler --output proc1.bin calculator.asm
assembler --output proc2.bin monitor.asm
assembler --output proc3.bin debugger.asm

# Enlazar imagen
linker --kernel kernel.bin \
       --proc0 proc0.bin \
       --proc1 proc1.bin \
       --proc2 proc2.bin \
       --proc3 proc3.bin \
       --output OS_MultiTask_v1.img
```

## 📝 Diagrama de Estados

```
    ┌─────────┐
    │  NUEVO  │
    └────┬────┘
         ↓
    ┌─────────┐
    │  READY  │←──────┐
    └────┬────┘       │
         ↓            │
    ┌──────────┐      │
    │ RUNNING  │─→┐   │
    └────┬─────┘  │   │
         ↓        │   │
    ┌────────┐    │   │
    │BLOCKED │    ├─→─┘
    └────┬───┘    │
         ↓        │
    ┌────────┐    │
    │WAITING │────┘
    └────┬───┘
         ↓
    ┌─────────┐
    │TERMINADO│
    └─────────┘
```
