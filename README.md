# TOONER - JSON to TOON Converter

🔄 Conversor web de JSON a formato TOON (Token-Oriented Object Notation)

## 🎯 ¿Qué es esto?

TOONER es una herramienta web simple y potente que convierte archivos JSON al formato TOON, un formato de serialización compacto diseñado específicamente para reducir el uso de tokens al pasar datos estructurados a modelos de lenguaje (LLMs).

## ✨ Características

- ✅ Interfaz web intuitiva y moderna
- 📁 Carga de archivos JSON desde tu dispositivo
- 📋 Copia rápida al portapapeles
- 💾 Descarga del resultado en formato .toon
- 📊 Muestra la reducción aproximada de tokens
- 🎨 Diseño responsive y atractivo
- ⚡ Conversión instantánea sin servidor

## 🚀 Uso

### Online

1. Abre `index.html` en tu navegador
2. Pega tu JSON o carga un archivo .json
3. Haz clic en "Convertir a TOON"
4. Copia o descarga el resultado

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

TOON (Token-Oriented Object Notation) es un formato de serialización compacto diseñado para optimizar la entrada de datos a modelos de lenguaje. Principales ventajas:

- **Eficiencia**: 30-60% menos tokens en arrays grandes vs JSON
- **Estructura explícita**: Incluye marcadores de longitud y campos
- **Sintaxis minimalista**: Reduce caracteres innecesarios
- **Determinismo**: Formato consistente y predecible

### Ejemplo de conversión

**JSON:**
```json
{
  "users": [
    {"id": 1, "name": "Alice", "role": "admin"},
    {"id": 2, "name": "Bob", "role": "user"}
  ]
}
```

**TOON:**
```
users[2]{id,name,role}:
 1,Alice,admin
 2,Bob,user
```

## 🎯 Casos de uso óptimos

TOON es especialmente efectivo para:

- ✅ Arrays uniformes de objetos (tablas de datos)
- ✅ Datasets con estructura repetitiva
- ✅ Logs estructurados
- ✅ Datos para fine-tuning de modelos
- ✅ Prompts con datos tabulares para LLMs

## ⚠️ Limitaciones

- No es óptimo para datos profundamente anidados
- Menos eficiente con estructuras no uniformes
- En esos casos, JSON compacto puede ser mejor

## 🛠️ Tecnologías

- HTML5
- CSS3 (con diseño moderno y gradientes)
- JavaScript vanilla (sin dependencias)

## 📚 Referencias

- [Especificación TOON](https://github.com/toon-format/toon)
- [Repositorio oficial TOON](https://github.com/toon-format)

## 📝 Licencia

Este proyecto es de código abierto y está disponible libremente para uso personal y comercial.

## 🤝 Contribuciones

Las contribuciones son bienvenidas! Si encuentras un bug o tienes una sugerencia:

1. Abre un issue
2. Haz un fork del proyecto
3. Crea una rama para tu feature (`git checkout -b feature/AmazingFeature`)
4. Commit tus cambios (`git commit -m 'Add some AmazingFeature'`)
5. Push a la rama (`git push origin feature/AmazingFeature`)
6. Abre un Pull Request

## 👨‍💻 Autor

Fabrizio-64-rgb

---

⭐ Si te gusta este proyecto, dale una estrella en GitHub!
