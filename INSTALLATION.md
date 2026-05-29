# Guía de Instalación

## 🎯 Requisitos Previos

- **Java 8 o superior**
- **Logisim** (versión 2.7.1+)
- **Git** (opcional, para clonar el repositorio)
- **Mínimo 2GB RAM**
- **Pantalla: 1024x768 o superior**

## 📥 Paso 1: Descargar Logisim

```bash
# Linux/macOS
curl -O http://cburch.com/logisim/2.7.1/logisim-2.7.1.jar

# O descarga manualmente desde:
# http://cburch.com/logisim/
```

## 📦 Paso 2: Clonar el Repositorio

```bash
git clone https://github.com/Mate10003/CPU-16bits-Logisim.git
cd CPU-16bits-Logisim
```

## 🏗️ Paso 3: Estructura de Directorios

```
CPU-16bits-Logisim/
├── README.md
├── INSTALLATION.md
├── architecture/
│   └── ARCHITECTURE.md
├── logisim-circuits/
│   ├── CPU-16bit.circ
│   ├── ALU.circ
│   ├── ControlUnit.circ
│   └── RAM.circ
├── os/
│   ├── OS_Text_v2
│   └── OS_TEXT_V2_ANALYSIS.md
└── os-examples/
    ├── OS_ENHANCED_V1.md
    ├── OS_LITE_V1.md
    └── OS_MULTITASK_V1.md
```

## 🚀 Paso 4: Ejecutar Logisim

### En Linux/macOS:
```bash
java -jar logisim-2.7.1.jar logisim-circuits/CPU-16bit.circ
```

### En Windows:
```cmd
java -jar logisim-2.7.1.jar logisim-circuits\CPU-16bit.circ
```

## 💾 Paso 5: Cargar OS_Text_v2 en RAM

1. Abre el archivo `logisim-circuits/CPU-16bit.circ`
2. Haz clic derecho en **RAM1**
3. Selecciona **Load Image**
4. Carga el archivo `os/OS_Text_v2`
5. La RAM se precarga con el SO

## ⚙️ Paso 6: Configurar la Simulación

1. Haz clic en **Simulate** → **Timing**
2. Establece frecuencia: **1 MHz** (1000 ns por ciclo)
3. Haz clic en **Simulate** → **Ticks Enabled**
4. Acelera si es necesario: **Ctrl + >**

## ▶️ Paso 7: Ejecutar

1. Haz clic en **Simulate** → **Run**
2. El programa debe mostrar el menú principal
3. Usa el teclado para seleccionar opciones (1-5)

## 🧪 Verificación

### Checklist de Prueba:

- [ ] Logisim carga sin errores
- [ ] CPU-16bit.circ se abre correctamente
- [ ] RAM1 carga OS_Text_v2
- [ ] Menú principal aparece en pantalla
- [ ] Se puede seleccionar opción 1 (Text Programs)
- [ ] Regresa al menú correctamente
- [ ] No hay mensajes de error

## 🔧 Troubleshooting

### Error: "File not found: logisim-2.7.1.jar"
```bash
# Asegúrate de estar en el directorio correcto
ls -la logisim-*.jar

# O descárgalo nuevamente
wget http://cburch.com/logisim/2.7.1/logisim-2.7.1.jar
```

### Error: "Cannot read OS_Text_v2"
```bash
# Verifica que el archivo existe
ls -la os/OS_Text_v2

# Verifica permisos
chmod 644 os/OS_Text_v2
```

### Error: "Java not found"
```bash
# Instala Java
# Ubuntu/Debian
sudo apt-get install default-jre

# macOS
brew install java

# Verifica instalación
java -version
```

### Simulación muy lenta
```
1. Reduce zoom en Logisim (Ctrl + -)
2. Aumenta frecuencia de reloj
3. Desactiva visualización de señales innecesarias
```

## 📚 Próximos Pasos

1. Lee `architecture/ARCHITECTURE.md` para entender la CPU
2. Explora `os/OS_TEXT_V2_ANALYSIS.md` para conocer el SO actual
3. Revisa `os-examples/` para ver versiones alternativas
4. Modifica los circuitos según tus necesidades

## 💡 Tips

- **Guardar trabajo:** Ctrl + S regularmente
- **Zoom:** Ctrl + / (zoom in), Ctrl + - (zoom out)
- **Ayuda:** F1 en Logisim
- **Simulación:** Usa breakpoints para debugging

## 🤝 Soporte

Para reportar problemas o sugerencias:
1. Crea una issue en GitHub
2. Describe el problema detalladamente
3. Incluye tu SO y versión de Java
4. Adjunta capturas de pantalla si es relevante

## 📖 Recursos Adicionales

- [Documentación de Logisim](http://cburch.com/logisim/)
- [Arquitectura de Computadoras](https://en.wikipedia.org/wiki/Computer_architecture)
- [Lenguaje Ensamblador](https://en.wikipedia.org/wiki/Assembly_language)

## ✅ ¡Listo!

¡Ahora tienes el proyecto CPU-16bits-Logisim instalado y listo para usar! 🎉
