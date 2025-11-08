# Prompt
Genera un documento en formato **Markdown (.md)**, con **tono formal, técnico y sin emojis**, destinado a presentar el proyecto **LTI**, una startup tecnológica que busca desarrollar **el Applicant Tracking System (ATS) del futuro**.

El resultado **debe ser un archivo `.md` completo, formateado correctamente y listo para descargar en un solo clic** con el nombre:

> **LTI_Documentacion_Tecnica.md**

---

## ESTRUCTURA DEL DOCUMENTO

### 1. Descripción General del Software LTI
- Explica qué es LTI, su propósito y el problema que resuelve dentro del sector de Recursos Humanos.  
- Incluye su **valor añadido** (innovación, IA, experiencia de usuario, integraciones API-first, analítica predictiva, etc.).  
- Resalta sus **ventajas competitivas** frente a los ATS tradicionales: escalabilidad, inteligencia artificial aplicada y eficiencia operativa.

---

### 2. Funcionalidades Clave del Sistema
Desarrolla una sección basada en **brainstorming estratégico** que resuma las capacidades que harán brillar a LTI frente a los competidores.  
Incluye subtítulos claros para cada grupo funcional:

1. **Eficiencia y productividad en RRHH** — automatización, workflows personalizables, integraciones API-first.  
2. **Colaboración en tiempo real** — paneles compartidos, feedback simultáneo, alertas inteligentes.  
3. **Inteligencia Artificial aplicada al reclutamiento** — análisis semántico de CVs, copiloto IA, recomendaciones predictivas.  
4. **Analítica avanzada** — dashboards de KPIs, predicción de rotación, reportes personalizados.  
5. **Experiencia de usuario (UX)** — diseño responsivo, accesibilidad, internacionalización.  
6. **Seguridad y cumplimiento normativo** — GDPR, trazabilidad, autenticación multifactor.  
7. **Ventajas competitivas emergentes** — IA plug-and-play, aprendizaje continuo, ATS-as-a-Service.

Finaliza con un resumen estratégico: cómo LTI redefine el reclutamiento con un enfoque inteligente, colaborativo y basado en datos.

---

### 3. Lean Canvas del Modelo de Negocio
- Introduce brevemente qué es un Lean Canvas.  
- Presenta el **Lean Canvas de LTI** en formato de **tabla Markdown** con los 9 bloques:  
  **Problema, Segmentos de Clientes, Propuesta de Valor Única, Solución, Canales, Fuentes de Ingresos, Estructura de Costos, Métricas Clave, Ventaja Competitiva.**  
- Añade un breve análisis interpretativo de los puntos más relevantes.

---

### 4. Casos de Uso Principales
Desarrolla **3 casos de uso esenciales**, por ejemplo:

1. Publicación y gestión de ofertas laborales.  
2. Evaluación automatizada de candidatos mediante IA.  
3. Coordinación del proceso de entrevistas y feedback.

Para cada uno:
- Describe su objetivo, actores y flujo principal.  
- Incluye un **diagrama de caso de uso UML** (texto o pseudocódigo).  
- Menciona extensiones o excepciones del flujo.

---

### 5. Modelo de Datos
- Define las **entidades principales**: `Candidate`, `Job`, `Recruiter`, `Application`, `Interview`, `Company`, `Skill`.  
- Para cada entidad, incluye los **atributos clave** con su **tipo de dato** (ejemplo: `id UUID`, `email VARCHAR(100)`, `created_at TIMESTAMP`).  
- Explica las **relaciones** entre entidades (1:N, N:M, etc.).  
- Añade un **diagrama ER** en texto o compatible con PlantUML.

---

### 6. Diseño del Sistema a Alto Nivel
- Explica la **arquitectura general** (microservicios, cliente web/móvil, API REST/GraphQL, servicios IA).  
- Describe los componentes principales: frontend, backend, base de datos, servicios de IA, integraciones externas.  
- Añade un **diagrama de arquitectura a alto nivel (C4 Nivel 1 o 2)** en texto o PlantUML.  
- Menciona brevemente cómo los componentes se comunican.

---

### 7. Diagrama C4 en Profundidad
- Elige un módulo (por ejemplo, **Gestión de Candidatos**).  
- Describe su estructura interna, responsabilidades y dependencias.  
- Añade un **diagrama C4 detallado (Nivel 3 o 4)** que muestre contenedores y componentes internos.  
- Explica cómo se relaciona con el resto del sistema.

---

### 8. Conclusión
- Resume el potencial innovador de LTI.  
- Destaca cómo su enfoque integral en IA, automatización, colaboración y analítica redefine el reclutamiento moderno.  
- Cierra con una reflexión sobre la escalabilidad y expansión global de la startup.

---

## FORMATO Y ESTILO

- Lenguaje: Español (es-CO)  
- Tono: serio, formal, técnico y profesional.  
- Sin emojis ni jerga informal.  
- Diagramas en texto (ASCII o PlantUML) y tablas en formato Markdown.  
- Estructura jerárquica clara con títulos y subtítulos consistentes.  
- El documento final debe ser **descargable directamente como archivo `.md`** con formato correcto y coherente.

---

**Resultado esperado:**  
Un archivo **`LTI_Documentacion_Tecnica.md`** completo, legible y listo para presentación o distribución técnica.