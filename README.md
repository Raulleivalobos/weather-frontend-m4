# ClimaCL - App de Pronóstico (Módulo 4: Lógica, Estadísticas y Seguridad)

## Descripción del Proyecto

Esta aplicación web interactiva muestra el pronóstico del clima actual y extendido para diversas localidades de Chile. En esta iteración (Módulo 4), el proyecto ha evolucionado de una maqueta estática a una aplicación dinámica robusta, centrada en el uso de **JavaScript moderno (ES6+)** y la manipulación segura del DOM.

## Enlaces

- **Repositorio:** [https://github.com/Raulleivalobos/weather-frontend-m4]

## Características Principales (Módulo 4)

### 1. Modelado de Datos Avanzado

Se utiliza un arreglo de objetos (`localidades`) que permite una gestión centralizada de la información. Cada ciudad cuenta con un sub-arreglo de pronóstico semanal, facilitando la escalabilidad y el procesamiento de datos complejos.

### 2. Lógica de Estadísticas y Analítica con ES6

Se implementó una función modular matemática que procesa la información climática mediante:

- **`flatMap`**: Para unificar temperaturas mínimas y máximas en un solo flujo de datos.
- **`Reduce`**: Utilizado para calcular promedios semanales exactos y generar un diccionario de frecuencias que contabiliza los **días por tipo de clima**.
- **Spread Operator (`...`)**: Para cálculos rápidos de valores extremos (Math.min/max).

### 3. Interfaz Dinámica, UI de Datos e Iconografía

- **Panel de Estadísticas:** La vista de detalle genera tarjetas dinámicas e independientes para Mínima, Promedio y Máxima. Además, inyecta etiquetas (badges) visuales con el conteo exacto de días por condición climática.
- **Iconos Inteligentes:** Se desarrolló una lógica de mapeo que asigna automáticamente iconos de **FontAwesome** y clases de color según el estado del clima (ej. Sol para "Despejado", Nubes para "Nublado"), inyectándolos dinámicamente en el pronóstico extendido.

### 4. Seguridad (Prevención XSS) y Accesibilidad

- **DOM Seguro:** Siguiendo los estándares de seguridad de la industria, se erradicó el uso de `innerHTML` para la inserción de datos. Se utiliza la creación de nodos mediante `document.createElement` y la propiedad `textContent`, asegurando que cualquier entrada sea tratada como texto plano.
- **SEO y Accesibilidad:** Optimización de etiquetas `<title>` y semántica HTML para mejorar el posicionamiento y la lectura por _screen readers_.

## Tecnologías Utilizadas

- HTML5 Semántico
- CSS3 (Arquitectura BEM & SASS)
- Bootstrap 5
- JavaScript (ES6+, DOM Manipulation, XSS Protection)

---

**Desarrollado por:** Raúl Leiva Lobos
**Año:** 2026
