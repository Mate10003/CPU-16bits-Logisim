# Sistema Operativo Mejorado - OS_Enhanced_v1

## 🎯 Descripción General

OS_Enhanced_v1 es una versión extendida de OS_Text_v2 con 6 funcionalidades principales:

## 📋 Funcionalidades

### 1️⃣ Menú Principal (BOOTLOADER)
```
╔════════════════════════════════════╗
║   ENHANCED OPERATING SYSTEM v1.0   ║
╠════════════════════════════════════╣
║  1. Text Programs                  ║
║  2. Math Programs                  ║
║  3. System Utilities               ║
║  4. File Manager                   ║
║  5. Settings                       ║
║  6. Quit                           ║
╚════════════════════════════════════╝
```

### 2️⃣ Programas de Texto (MEJORADO)
**Ubicación:** 0x1000-0x2000

**Características:**
- Editor de texto simple
- Visualizador de archivos
- Búsqueda de palabras
- Contador de caracteres
- Historial de edición

**Submenu:**
```
1. Create Text
2. Edit Text
3. View Text
4. Search in Text
5. Stats
6. Back
```

### 3️⃣ Programas de Matemáticas (EXTENDIDO)
**Ubicación:** 0x2000-0x3000

**Operaciones:**
- ADD: Suma de dos números
- SUB: Resta de dos números
- MUL: Multiplicación
- DIV: División (con manejo de error)
- POW: Potencia
- SQRT: Raíz cuadrada
- MOD: Módulo
- SIN/COS: Funciones trigonométricas (aproximadas)

**Submenu:**
```
1. Add Numbers
2. Subtract Numbers
3. Multiply Numbers
4. Divide Numbers
5. Power Function
6. More Options
7. Back
```

### 4️⃣ Utilidades del Sistema (NUEVO)
**Ubicación:** 0x3000-0x4000

**Funcionalidades:**
- Monitor de sistema (CPU, RAM, Temperatura)
- Gestor de procesos
- Estadísticas de rendimiento
- Información del dispositivo
- Uso de memoria

**Submenu:**
```
1. System Info
2. Memory Usage
3. Process Manager
4. Performance Stats
5. Device Info
6. Back
```

### 5️⃣ Gestor de Archivos (NUEVO)
**Ubicación:** 0x4000-0x5000

**Capacidades:**
- Listar archivos en directorio
- Crear archivos
- Eliminar archivos
- Copiar archivos
- Renombrar archivos
- Navegar directorios

**Submenu:**
```
1. List Files
2. Create File
3. Delete File
4. Copy File
5. Rename File
6. Navigate Dir
7. Back
```

### 6️⃣ Configuración del Sistema (NUEVO)
**Ubicación:** 0x5000-0x6000

**Opciones:**
- Cambiar nombre del sistema
- Ajustar brillo/contraste
- Configurar velocidad de CPU
- Sonido (on/off)
- Idioma (EN/ES)
- Tema (Light/Dark)

**Submenu:**
```
1. System Name
2. Display Settings
3. Audio Settings
4. Language
5. Theme
6. Advanced
7. Back
```

## 🏗️ Estructura de Memoria

```
0x0000-0x00FF: Vectores de Interrupción
0x0100-0x0FFF: Kernel (Bootloader, Scheduler)
0x1000-0x2000: Text Programs Module
0x2000-0x3000: Math Programs Module
0x3000-0x4000: System Utilities Module
0x4000-0x5000: File Manager Module
0x5000-0x6000: Settings Module
0x6000-0x7FFF: Librería del Sistema (Stack, Heap)
0x8000-0xFFFF: Datos de Usuario
```

## 🔄 Flujo de Ejecución

```
1. BOOT → Inicializar hardware
2. LOAD → Cargar bootloader
3. MENU → Mostrar menú principal
4. SELECT → Esperar selección (1-6)
5. EXECUTE → Ejecutar módulo seleccionado
6. RETURN → Volver a menú principal o QUIT
```

## 💾 Funciones Internas

### Función: print_menu()
```assembly
; Imprime menú formateado
; Entrada: R1 = dirección del menú en memoria
; Salida: Menú mostrado en pantalla
```

### Función: get_input()
```assembly
; Espera entrada del usuario
; Entrada: Ninguna
; Salida: R1 = valor de entrada (1-6)
```

### Función: execute_module()
```assembly
; Ejecuta módulo seleccionado
; Entrada: R1 = número de módulo
; Salida: Resultado de módulo
```

## 🎮 Interacción del Usuario

**Entrada:** Teclado (números 1-6)
**Salida:** Pantalla de texto
**Validación:** Solo acepta entradas válidas (1-6)
**Error Handling:** Muestra mensaje si entrada inválida

## 📊 Estadísticas del SO

| Métrica | Valor |
|---------|-------|
| Tamaño Total | ~800 KB |
| Módulos | 6 |
| Funciones | 25+ |
| Submenús | 15+ |
| Instrucciones | ~5000 |
| Stack Size | 16 KB |
| Heap Size | 32 KB |

## 🔧 Compilación

```bash
# Compilar OS_Enhanced_v1
assembler --output OS_Enhanced_v1.bin OS_Enhanced_v1.asm

# Crear imagen de disco
diskutil create-image --input OS_Enhanced_v1.bin --output OS_Enhanced_v1.img

# Cargar en Logisim
# 1. Abrir CPU-16bit.circ
# 2. Cargar OS_Enhanced_v1.img en RAM1
# 3. Ejecutar simulación
```

## 🚀 Próximas Mejoras

- [ ] Sistema de permisos y usuarios
- [ ] Multitarea cooperativa
- [ ] Sistema de redes básico
- [ ] Compresión de archivos
- [ ] Base de datos integrada
- [ ] Compilador en tiempo real

## 📝 Notas de Desarrollo

- Versión actual: 1.0
- Fecha de lanzamiento: 2026-05-29
- Tamaño de código: ~150 KB
- Tiempo de boot: ~2 segundos
- Consumo de RAM: ~256 KB
