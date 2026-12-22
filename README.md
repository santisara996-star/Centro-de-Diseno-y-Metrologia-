# Centro-de-Diseno-y-Metrologia-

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
│   ├── README.md
│   ├── index.xml
│   ├── theme-cdm.xml
│   ├── pages/
│   │   ├── APE.xml
│   │   ├── Actualizacion_DatosSENA.xml
│   │   ├── Ambiental.xml
│   │   ├── Banco_Instructores.xml
│   │   ├── Bienestar_Al_Aprendiz.xml
│   │   ├── Codigo_Integridad_SENA.xml
│   │   ├── Conoce-nuestras-politicas.xml
│   │   ├── Contrato_Aprendizaje.xml
│   │   ├── Cualificacion_Personal.xml
│   │   ├── Directorio_CDM.xml
│   │   ├── Egresados.xml
│   │   ├── Emprendimiento.xml
│   │   ├── Etapa_Productiva.xml
│   │   ├── Intermediacion_Laboral.xml
│   │   ├── Mesa_Sectoriales_de_Diseno.xml
│   │   ├── Mesa_Sectoriales_de_Metrologia.xml
│   │   ├── NuestrasPoliticas.xml
│   │   ├── Poliza_Accidentes.xml
│   │   ├── Que_es_Bienestar_Al_Aprendiz.xml
│   │   ├── Que_es_SIGA.xml
│   │   ├── Quienes_Somos.xml
│   │   ├── Seguridad_Y_Salud_En_El_Trabajo.xml
│   │   ├── TecnoParque.xml
│   │   ├── reglamento_aprendiz.xml
│   │   └── uniformesCDM.xml
│   ├── widgets/
│   │   ├── carrusel-3d.html
│   │   └── circulares-2026.html
│   └── assets/
└── docs/
    ├── arquitectura.md
    └── despliegue.md
