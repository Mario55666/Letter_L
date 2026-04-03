# Geometría de la Letra Romana Clásica
### Capitalis Monumentalis — Construcción geométrica interactiva

**Tipografía · 2026-I**  
Mg. Mario Rafael Quiroz Martínez · d3magindesign

---

## Descripción

Colección de páginas web interactivas que enseñan la construcción geométrica paso a paso de las letras mayúsculas de la **Capitalis Monumentalis** romana — el sistema tipográfico que los romanos tallaron en piedra hace más de 2000 años y que constituye la base de nuestro alfabeto occidental.

Cada archivo HTML reproduce el proceso que usaban los maestros tipógrafos del Renacimiento (Durero, Pacioli, Feliciano): partir de un módulo cuadrado, trazar proporciones internas, definir radios de circunferencia y construir la letra a partir de sus elementos geométricos fundamentales.

---

## Estructura del proyecto

```
/
├── L.html          ← Letra L (archivo de referencia, completamente desarrollado)
├── A.html          ← Letra A
├── B.html          ← Letra B
│   ...             ← (una página por letra del alfabeto)
├── Z.html          ← Letra Z
└── README.md       ← Este archivo
```

> Cada archivo es completamente **autocontenido** (un único `.html`). No requiere servidor, frameworks ni dependencias locales. Solo necesita conexión a internet para cargar las tipografías de Google Fonts.

---

## Funcionalidades de cada página

### Construcción geométrica en 11 etapas

| Etapa | Contenido |
|-------|-----------|
| 0 | Estado inicial — letra fantasma de referencia |
| 1 | Cuadrado interno (caja tipográfica base) |
| 2 | Modulación interna (marcas de proporción) |
| 3 | Rectángulo externo (límites máximos) |
| 4 | Modulación externa (marcas en 4 colores) |
| 5 | Radio C — con animación de compás |
| 6 | Radio A — con animación de compás |
| 7 | Radio B — con animación de compás |
| 8 | Radio D — con animación de compás (radio mayor) |
| 9 | Trazos de construcción por secciones |
| 10 | Letra terminada (forma final con serifas) |
| 11 | Letra aislada (solo la forma, sin construcción) |

### Controles de navegación

| Tecla / Botón | Acción |
|---------------|--------|
| `→` o `Espacio` | Avanzar al siguiente paso |
| `←` | Retroceder un paso |
| `P` | Auto-play / Pausa |
| `R` | Reiniciar desde el inicio |
| `A` | Mostrar/ocultar panel de Anatomía |
| `L` | Activar/desactivar lupa |
| `+` / `−` | Aumentar/reducir zoom de la lupa (2× a 8×) |

> **Para volver a ver las animaciones de construcción, actualiza el navegador.**

### Lupa de precisión

- Círculo de 220 px de diámetro sobre el canvas
- Zoom ajustable entre 2× y 8×
- No interfiere con las animaciones del SVG
- Se activa con la tecla `L` o el botón en pantalla

### Panel de anatomía

Aparece automáticamente al llegar a la etapa 10. Incluye:

- Lista de partes de la letra con punto de color identificativo
- Hotspots pulsantes sobre el SVG (clic/hover para ver descripción)
- Tooltip flotante con nombre y función de cada parte anatómica

### Evaluación integrada

Cada página incluye un formulario de evaluación con 8 preguntas:

- **P1–P4:** Preguntas cerradas con retroalimentación inmediata al seleccionar
  - ✅ Respuesta correcta: indicador verde con explicación pedagógica
  - ❌ Respuesta incorrecta: indicador rojo con la respuesta correcta y el porqué
- **P5–P8:** Preguntas abiertas (desarrollo) sobre contraforma, secuencia lógica, serifas y relación con el arte clásico
- Envío por correo (mailto) con copia al estudiante
- Impresión / exportación a PDF

---

## Principios tipográficos

### La Capitalis Monumentalis

Sistema de letras mayúsculas romanas diseñado para ser tallado en piedra. Sus características principales:

- **Modulación:** Los trazos verticales son gruesos y los horizontales delgados, producto de la inclinación natural del cálamo (pluma de caña) al escribir.
- **Módulo cuadrado:** Toda la letra se inscribe en un cuadrado base. Las proporciones de cada letra se expresan como fracciones o múltiplos de ese módulo.
- **Serifas:** Remates en los extremos de los trazos, construidos geométricamente mediante radios de circunferencia.
- **Cartela (bracket):** Curva de transición entre el asta y la serifa, definida por los radios A y C.
- **Contraforma:** El espacio interior (activo o pasivo) de cada letra, fundamental para el ritmo visual y la legibilidad.

### Los cuatro radios de construcción

| Radio | Función general |
|-------|----------------|
| **A** | Curvatura de serifas y cartelas (pequeño) |
| **B** | Uniones y transiciones secundarias |
| **C** | Transición trazo-serifa (igual o similar a A) |
| **D** | Arcos principales y modulación general (grande) |

Los valores exactos de cada radio y su punto de centro varían por letra según las proporciones canónicas de Durero y Pacioli.

---

## Tipografías utilizadas

| Fuente | Uso en la interfaz |
|--------|--------------------|
| **Crimson Pro** | Textos de introducción y citas (serif) |
| **Syne** | Títulos y encabezados |
| **DM Sans** | Interfaz general, botones, etiquetas |
| **JetBrains Mono** | Etiquetas técnicas, coordenadas, monoespaciado |

---

## Sistema de color

```css
--bg:      #0d0f14   /* Fondo principal */
--gold:    #d4a853   /* Acento dorado — énfasis principal */
--copper:  #c4795b   /* Cobre — énfasis secundario */
--orange:  #ee9f48   /* Etapa 1 · Cuadrado interno */
--blue:    #3da8f5   /* Etapa 5 · Radio C */
--mauve:   #c97adb   /* Etapa 6 · Radio A */
--goldL:   #f0c95c   /* Etapa 7 · Radio B */
--green:   #1a905c   /* Etapa 8 · Radio D */
--red:     #dd2730   /* Etapa 9 · Trazos de sección */
--pink:    #f8b0b5   /* Etapas 10-11 · Forma final */
```

---

## Instalación como PWA

Cada página puede instalarse como aplicación web progresiva (PWA) en dispositivos móviles y de escritorio:

1. Abrir la página en un navegador compatible (Chrome, Edge, Safari iOS)
2. Aparecerá el banner **"Instalar como app"** en la esquina inferior derecha
3. Confirmar la instalación
4. La página funcionará offline con el contenido en caché

---

## Compatibilidad

- **Navegadores:** Chrome 90+, Firefox 88+, Safari 14+, Edge 90+
- **Dispositivos:** Desktop, tablet y móvil (responsive desde 320 px)
- **Offline:** Funciona sin conexión una vez cargada (Service Worker)
- **Impresión:** Diseño de impresión optimizado (fondo blanco, controles ocultos)

---

## Cómo generar una nueva letra

El proyecto incluye un **superprompt v2.1** que permite generar automáticamente la página de cualquier letra del alfabeto romano clásico. El superprompt especifica:

- Las partes anatómicas específicas de cada letra
- Los radios de construcción y sus funciones
- El elemento geométrico único o diferencial de esa letra
- Las 4 preguntas cerradas con sus respuestas correctas y retroalimentación pedagógica
- Las 4 preguntas abiertas adaptadas a la letra
- El checklist de verificación antes de entregar

Consultar el documento `SUPERPROMPT_v2.1.md` para el detalle completo por cada una de las 25 letras del alfabeto (A–Z, excluida la L que es el archivo de referencia).

---

## Créditos

Desarrollado por **d3magindesign**  
Mg. **Mario Rafael Quiroz Martínez**  
Curso: Tipografía · 2026-I  
Contacto: [c12139@utp.edu.pe](mailto:c12139@utp.edu.pe)

---

*«La letra romana no se dibuja, se construye.»*  
— Teoría de la Capitalis Monumentalis, basada en los tratados de Luca Pacioli (1509) y Alberto Durero (1525).
