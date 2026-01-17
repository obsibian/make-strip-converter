# Make Strip Converter

Make Strip Converter es una aplicación para eliminar metadatos de archivos de video manteniendo la calidad original.

<img width="582" height="509" alt="makeS" src="https://github.com/user-attachments/assets/0df94704-5229-410c-9f53-171c95ba16a3" />

---

## ✨ Características

- **Eliminación Completa de Metadatos**: Elimina datos EXIF, GPS, capítulos, comentarios y etiquetas
- **Preservación de Calidad**: Mantiene los códecs de video/audio, resolución y calidad originales
- **Soporte para Múltiples Formatos**: MP4, AVI, MOV, MKV, WMV, FLV, WEBM, M4V, MPG, MPEG
- **Interfaz de Arrastrar y Soltar**: Manejo intuitivo de archivos con retroalimentación visual
- **Persistencia de Configuración**: Recuerda tu directorio de salida preferido

## 🔧 Detalles Técnicos

### Métodos de Limpieza

La aplicación utiliza tres métodos progresivos:

1. **Método MP4 Optimizado**: Eliminación rápida de metadatos para archivos MP4
2. **Método Universal**: Funciona con todos los formatos soportados
3. **Respaldo MKV**: Convierte archivos problemáticos al formato MKV

### Elementos Preservados

- Flujos de video (códec, resolución, tasa de bits)
- Flujos de audio (códec, canales, frecuencia de muestreo)
- Subtítulos (si están presentes)
- Capítulos (opcionalmente removidos)

### Metadatos Eliminados

- Datos EXIF
- Coordenadas GPS
- Marcadores de capítulos
- Comentarios y etiquetas
- Fechas de creación/modificación
- Información del software

---

## 📦 Instalación

Instala el paquete `.deb` en Debian 13 con:

```bash
sudo dpkg -i ./*.deb
sudo apt install -f
```

---

## 🧰 Requisitos

* Sistema operativo: **Debian 13**.
* Dependencias estándar incluidas en el paquete `.deb`.

---

## 📜 Licencia

Este proyecto está bajo la **Licencia Pública General de GNU v3.0**.

## 📧 Contacto

Opcional: telegram @geinux

## ⚠️ Descargo de Responsabilidad

Esta herramienta es solo para fines legítimos de protección de privacidad. Asegúrate siempre de tener el derecho de modificar y usar los archivos de video que procesas. Los desarrolladores no son responsables del mal uso de este software.
