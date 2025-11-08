# LTI — Applicant Tracking System del Futuro  
**Documento Técnico de Presentación del Proyecto**

---

## 1. Descripción General del Software LTI

**LTI (Leading Talent Intelligence)** es una startup tecnológica dedicada al desarrollo del **Applicant Tracking System (ATS)** del futuro, una plataforma que integra inteligencia artificial, analítica avanzada y colaboración en tiempo real para optimizar los procesos de reclutamiento y selección de personal.

### Propósito y Problema que Resuelve
LTI surge como respuesta a las limitaciones de los ATS tradicionales, que carecen de automatización, análisis predictivo y usabilidad moderna. El sistema busca:
- Reducir los tiempos de contratación mediante flujos automatizados.  
- Mejorar la calidad de las contrataciones a través de IA y analítica predictiva.  
- Integrar a todos los actores del proceso en un entorno colaborativo.  
- Ofrecer una experiencia de usuario moderna y adaptable.

### Valor Añadido
- **IA aplicada al reclutamiento:** análisis semántico, puntuación inteligente y recomendaciones.  
- **Integraciones API-first:** interoperabilidad con plataformas de RRHH, redes profesionales y herramientas de comunicación.  
- **Analítica predictiva:** dashboards de desempeño, rotación y eficiencia de contratación.  
- **Diseño centrado en el usuario:** interfaces intuitivas y accesibles.  
- **Escalabilidad cloud-native:** infraestructura modular y segura.

### Ventajas Competitivas
- Algoritmos propietarios de análisis semántico y predicción de rotación.  
- Flujo colaborativo entre reclutadores, managers y candidatos.  
- Cumplimiento normativo global (GDPR, ISO 27001).  
- Despliegue multi-tenant y modelo SaaS adaptable a diferentes tamaños de empresa.

---

## 2. Funcionalidades Clave del Sistema

### 2.1. Eficiencia y Productividad en RRHH
- Automatización de tareas repetitivas.  
- Workflows personalizables.  
- Integración API-first con sistemas ERP/CRM.  
- Generación automática de reportes.

### 2.2. Colaboración en Tiempo Real
- Paneles compartidos entre equipos de RRHH y managers.  
- Comentarios y evaluaciones sincronizadas.  
- Alertas automáticas y seguimiento en vivo de procesos.

### 2.3. Inteligencia Artificial Aplicada al Reclutamiento
- Análisis semántico de CVs y descripciones de vacantes.  
- Copiloto IA para redacción de ofertas laborales.  
- Recomendaciones predictivas basadas en desempeño histórico.  

### 2.4. Analítica Avanzada
- Visualización de KPIs críticos (tiempo de contratación, conversión, rotación).  
- Reportes personalizados y exportables.  
- Predicción de rotación y métricas comparativas por área.  

### 2.5. Experiencia de Usuario (UX)
- Diseño responsivo y accesible (cumplimiento WCAG).  
- Navegación intuitiva y flujo lógico.  
- Multilenguaje y multizona horaria.  

### 2.6. Seguridad y Cumplimiento Normativo
- Autenticación multifactor (MFA).  
- Cifrado TLS y almacenamiento seguro.  
- Registro de auditorías y trazabilidad completa.  

### 2.7. Ventajas Competitivas Emergentes
- IA modular (plug-and-play).  
- Modelo ATS-as-a-Service escalable.  
- Aprendizaje continuo mediante feedback de usuarios.  

**Síntesis Estratégica:**  
LTI convierte el reclutamiento en un proceso inteligente, colaborativo y basado en datos, elevando la eficiencia operativa de las organizaciones.

---

## 3. Lean Canvas del Modelo de Negocio

El **Lean Canvas** de LTI resume los elementos esenciales del modelo de negocio de la startup.

| Bloque | Descripción |
|--------|-------------|
| **Problema** | Procesos lentos y fragmentados de reclutamiento; falta de analítica avanzada. |
| **Segmentos de Clientes** | Empresas medianas y grandes, consultoras de talento, departamentos de RRHH. |
| **Propuesta de Valor Única** | Plataforma ATS con IA integrada, automatización y colaboración en tiempo real. |
| **Solución** | Sistema SaaS modular que optimiza la selección mediante IA y analítica. |
| **Canales** | Marketing B2B, alianzas tecnológicas, integraciones API. |
| **Fuentes de Ingresos** | Suscripciones, licencias empresariales, servicios IA personalizados. |
| **Estructura de Costos** | Desarrollo, infraestructura cloud, soporte técnico, marketing. |
| **Métricas Clave** | Tiempo de contratación, retención de clientes, precisión de IA. |
| **Ventaja Competitiva** | IA propia, flexibilidad, cumplimiento regulatorio y escalabilidad global. |

**Análisis:**  
El modelo se centra en un servicio SaaS escalable, con IA como eje diferenciador y analítica como herramienta estratégica de valor para RRHH.

---

## 4. Casos de Uso Principales

### Caso de Uso 1: Publicación y Gestión de Ofertas Laborales
**Actores:** Reclutador, Portal Externo, Sistema.  
**Objetivo:** Crear, publicar y administrar vacantes desde una interfaz centralizada.  
**Flujo Principal:**
1. El reclutador crea la vacante.  
2. El sistema valida y publica la oferta.  
3. Los portales externos sincronizan la información.  
4. Se reciben postulaciones en tiempo real.

**Diagrama UML (PlantUML):**
```plantuml
@startuml
actor Reclutador
actor "Portal Externo" as Portal
rectangle "Sistema LTI" {
  usecase "Crear Vacante" as CV
  usecase "Publicar Vacante" as PV
  usecase "Recibir Postulaciones" as RP
}
Reclutador --> CV
CV --> PV
PV --> Portal
Portal --> RP
@enduml
```

**Extensiones:** Publicación diferida o cancelación de ofertas activas.

---

### Caso de Uso 2: Evaluación Automatizada de Candidatos mediante IA
**Actores:** Reclutador, Motor IA.  
**Objetivo:** Analizar y priorizar candidatos según su compatibilidad.  
**Flujo Principal:**
1. El sistema analiza los CVs recibidos.  
2. Genera una puntuación predictiva.  
3. Ordena los candidatos por relevancia.  
4. El reclutador revisa y ajusta parámetros.

**Diagrama UML (PlantUML):**
```plantuml
@startuml
actor Reclutador
rectangle "Sistema LTI" {
  usecase "Analizar CVs" as AC
  usecase "Asignar Puntuación" as AP
  usecase "Generar Ranking" as GR
}
Reclutador --> AC
AC --> AP
AP --> GR
@enduml
```

**Extensiones:** Ajuste manual de ponderaciones y reentrenamiento del modelo IA.

---

### Caso de Uso 3: Coordinación del Proceso de Entrevistas
**Actores:** Reclutador, Candidato, Manager.  
**Objetivo:** Gestionar la programación y evaluación de entrevistas.  
**Flujo Principal:**
1. El reclutador agenda la entrevista.  
2. El sistema sincroniza calendarios.  
3. El manager agrega feedback.  
4. El candidato recibe notificaciones automáticas.

**Diagrama UML (PlantUML):**
```plantuml
@startuml
actor Reclutador
actor Candidato
actor Manager
rectangle "Sistema LTI" {
  usecase "Agendar Entrevista" as AE
  usecase "Sincronizar Calendarios" as SC
  usecase "Registrar Feedback" as RF
}
Reclutador --> AE
AE --> SC
Manager --> RF
Candidato --> AE
@enduml
```

**Extensiones:** Reprogramación automática y envío de recordatorios inteligentes.

---

## 5. Modelo de Datos

| Entidad | Atributos Clave |
|----------|-----------------|
| **Candidate** | `id UUID`, `full_name VARCHAR(150)`, `email VARCHAR(100)`, `cv_url TEXT`, `created_at TIMESTAMP` |
| **Job** | `id UUID`, `title VARCHAR(100)`, `department VARCHAR(80)`, `status VARCHAR(20)` |
| **Recruiter** | `id UUID`, `name VARCHAR(100)`, `email VARCHAR(100)`, `role VARCHAR(50)` |
| **Application** | `id UUID`, `candidate_id UUID`, `job_id UUID`, `status VARCHAR(30)`, `score NUMERIC(3,2)` |
| **Interview** | `id UUID`, `application_id UUID`, `scheduled_at TIMESTAMP`, `feedback TEXT` |
| **Company** | `id UUID`, `name VARCHAR(150)`, `industry VARCHAR(80)` |
| **Skill** | `id UUID`, `name VARCHAR(100)` |

**Relaciones:**  
- Company 1:N Job  
- Job 1:N Application  
- Candidate 1:N Application  
- Application 1:N Interview  
- Candidate N:M Skill  

**Diagrama ER (PlantUML):**
```plantuml
@startuml
title Modelo de Datos — LTI ATS

entity "Company" as Company {
  * id : UUID
  --
  name : VARCHAR(150)
}

entity "Job" as Job {
  * id : UUID
  --
  title : VARCHAR(100)
}

entity "Candidate" as Candidate {
  * id : UUID
  --
  full_name : VARCHAR(150)
}

entity "Application" as Application {
  * id : UUID
  --
  status : VARCHAR(30)
}

entity "Interview" as Interview {
  * id : UUID
  --
  scheduled_at : TIMESTAMP
}

entity "Skill" as Skill {
  * id : UUID
  --
  name : VARCHAR(100)
}

' Relaciones correctas
Company ||--o{ Job : ofrece
Job ||--o{ Application : recibe
Candidate ||--o{ Application : aplica
Application ||--o{ Interview : incluye
Candidate ||--o{ Skill : domina

@enduml

```

---

## 6. Diseño del Sistema a Alto Nivel

### Arquitectura General
LTI adopta una arquitectura **API-first basada en microservicios**, con despliegue en entornos cloud escalables.

**Componentes:**
- **Frontend:** React (Web) y Flutter (Móvil).  
- **Backend:** Node.js / Go con GraphQL.  
- **Base de Datos:** PostgreSQL.  
- **Servicios IA:** Python (FastAPI).  
- **Integraciones:** LinkedIn, Slack, Google Calendar.

**Diagrama C4 (Nivel 2):**
```plantuml
@startuml
title Arquitectura General del Sistema LTI (Nivel 2)

actor "Reclutador" as User

rectangle "LTI ATS" {
  rectangle "Web App (React)\nInterfaz de Usuario" as Web
  rectangle "API Gateway (Node.js / Go)\nOrquestación de Servicios" as API
  database "Base de Datos (PostgreSQL)\nPersistencia de Datos" as DB
  rectangle "Servicio de IA (FastAPI)\nAnálisis Semántico" as IA
}

User --> Web : Interactúa vía navegador
Web --> API : Solicitudes HTTPS/REST
API --> DB : Operaciones SQL
API --> IA : Peticiones de análisis IA

@enduml

```

---

## 7. Diagrama C4 en Profundidad — Módulo de Gestión de Candidatos

**Propósito:** Gestionar datos y análisis de candidatos mediante IA.

**Componentes Internos (PlantUML):**
```plantuml
@startuml
title Módulo de Gestión de Candidatos

actor "Reclutador" as HR

rectangle "Módulo de Candidatos" {
  rectangle "API de Candidatos\n(REST)\nCRUD y búsqueda de candidatos" as API
  rectangle "Servicio de IA\n(Python)\nAnálisis semántico y scoring" as Service
  database "Repositorio de Datos\n(PostgreSQL)\nAlmacenamiento persistente" as Repo
}

HR --> API : Solicita gestión de candidatos
API --> Service : Envía datos para análisis
API --> Repo : Guarda / Recupera información
Service --> Repo : Actualiza resultados analíticos

@enduml
```

**Análisis Técnico:**  
El módulo opera de forma desacoplada, con comunicación asíncrona mediante colas (RabbitMQ) y APIs REST, asegurando escalabilidad horizontal.

---

## 8. Conclusión

LTI representa una evolución significativa en la gestión del talento humano, integrando **IA, analítica avanzada y automatización** en una solución integral.  
Su enfoque centrado en la colaboración y los datos permite decisiones más rápidas y precisas, consolidando su posición como el ATS del futuro.

---

**Documento:** `LTI_Documentacion_Tecnica.md`  
**Versión:** 1.0  
**Autor:** Equipo Técnico de LTI  
**Idioma:** Español (es-CO)  
**Fecha:** Noviembre 2025