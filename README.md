# Ficha personal de alumno

> Ejercicio de **Programación II** · Tecnicatura Universitaria en Programación, UTN FRC (2025).

Página web estática con mi ficha personal: foto, tabla de datos personales, intereses, enlace a LinkedIn y un formulario, maquetada a mano con HTML y CSS.

## Tecnologías

- HTML5.
- CSS3.

---

## 🏫 Ejercicio: Ficha personal de alumno (HTML + CSS)

Ejercicio para alumnos de la Tecnicatura en Programación 2.

### 📌 Consigna

Crear una página web estática que muestre la ficha personal de un estudiante con:

- Título con su nombre (usar etiquetas de encabezado h1–h6).
- Una foto del alumno.
- Una tabla con datos personales:
  - Edad
  - Correo
  - Carrera
  - Materias
- Una lista con sus hobbies o intereses (ul u ol).
- Un enlace a su red social (por ejemplo, LinkedIn).

#### 🎯 Objetivos

Practicar y usar correctamente:
- Encabezados: `<h1>`–`<h6>`
- Imágenes: `<img>`
- Tablas: `<table>` (con `<thead>`, `<tbody>`, `<tr>`, `<th>`, `<td>`)
- Listas: `<ul>` / `<ol>` y `<li>`
- Enlaces: `<a>`

### 🔧 Restricciones y consideraciones

- Sólo HTML y CSS (sin JavaScript ni frameworks).
- Usar una carpeta `content` para recursos (imágenes, íconos, etc.).
- Seguir buenas prácticas de codificación:
  - Nombres descriptivos para clases e ids (camelCase: `profileHeader`, `studentTable`).
  - Consistencia de estilos y organización de archivos.
- Accesibilidad básica:
  - `alt` en las imágenes.
  - Texto del enlace claro y descriptivo.
  - Contraste de colores adecuado.

### 📁 Estructura de archivos

```
ficha-alumno/
├─ index.html
├─ styles.css
└─ content/
   ├─ foto-alumno.jpg      (o .png / .svg)
   └─ favicon.svg          (opcional)
```

### 🚀 Cómo ejecutar

- No requiere compilación ni Docker: abrir `index.html` directamente en tu navegador.
- En PowerShell (Windows), podés abrir el archivo con:
  - `start index.html`

### ✅ Requisitos mínimos (Checklist)

- [ ] Título principal con el nombre del alumno usando `<h1>`.
- [ ] Imagen del alumno usando `<img>` con `alt` descriptivo.
- [ ] Tabla con edad, correo, carrera y materias.
  - [ ] El correo debe ser clickeable con `mailto:`.
  - [ ] Las materias pueden listarse dentro de una celda usando `<ul>` o `<ol>`.
- [ ] Lista de hobbies/intereses con `<ul>` o `<ol>`.
- [ ] Enlace a red social (por ejemplo LinkedIn) usando `<a>` con `target="_blank"` y `rel="noopener noreferrer"`.
- [ ] Separar estilos en `styles.css`.
- [ ] Mantener la carpeta `content` para recursos.

### 🧪 Sugerencias de verificación

- Abrí `index.html` y comprobá:
  - Que la imagen cargue y tenga `alt`.
  - Que la tabla se vea correctamente en desktop y móvil.
  - Que el enlace a LinkedIn abra en nueva pestaña.
- Validá que no haya errores en la consola del navegador y que el diseño se vea prolijo.

