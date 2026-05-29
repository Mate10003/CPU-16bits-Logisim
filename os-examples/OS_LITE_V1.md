# Sistema Operativo Minimalista - OS_Lite_v1

## 🎯 Concepto

OS_Lite_v1 es una versión ultraminimalista optimizada para sistemas con recursos limitados. Ideal para CPUs educativas o embebidas.

## 📋 Funcionalidades (Solo 4 Esenciales)

### 1️⃣ Calculadora Básica
```
CALCULADOR
+ Sumar
- Restar  
* Multiplicar
/ Dividir
E: Salir
```

### 2️⃣ Monitor de Sistema
```
SISTEM
CPU: 45%
RAM: 128KB / 512KB
TEMP: 38°C
UPT: 2h 15m
```

### 3️⃣ Terminal Simple
```
COMD
> help
> info
> calc
> status
> reboot
```

### 4️⃣ Gestor de Tareas
```
TASKS
[1] Calc      | RUNNING
[2] Monitor   | IDLE
[3] Terminal  | IDLE
End/Kill task: 
```

## 🏗️ Estructura de Memoria

```
0x0000-0x00FF: Vectores (256 bytes)
0x0100-0x0800: Kernel (2 KB)
0x0800-0x1000: Calc Module (2 KB)
0x1000-0x1400: Monitor Module (1 KB)
0x1400-0x1800: Terminal Module (1 KB)
0x1800-0x2000: Task Manager (2 KB)
0x2000-0xFFFF: Datos y Stack (62 KB)
```

**Total: ~72 KB**

## 🔄 Flujo Principal

```
BOOT
  ↓
Init Kernel
  ↓
Show Menu
  ↓
Wait Input (1-4)
  ↓
Execute Task
  ↓
Return Menu
  ↓
Loop
```

## 💾 Funciones Core

| Función | Tamaño | Propósito |
|---------|--------|----------|
| init() | 128B | Inicialización |
| menu() | 256B | Menú principal |
| calc() | 512B | Calculadora |
| monitor() | 256B | Monitor de sistema |
| terminal() | 384B | Terminal |
| taskman() | 256B | Gestor de tareas |
| interrupt() | 128B | Manejador de interrupciones |

## 🎮 Interacción

**Entrada:** Números (1-4) o letras (help, info, etc)
**Salida:** Texto en pantalla
**Latencia:** <100ms

## 📊 Ventajas

✅ Tamaño mínimo (~72 KB)
✅ Rápido (sin overhead)
✅ Fácil de modificar
✅ Ideal para aprendizaje
✅ Bajo consumo de recursos
✅ Funcionalidades esenciales

## ⚠️ Limitaciones

❌ Sin multitarea
❌ Sin gestor de archivos
❌ Sin networking
❌ Sin sistema de permisos
❌ Interfaz muy básica

## 🚀 Casos de Uso

- Educación (enseñanza de CPU)
- Sistemas embebidos simples
- Prototipado rápido
- Testing de hardware
- Demostración académica
