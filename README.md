# Centro-de-Diseño-y-Metrologia-

**Blog de Diseño y Metrología** — Plataforma web diseñada para publicar y gestionar contenido informativo, académico y de actualidad del Centro de Diseño y Metrología (SENA).

## Descripción del Proyecto

Esta aplicación web está estructurada bajo una arquitectura desacoplada que integra:

* **Frontend:** Interfaz de usuario responsiva e interactiva orientada a la visualización clara de publicaciones, oferta académica, circulares, eventos y recursos.
* **Backend:** Lógica del servidor encargada de gestionar los datos, la seguridad y las operaciones del blog.
* **Integración con APIs:** Comunicación dinámica entre el frontend y el backend mediante APIs REST (además de posibles integraciones con servicios externos) para la consulta, creación y actualización de contenido en tiempo real.

## Estructura de Carpetas
```text
Centro-de-Diseno-y-Metrologia-/
├── README.md
├── .env.example
├── .gitignore
├── frontend/
│   ├── index.html
│   ├── package.json
│   └── src/
│       ├── main.jsx
│       ├── assets/
│       │   ├── images/
│       │   └── svg/
│       ├── components/
│       │   ├── Navbar/
│       │   ├── Carousel3D/
│       │   └── CircularesGrid/
│       ├── pages/
│       │   ├── Home.jsx
│       │   ├── OfertaAcademica.jsx
│       │   └── Circulares.jsx
│       ├── services/
│       │   ├── apiClient.js
│       │   ├── postsApi.js
│       │   └── externalApis.js
│       └── styles/
│           ├── global.css
│           └── theme-cdm.css
├── backend/
│   ├── pom.xml
│   ├── mvnw.cmd
│   └── src/
│       └── main/
│           ├── java/com/cdm/blog/
│           │   ├── BlogCdmApplication.java
│           │   ├── controllers/
│           │   ├── services/
│           │   ├── repositories/
│           │   ├── models/
│           │   └── config/
│           └── resources/
│               └── application.yml
├── api/
│   ├── openapi.yaml
│   └── postman_collection.json
├── blogger-legacy/
│   ├── theme-cdm.xml
│   ├── widgets/
│   │   ├── carrusel-3d.html
│   │   └── circulares-2026.html
│   └── assets/
└── docs/
    ├── arquitectura.md
    └── despliegue.md
```
