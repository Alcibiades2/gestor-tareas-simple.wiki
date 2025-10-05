# Especificaciones Técnicas ⚙️

Esta página describe la arquitectura, los componentes y los requisitos del **Gestor de Tareas Simple**.

---

## 🧱 Estructura del Proyecto

/gestor-tareas
├── index.html        # Interfaz principal
├── style.css         # Estilos del proyecto
└── script.js         # Lógica funcional

---

## 🧩 Tecnologías Usadas

- **HTML5:** estructura y contenido de la aplicación.  
- **CSS3:** diseño y estilo visual.  
- **JavaScript (ES6+):** manipulación del DOM y almacenamiento local.  
- **LocalStorage:** persistencia de datos en el navegador.

---

## ⚡ Requisitos del Sistema

- Navegador moderno (Chrome, Firefox, Edge o Safari).  
- No requiere instalación ni conexión a internet.  

---

## 🧠 Arquitectura Lógica

El proyecto sigue un modelo simple basado en eventos:
1. El usuario agrega o edita una tarea desde el DOM.
2. `script.js` actualiza la lista y sincroniza el estado con LocalStorage.
3. Las tareas se renderizan dinámicamente según su estado (activa o completada).

---

## 🔗 Navegación

- 🏠 [[Inicio]]
- 📖 [[Guía de Usuario]]
