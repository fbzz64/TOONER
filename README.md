# TOONER - Multi-Format Data Converter

🔄 Conversor web universal entre múltiples formatos de datos: **JSON ⟷ TOON ⟷ YAML ⟷ CSV ⟷ XML**

## 🎯 ¿Qué es esto?

TOONER es una herramienta web potente y versátil que convierte entre múltiples formatos de datos populares, con soporte especial para **TOON** (Token-Oriented Object Notation), un formato compacto diseñado específicamente para reducir el uso de tokens al pasar datos estructurados a modelos de lenguaje (LLMs).

## ✨ Características

### Conversión Multi-Formato
- ✅ **JSON** - Formato estándar de datos
- ✅ **TOON** - Optimizado para LLMs (30-60% menos tokens)
- ✅ **YAML** - Configuraciones legibles (Docker, Kubernetes, CI/CD)
- ✅ **CSV** - Datos tabulares para Excel y análisis
- ✅ **XML** - APIs legacy y sistemas empresariales

### Funcionalidades
- 🔄 **Conversión bidireccional** entre todos los formatos
- 📁 **Carga de archivos** con auto-detección de formato
- 📋 **Copia rápida** al portapapeles
- 💾 **Descarga** con extensión correcta (.json, .toon, .yaml, .csv, .xml)
- 📊 **Estadísticas** de reducción de tamaño
- ⇄ **Intercambio rápido** entre formatos de entrada/salida
- 🎨 **Interfaz moderna** y responsive
- ⚡ **100% cliente** - Sin servidor, funciona offline

## 🚀 Uso

### Online

1. Abre `index.html` en tu navegador
2. Selecciona el formato de entrada y salida
3. Pega tus datos o carga un archivo
4. Haz clic en "Convertir"
5. Copia o descarga el resultado

### Local

```bash
# Clona el repositorio
git clone https://github.com/Fabrizio-64-rgb/TOONER.git

# Abre el archivo en tu navegador
cd TOONER
open index.html  # macOS
# o
start index.html  # Windows
# o
xdg-open index.html  # Linux
```

## 📖 ¿Qué es TOON?

TOON (Token-Oriented Object Notation) es un formato de serialización compacto diseñado para optimizar la entrada de datos a modelos de lenguaje.

### Ventajas de TOON

- **Eficiencia**: 30-60% menos tokens en arrays grandes vs JSON
- **Estructura explícita**: Incluye marcadores de longitud `[N]` y campos `{campo1,campo2}`
- **Sintaxis minimalista**: Elimina llaves, corchetes y comillas innecesarias
- **Determinismo**: Formato consistente y predecible
- **Optimizado para LLMs**: Diseñado para prompts con datos estructurados

### Ejemplo de conversión JSON ↔ TOON

**JSON:**
```json
{
  "users": [
    {"id": 1, "name": "Alice", "email": "alice@example.com", "role": "admin"},
    {"id": 2, "name": "Bob", "email": "bob@example.com", "role": "user"}
  ]
}
```

**TOON:**
```
users[2]{id,name,email,role}:
 1,Alice,alice@example.com,admin
 2,Bob,bob@example.com,user
```

**Ahorro**: ~40% menos caracteres 🎉

## 🎯 Casos de uso

### TOON es perfecto para:
- ✅ Arrays uniformes de objetos (tablas de datos)
- ✅ Datasets con estructura repetitiva
- ✅ Logs estructurados para análisis
- ✅ Datos para fine-tuning de modelos
- ✅ Prompts con datos tabulares para LLMs
- ✅ Reducir costos en APIs de LLMs (menos tokens = menos $$$)

### Otros formatos útiles para:
- **YAML**: Archivos de configuración, Docker Compose, Ansible
- **CSV**: Importar/exportar desde Excel, análisis de datos
- **XML**: Integración con sistemas legacy, SOAP APIs
- **JSON**: APIs REST, configuraciones modernas, almacenamiento

## 💡 Ejemplos de uso

### Convertir JSON a TOON para LLM
```javascript
// Antes (JSON - 150 tokens aproximadamente)
{
  "products": [
    {"id": 1, "name": "Laptop", "price": 999, "stock": 15},
    {"id": 2, "name": "Mouse", "price": 25, "stock": 100}
  ]
}

// Después (TOON - ~90 tokens aproximadamente) ✨
products[2]{id,name,price,stock}:
 1,Laptop,999,15
 2,Mouse,25,100
```

### Convertir CSV a JSON
```csv
name,age,city
Alice,30,NYC
Bob,25,LA
```

Convertir a JSON para usar en una API:
```json
[
  {"name": "Alice", "age": 30, "city": "NYC"},
  {"name": "Bob", "age": 25, "city": "LA"}
]
```

### Convertir YAML a JSON
```yaml
database:
  host: localhost
  port: 5432
  credentials:
    user: admin
    password: secret
```

Convertir a JSON para usar programáticamente.

## ⚠️ Limitaciones

### TOON
- No es óptimo para datos profundamente anidados
- Menos eficiente con estructuras no uniformes
- En esos casos, JSON compacto puede ser mejor

### Conversores (implementación básica)
- YAML: Soporte básico, estructuras simples
- XML: Conversión básica, sin preservación completa de atributos complejos
- CSV: Mejor para datos tabulares planos

## 🛠️ Tecnologías

- **HTML5** - Estructura
- **CSS3** - Diseño moderno con gradientes
- **JavaScript vanilla** - Sin dependencias, rápido y ligero
- **DOM Parser** - Para procesamiento de XML
- **FileReader API** - Para carga de archivos

## 📊 Comparación de tamaños

Ejemplo con 100 registros de usuarios:

| Formato | Tamaño | Tokens (aprox.) | vs JSON |
|---------|--------|-----------------|---------|
| JSON    | 8.5 KB | ~2,100          | -       |
| TOON    | 4.2 KB | ~1,050          | -50% ✨  |
| YAML    | 7.8 KB | ~1,950          | -7%     |
| CSV     | 3.1 KB | ~775            | -63% 🏆  |
| XML     | 12 KB  | ~3,000          | +41%    |

**Nota**: CSV es el más compacto pero solo funciona con datos tabulares planos. TOON ofrece el mejor balance entre compacidad y estructura para datos complejos.

## 📚 Referencias y recursos

- [Especificación TOON oficial](https://github.com/toon-format/toon)
- [JSON.org](https://www.json.org/)
- [YAML Specification](https://yaml.org/)
- [CSV RFC 4180](https://tools.ietf.org/html/rfc4180)
- [XML W3C](https://www.w3.org/XML/)

## 🤝 Contribuciones

Las contribuciones son bienvenidas! Si encuentras un bug o tienes una sugerencia:

1. Abre un **issue** describiendo el problema o mejora
2. Haz un **fork** del proyecto
3. Crea una rama para tu feature (`git checkout -b feature/AmazingFeature`)
4. Commit tus cambios (`git commit -m 'Add some AmazingFeature'`)
5. Push a la rama (`git push origin feature/AmazingFeature`)
6. Abre un **Pull Request**

### Ideas para contribuir
- Mejorar parsers de YAML/XML
- Agregar soporte para TOML
- Validación de esquemas
- Syntax highlighting
- Temas oscuro/claro
- Más ejemplos y plantillas

## 📝 Licencia

Este proyecto es de código abierto y está disponible libremente para uso personal y comercial.

## 👨‍💻 Autor

**Fabrizio-64-rgb**

- GitHub: [@Fabrizio-64-rgb](https://github.com/Fabrizio-64-rgb)
- Proyecto: [TOONER](https://github.com/Fabrizio-64-rgb/TOONER)

## 🌟 Roadmap

- [ ] Agregar soporte para TOML
- [ ] Validación de esquemas JSON Schema
- [ ] Syntax highlighting en tiempo real
- [ ] Modo oscuro/claro
- [ ] Historial de conversiones
- [ ] Comparación lado a lado
- [ ] API REST para conversiones
- [ ] Soporte para MessagePack

---

⭐ **Si te gusta este proyecto, dale una estrella en GitHub!**

🐛 **¿Encontraste un bug?** Abre un issue

💡 **¿Tienes una idea?** Compártela en las discusiones

📧 **¿Preguntas?** Abre un issue o contacta al autor
