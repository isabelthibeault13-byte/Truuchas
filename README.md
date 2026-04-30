# 🐟 Infografía Interactiva — Cultivo de Trucha Arcoíris en Guatemala (FAO)

> Visualización web interactiva de los datos estadísticos más relevantes de la **Guía Práctica FAO** para el cultivo a pequeña escala de trucha arcoíris (*Oncorhynchus mykiss*) en Guatemala.

---

## 📋 Descripción General

Este proyecto consiste en un único archivo `index.html` autocontenido que presenta, de forma visual e interactiva, los principales parámetros técnicos y estadísticos que rigen la acuicultura de trucha arcoíris a pequeña escala en el contexto guatemalteco, según las directrices de la FAO.

La infografía combina **8 tarjetas de datos clave**, un **histograma de distribución de peso en cosecha** y un **gráfico de líneas de crecimiento mensual**, todo renderizado sin dependencias externas.

---

## 🚀 Cómo Usar

1. Descarga o clona el repositorio.
2. Abre el archivo `index.html` directamente en cualquier navegador moderno (Chrome, Firefox, Edge, Safari).
3. **No requiere servidor web**, conexión a internet (salvo para cargar las fuentes de Google Fonts) ni instalación de dependencias.

```bash
# Opción: servir localmente con Python (opcional)
python -m http.server 8080
# Luego abrir: http://localhost:8080/index.html
```

---

## ✨ Funcionalidades

### 🃏 8 Tarjetas Interactivas
Cada tarjeta presenta un dato estadístico clave con:
- **Icono emoji** representativo del parámetro.
- **Dato destacado** en tipografía prominente.
- **Título** y **descripción breve**.
- **Panel expandible** al hacer clic, con información técnica detallada.

| # | Parámetro | Valor |
|---|-----------|-------|
| 1 | Temperatura óptima del agua | 10 – 18 °C |
| 2 | Oxígeno disuelto mínimo | ≥ 7 mg/L |
| 3 | Densidad de siembra | 15 – 25 kg/m³ |
| 4 | Factor de conversión alimenticia (FCA) | 1.2 – 1.5 : 1 |
| 5 | Ciclo de producción | 9 – 12 meses |
| 6 | Rango de pH tolerable | 6.5 – 8.0 |
| 7 | Proteína en dieta de engorde | 35 – 45 % |
| 8 | Altitud recomendada (Guatemala) | > 1 800 m.s.n.m. |

### 📊 Histograma
Visualiza la **distribución de frecuencia del peso en cosecha** agrupado en intervalos de 50 g (desde 50 g hasta 400 g). Incluye:
- Barras con gradiente de color.
- Tooltips interactivos al pasar el cursor.
- Etiquetas de porcentaje sobre cada barra.

### 📈 Gráfico de Líneas
Muestra la **evolución del peso promedio** (en gramos) a lo largo de los 12 meses del ciclo de producción. Incluye:
- Curva suavizada con relleno de área bajo la línea.
- Puntos interactivos con resaltado y etiqueta de valor al hacer hover.
- Tooltips con el peso exacto por mes.

### 🎬 Animaciones
- Entrada suave con `IntersectionObserver` al hacer scroll.
- Efecto de elevación (`translateY`) en hover de tarjetas.
- Paneles expandibles con transición de `max-height`.

---

## 🎨 Diseño y Tecnología

### Paleta de Colores
| Variable CSS | Hex | Uso |
|---|---|---|
| `--c-primary` | `#005F73` | Color principal, títulos, ejes |
| `--c-secondary` | `#0A9396` | Acentos, bordes superiores de cards, líneas |
| `--c-accent` | `#94D2BD` | Resaltados, gradientes, badges |
| `--c-dark` | `#003845` | Header, footer, tooltips |
| `--c-light` | `#E9F5F3` | Fondo general, grid lines |

### Tipografía
- **Títulos:** [Montserrat](https://fonts.google.com/specimen/Montserrat) (pesos 400, 600, 700, 900)
- **Cuerpo:** [Open Sans](https://fonts.google.com/specimen/Open+Sans) (pesos 400, 500, 600)

### Layout
- **Mobile First:** diseño base en 320 px, escalado mediante `@media` queries.
- **CSS Grid** responsivo con 1, 2 y 4 columnas según el ancho de pantalla.
- Sin frameworks CSS externos (no Bootstrap, no Tailwind).

### Gráficos
- Dibujados con **Canvas API** nativa (HTML5), sin Chart.js ni D3.js.
- Escalado automático con `window.devicePixelRatio` para pantallas de alta densidad (Retina).
- Re-render en `resize` para adaptarse al contenedor.

---

## 📁 Estructura del Proyecto

```
/
├── index.html      ← Archivo único autocontenido (HTML + CSS + JS)
└── README.md       ← Este archivo
```

Todo el CSS se encuentra dentro de `<style>` en el `<head>`.  
Todo el JavaScript se encuentra dentro de `<script>` antes del cierre de `</body>`.

---

## 🌐 Compatibilidad

| Navegador | Versión mínima |
|---|---|
| Google Chrome | 80+ |
| Mozilla Firefox | 75+ |
| Microsoft Edge | 80+ |
| Safari | 13+ |
| Opera | 67+ |

> **Nota:** Se requiere conexión a internet únicamente para cargar las fuentes de Google Fonts. Si se necesita uso completamente offline, las fuentes pueden descargarse e incluirse como `@font-face` local en el CSS.

---

## 📚 Fuente de Datos

Organización de las Naciones Unidas para la Alimentación y la Agricultura [FAO]. (2010). *Cultivo de trucha arcoíris (Oncorhynchus mykiss): Guía práctica para pequeños productores en Guatemala.* FAO Circular de Pesca y Acuicultura. Roma: FAO.

---

## 👩‍💻 Créditos

**Diseñado y desarrollado por:** Isabel Thibeault Gutarra

---

## 📄 Licencia

Este proyecto es de uso educativo y no comercial, desarrollado con fines académicos en el marco de la divulgación de información técnica acuícola de la FAO.