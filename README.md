# CPU 16-bit en Logisim

Proyecto educativo de implementación de una CPU de 16 bits en Logisim con:
- **ALU** (Unidad Aritmético-Lógica)
- **Control Unit** (Unidad de Control)
- **CPU Main** (CPU Principal)
- **Sistema Operativo** preloaded en RAM1

## 📋 Contenido

- `/architecture/` - Especificación de arquitectura
- `/logisim-circuits/` - Circuitos Logisim
- `/os/` - Análisis del OS_Text_v2
- `/os-examples/` - Ejemplos de SOs alternativos
- `/documentation/` - Documentación completa

## 🚀 Inicio Rápido

1. Descarga Logisim desde http://cburch.com/logisim/
2. Abre los archivos `.circ` en `/logisim-circuits/`
3. Carga `OS_Text_v2` en la RAM1
4. Ejecuta la simulación

## 📚 Documentación

### Arquitectura
- CPU de 16 bits
- Set de instrucciones tipo MIPS simplificado
- Memoria: 64KB RAM
- Registros: 8 registros de propósito general

### Instrucciones Soportadas
- **Aritméticas**: ADD, SUB, INC, DEC
- **Lógicas**: AND, OR, XOR
- **Desplazamientos**: SHL, SHR
- **Control**: JMP, JZ, JNZ
- **I/O**: LOAD, STORE

## 🎯 Proyecto

Este proyecto permite:
- Estudiar la arquitectura de una CPU
- Modificar y mejorar OS_Text_v2
- Crear versiones alternativas del SO
- Entender el funcionamiento de operaciones de bajo nivel

## 📖 Estructura del OS

El OS_Text_v2 incluye:
1. **Text Programs** - Programas de texto
2. **Math Programs** - Operaciones matemáticas
3. **Reset** - Reinicio del sistema
4. **Menu** - Sistema de menú interactivo
5. **Quit** - Salida del SO

## ⚙️ Requisitos Mínimos

- Java 8+
- Logisim (recomendado)
- 2GB RAM
- Monitor con resolución 1024x768 mínimo

## 📝 Licencia

Este proyecto es de código abierto para fines educativos.
