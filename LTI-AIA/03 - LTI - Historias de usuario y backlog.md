# 📄 LTI - Historias de usuario y backlog

**Producto:** LTI (AI-driven ATS)

**Versión:** 1.0

**Fecha:** 21/04/2026

---

# 1. Introducción

Este documento describe la ejecución del producto LTI a partir del PRD inicial.

Incluye las User Stories, el backlog priorizado, el desglose técnico en tickets y la estimación de esfuerzo para iniciar el desarrollo.

**Objetivo del producto:**

Reducir el time-to-hire mediante automatización e inteligencia artificial aplicada al proceso de selección.

---

# 2. User Stories

## 🧩 US-01

### **ID:** US-01

### **Título:** Ranking automático de candidatos con explicación

### **Descripción:**

Como recruiter, quiero ver candidatos ordenados automáticamente con una explicación del score, para priorizar rápidamente a los mejores perfiles con confianza.

### **Prioridad:** P0

### **Acceptance Criteria (Gherkin):**

```
Scenario: Visualización del ranking de candidatos
Given que existen candidatos aplicados a una vacante
When el procesamiento de IA ha finalizado
Then el sistema muestra la lista ordenada por score descendente

Scenario: Visualización del score
Given un candidato procesado
Then el sistema muestra un score entre 0 y 100

Scenario: Explicación del score
Given un candidato con score calculado
When el recruiter accede al detalle
Then el sistema muestra:
  - al menos 2 razones positivas
  - al menos 1 gap o red flag

Scenario: Reprocesamiento
Given que se actualiza la Job Description
When el sistema detecta el cambio
Then recalcula automáticamente el ranking

Scenario: Edge case CV vacío
Given un candidato sin contenido en CV
Then el score es null
And se muestra un warning
```

### **Criterios INVEST:**

- **Independent:** Sí, no depende de otras features para aportar valor
- **Negotiable:** Sí, el modelo de scoring puede evolucionar
- **Valuable:** Muy alto, core del producto
- **Estimable:** Sí, requiere AI + backend claro
- **Small:** Moderado, pero divisible en backend + UI
- **Testable:** Sí, totalmente verificable

---

## 🧩 US-02

### **ID:** US-02

### **Título:** Smart Summary estructurado de candidatos

### **Descripción:**

Como recruiter, quiero ver un resumen estructurado del candidato, para evaluar rápidamente su idoneidad sin leer el CV completo.

### **Prioridad:** P0

### **Acceptance Criteria (Gherkin):**

```
Scenario: Generación de resumen
Given un candidato con CV procesado
When finaliza el procesamiento de IA
Then el sistema genera un resumen estructurado

Scenario: Estructura del resumen
Then el resumen contiene:
  - Experiencia relevante
  - Skills clave
  - Red flags (si existen)
  - Nivel estimado

Scenario: Longitud del resumen
Then el resumen no supera 5 bullets

Scenario: Procesamiento asíncrono
Then el resumen se genera en menos de 60 segundos

Scenario: Error en generación
Given un fallo en IA
Then el sistema muestra "Resumen no disponible"
And permite reintento
```

### **Criterios INVEST:**

- **Independent:** Sí, puede existir sin ranking
- **Negotiable:** Sí, formato ajustable
- **Valuable:** Alto, reduce carga cognitiva
- **Estimable:** Sí, acotado
- **Small:** Sí
- **Testable:** Sí

---

## 🧩 US-03

### **ID:** US-03

### **Título:** Pipeline visual de candidatos (Kanban)

### **Descripción:**

Como recruiter, quiero gestionar candidatos en un pipeline visual por etapas, para tener visibilidad clara del proceso de selección.

### **Prioridad:** P0

### **Acceptance Criteria (Gherkin):**

```
Scenario: Visualización del pipeline
Given una vacante activa
When el recruiter accede al dashboard
Then ve un tablero con columnas por etapas

Scenario: Movimiento de candidatos
Given un candidato en una etapa
When el recruiter hace drag & drop
Then el candidato cambia de etapa

Scenario: Persistencia del estado
Then el cambio se guarda en base de datos

Scenario: Visualización de información clave
Then cada tarjeta muestra:
  - nombre
  - score
  - resumen corto

Scenario: Estado vacío
Given no hay candidatos en una etapa
Then se muestra estado vacío
```

### **Criterios INVEST:**

- **Independent:** Sí
- **Negotiable:** Sí, UI flexible
- **Valuable:** Alto, core UX
- **Estimable:** Sí
- **Small:** Sí (MVP simple)
- **Testable:** Sí

---

## 🧩 US-04

### **ID:** US-04

### **Título:** Aprobación de candidatos vía Slack

### **Descripción:**

Como hiring manager, quiero aprobar o rechazar candidatos desde Slack, para evitar entrar en el ATS y responder más rápido.

### **Prioridad:** P1

### **Acceptance Criteria (Gherkin):**

```
Scenario: Envío de candidato a Slack
Given un candidato marcado como "Interesante"
When el recruiter lo envía a revisión
Then el sistema envía una notificación a Slack

Scenario: Contenido de la notificación
Then incluye:
  - nombre del candidato
  - score
  - resumen

Scenario: Acción de aprobación
When el manager hace clic en "Aprobar"
Then el estado del candidato se actualiza en el ATS

Scenario: Acción de rechazo
When el manager hace clic en "Rechazar"
Then el estado se actualiza correctamente

Scenario: Sincronización
Then el cambio se refleja en tiempo real en el sistema
```

### **Criterios INVEST:**

- **Independent:** Parcial (depende de pipeline)
- **Negotiable:** Sí
- **Valuable:** Muy alto (adopción managers)
- **Estimable:** Sí
- **Small:** Moderado
- **Testable:** Sí

---

## 🧩 US-05

### **ID:** US-05

### **Título:** Auto-scheduling de entrevistas

### **Descripción:**

Como candidato, quiero seleccionar un horario disponible para mi entrevista, para evitar intercambios de correos.

### **Prioridad:** P1

### **Acceptance Criteria (Gherkin):**

```
Scenario: Generación de link de scheduling
Given un candidato aprobado
When pasa a etapa "Entrevista"
Then el sistema genera un link único

Scenario: Visualización de slots
Given el candidato accede al link
Then ve horarios disponibles

Scenario: Selección de horario
When el candidato elige un slot
Then el sistema confirma la reserva

Scenario: Creación de evento
Then se crea un evento en el calendario del entrevistador

Scenario: Confirmación
Then el candidato recibe confirmación automática

Scenario: Timezone
Then los horarios se muestran según la zona del candidato
```

### **Criterios INVEST:**

- **Independent:** Parcial
- **Negotiable:** Sí
- **Valuable:** Alto
- **Estimable:** Sí
- **Small:** Moderado
- **Testable:** Sí

---

# 3. Backlog

[Priorización: MoSCoW (Must/Should/Could/Won’t) para definir alcance MVP.]

| **ID** | **User Story** | **Prioridad** | **Impacto** | **Esfuerzo** | **MVP** | **Justificación** |
| --- | --- | --- | --- | --- | --- | --- |
| US-01 | Ranking automático de candidatos con explicación | **Must** | Alto | Medio | Sí | Es el núcleo del producto. Sin ranking confiable, LTI no aporta valor diferencial frente a un ATS tradicional. |
| US-02 | Smart Summary estructurado de candidatos | **Must** | Alto | Bajo | Sí | Reduce drásticamente el tiempo de lectura. Complementa al ranking y permite decisiones rápidas. Alto valor con bajo coste. |
| US-03 | Pipeline visual de candidatos (Kanban) | **Must** | Alto | Medio | Sí | Es la interfaz principal de uso. Sin pipeline no hay forma usable de gestionar el proceso. |
| US-04 | Aprobación de candidatos vía Slack | **Should** | Alto | Medio | No | Aumenta adopción de managers, pero no es necesario para validar el core (ranking + decisión). Puede añadirse tras validar uso. |
| US-05 | Auto-scheduling de entrevistas | **Should** | Medio | Medio | No | Mejora eficiencia operativa, pero no es diferencial inicial. No valida el valor central del producto (decisión inteligente). |

---

# 4. Desglose Técnico (Tickets)

## 🧩 EPIC: US-01 – AI Ranking con explicación

---

### 🎫 TICKET 1

#### Tipo de ticket: Investigación

#### Título: [AI Ranking]: Definición del modelo de scoring y explicabilidad

#### Descripción Detallada:

**Propósito:**

Definir cómo se calcula el score (0–100) y cómo se generan las explicaciones para garantizar consistencia, confianza y viabilidad técnica.

**Detalles Específicos:**

- Definir inputs:
    - CV parseado
    - Job Description
- Definir método:
    - embeddings + similitud
    - reglas heurísticas (skills, seniority)
- Definir output:
    - score normalizado
    - top 3 matches
    - top 2 gaps
- Definir fallback si falla IA

---

#### Criterios de Aceptación:

**Expectativas Claras:**

- Documento técnico con:
    - fórmula de scoring
    - estructura JSON de salida
- Definición clara de explicabilidad

**Pruebas de Validación:**

- Review con equipo de backend + product
- Aprobación del modelo para implementación

---

- Prioridad: Must
- Estimación: 12h
- Asignación: Data/AI + Backend
- Tags: AI, research, core
- Comentarios: Base crítica del producto
- Enlaces: PRD sección 5.1
- Historial de Cambios:

---

### 🎫 TICKET 2

#### Tipo de ticket: Tarea técnica

#### Título: [AI Pipeline]: Procesamiento de CV y generación de embeddings

#### Descripción Detallada:

**Propósito:**

Implementar pipeline que procese CVs y genere embeddings para permitir el cálculo de similitud.

**Detalles Específicos:**

- Extraer texto de CV (PDF/DOCX)
- Llamar a API de embeddings
- Guardar vector en DB
- Manejo async vía cola
- Idempotencia

---

#### Criterios de Aceptación:

**Expectativas Claras:**

- CV procesado automáticamente al subir
- Embedding generado y almacenado

**Pruebas de Validación:**

- Subir CV → verificar vector en DB
- Simular fallo → retry funciona

---

- Prioridad: Must
- Estimación: 16h
- Asignación: Backend
- Tags: backend, AI, pipeline
- Comentarios: Dependencia directa del scoring
- Enlaces: Arquitectura AI Orchestrator
- Historial de Cambios:

---

### 🎫 TICKET 3

#### Tipo de ticket: Tarea técnica

#### Título: [AI Ranking]: Servicio de cálculo de score y explicación

#### Descripción Detallada:

**Propósito:**

Implementar servicio que calcule el score del candidato y genere explicación estructurada.

**Detalles Específicos:**

- Input:
    - embedding CV
    - embedding JD
- Output:
    - score (0–100)
    - explanation JSON:
        - strengths[]
        - gaps[]
- Normalización del score

---

#### Criterios de Aceptación:

**Expectativas Claras:**

- Score calculado correctamente
- Explicación generada

**Pruebas de Validación:**

- Comparar múltiples candidatos → orden consistente
- Verificar presencia de razones y gaps

---

- Prioridad: Must
- Estimación: 20h
- Asignación: Backend + AI
- Tags: backend, AI, core
- Comentarios: Lógica crítica del producto
- Enlaces: Ticket 1
- Historial de Cambios:

---

### 🎫 TICKET 4

#### Tipo de ticket: Tarea técnica

#### Título: [Database]: Extensión de modelo para score y explicación

#### Descripción Detallada:

**Propósito:**

Persistir score y explicación para cada aplicación.

**Detalles Específicos:**

- Añadir campos en `Application`:
    - ai_score (decimal)
    - ai_explanation (JSONB)
- Indexación básica
- Compatibilidad con multi-tenancy

---

#### Criterios de Aceptación:

**Expectativas Claras:**

- Datos guardados correctamente
- Query eficiente

**Pruebas de Validación:**

- Insert / read test
- Validación JSON estructura

---

- Prioridad: Must
- Estimación: 6h
- Asignación: Backend
- Tags: database
- Comentarios: Necesario para UI
- Enlaces: Modelo de datos
- Historial de Cambios:

---

### 🎫 TICKET 5

#### Tipo de ticket: Tarea técnica

#### Título: [API]: Endpoint de listado de candidatos con ranking

#### Descripción Detallada:

**Propósito:**

Exponer API que devuelva candidatos ordenados por score.

**Detalles Específicos:**

- Endpoint:
    - GET /applications?job_id=
- Orden por ai_score desc
- Incluir:
    - nombre
    - score
    - resumen corto

---

#### Criterios de Aceptación:

**Expectativas Claras:**

- Lista ordenada correctamente
- Latencia < 500ms

**Pruebas de Validación:**

- Test con múltiples candidatos
- Validar orden

---

- Prioridad: Must
- Estimación: 8h
- Asignación: Backend
- Tags: API
- Comentarios: Base del frontend
- Enlaces: US-03
- Historial de Cambios:

---

### 🎫 TICKET 6

#### Tipo de ticket: Característica

#### Título: [UI]: Visualización de ranking en lista de candidatos

#### Descripción Detallada:

**Propósito:**

Permitir al recruiter ver ranking directamente en la UI.

**Detalles Específicos:**

- Mostrar score visible
- Orden automático
- Badge visual (color)

---

#### Criterios de Aceptación:

**Expectativas Claras:**

- Score visible por candidato
- Orden correcto en UI

**Pruebas de Validación:**

- UI refleja orden backend
- Responsive

---

- Prioridad: Must
- Estimación: 10h
- Asignación: Frontend
- Tags: UI, frontend
- Comentarios: UX crítica
- Enlaces: Diseño Kanban
- Historial de Cambios:

---

### 🎫 TICKET 7

#### Tipo de ticket: Característica

#### Título: [UI]: Vista de explicación del score

#### Descripción Detallada:

**Propósito:**

Mostrar al recruiter por qué un candidato tiene ese score.

**Detalles Específicos:**

- Modal o expand
- Mostrar:
    - fortalezas
    - gaps
- Máx 5 líneas

---

#### Criterios de Aceptación:

**Expectativas Claras:**

- Explicación visible y clara
- No supera longitud definida

**Pruebas de Validación:**

- Abrir/cerrar correctamente
- Datos coherentes con backend

---

- Prioridad: Must
- Estimación: 8h
- Asignación: Frontend
- Tags: UI, explainability
- Comentarios: Clave para confianza
- Enlaces: Ticket 3
- Historial de Cambios:

---

### 🎫 TICKET 8

#### Tipo de ticket: Integración

#### Título: [AI Integration]: Integración con API de embeddings y LLM

#### Descripción Detallada:

**Propósito:**

Conectar sistema con proveedor de IA.

**Detalles Específicos:**

- Endpoint embeddings
- Endpoint generación texto
- Manejo de errores y retries

---

#### Criterios de Aceptación:

**Expectativas Claras:**

- Requests exitosas
- Fallback en fallo

**Pruebas de Validación:**

- Mock API tests
- Simulación de error

---

- Prioridad: Must
- Estimación: 12h
- Asignación: Backend
- Tags: integration, AI
- Comentarios: Dependencia externa crítica
- Enlaces: Arquitectura
- Historial de Cambios:

---

### 🎫 TICKET 9

#### Tipo de ticket: QA

#### Título: [QA]: Testing end-to-end de pipeline de ranking

#### Descripción Detallada:

**Propósito:**

Validar que todo el flujo funciona correctamente.

**Detalles Específicos:**

- Desde subida CV → ranking → UI

---

#### Criterios de Aceptación:

**Expectativas Claras:**

- Flujo completo funcional
- Sin errores críticos

**Pruebas de Validación:**

- Test E2E
- Casos edge:
    - CV vacío
    - fallo IA

---

- Prioridad: Must
- Estimación: 10h
- Asignación: QA
- Tags: QA, testing
- Comentarios: Garantiza calidad MVP
- Enlaces: US-01
- Historial de Cambios:

## 🧩 EPIC: US-02 – Smart Summary de candidatos

---

### 🎫 TICKET 1

#### Tipo de ticket: Investigación

#### Título: [AI Summary]: Definición de formato estructurado y prompt

#### Descripción Detallada:

**Propósito:**

Definir un formato de resumen consistente que permita comparar candidatos rápidamente y reducir ambigüedad del output del LLM.

**Detalles Específicos:**

- Definir estructura obligatoria:
    - experiencia_relevante
    - skills_clave
    - red_flags
    - nivel_estimado
- Definir límites:
    - máximo 5 bullets
    - longitud máxima por bullet
- Diseñar prompt template
- Definir idioma inicial (ej: ES o EN)
- Definir fallback (ej: “Resumen no disponible”)

---

#### Criterios de Aceptación:

**Expectativas Claras:**

- Documento con:
    - JSON schema del summary
    - prompt definido
- Aprobación por Product + Backend

**Pruebas de Validación:**

- Test manual con 3 CVs → formato consistente
- Validación de longitud

---

- Prioridad: Must
- Estimación: 10h
- Asignación: Product + AI + Backend
- Tags: AI, research, summary
- Comentarios: Clave para evitar outputs inconsistentes
- Enlaces: PRD sección Smart Summary
- Historial de Cambios:

---

### 🎫 TICKET 2

#### Tipo de ticket: Tarea técnica

#### Título: [AI Pipeline]: Generación de resumen estructurado vía LLM

#### Descripción Detallada:

**Propósito:**

Implementar generación automática de summaries usando el CV parseado.

**Detalles Específicos:**

- Input:
    - texto CV
    - contexto JD
- Llamada a LLM con prompt definido
- Output:
    - JSON estructurado
- Procesamiento async vía queue
- Timeout + retry

---

#### Criterios de Aceptación:

**Expectativas Claras:**

- Summary generado automáticamente tras procesar CV
- Respuesta estructurada válida

**Pruebas de Validación:**

- Subir CV → summary generado
- Validar estructura JSON
- Simular fallo → retry correcto

---

- Prioridad: Must
- Estimación: 14h
- Asignación: Backend
- Tags: backend, AI, pipeline
- Comentarios: Dependiente del parsing previo
- Enlaces: US-01 pipeline
- Historial de Cambios:

---

### 🎫 TICKET 3

#### Tipo de ticket: Tarea técnica

#### Título: [Validation]: Normalización y validación de summaries

#### Descripción Detallada:

**Propósito:**

Evitar outputs inconsistentes o mal formateados del LLM.

**Detalles Específicos:**

- Validar JSON recibido
- Forzar:
    - máximo 5 bullets
    - campos obligatorios
- Sanitización de texto
- Fallback si falla validación

---

#### Criterios de Aceptación:

**Expectativas Claras:**

- Todos los summaries cumplen formato
- No hay datos corruptos en DB

**Pruebas de Validación:**

- Test con outputs inválidos
- Validar fallback

---

- Prioridad: Must
- Estimación: 8h
- Asignación: Backend
- Tags: backend, validation
- Comentarios: Evita bugs en UI
- Enlaces: Ticket 2
- Historial de Cambios:

---

### 🎫 TICKET 4

#### Tipo de ticket: Tarea técnica

#### Título: [Database]: Persistencia de smart summary

#### Descripción Detallada:

**Propósito:**

Guardar el summary para evitar regeneraciones y mejorar performance.

**Detalles Específicos:**

- Añadir campo en `Application`:
    - ai_summary (JSONB)
- Opcional:
    - ai_summary_status (pending, done, error)

---

#### Criterios de Aceptación:

**Expectativas Claras:**

- Summary persistido correctamente
- Query eficiente

**Pruebas de Validación:**

- Insert/read correcto
- Validar estructura JSON

---

- Prioridad: Must
- Estimación: 6h
- Asignación: Backend
- Tags: database
- Comentarios: Necesario para UI rápida
- Enlaces: Modelo de datos
- Historial de Cambios:

---

### 🎫 TICKET 5

#### Tipo de ticket: Tarea técnica

#### Título: [API]: Endpoint de consulta de summary

#### Descripción Detallada:

**Propósito:**

Exponer summaries al frontend.

**Detalles Específicos:**

- Endpoint:
    - GET /applications/:id
- Incluir:
    - ai_summary
    - status

---

#### Criterios de Aceptación:

**Expectativas Claras:**

- Endpoint devuelve summary correctamente
- Latencia baja

**Pruebas de Validación:**

- Test API
- Validar respuesta JSON

---

- Prioridad: Must
- Estimación: 6h
- Asignación: Backend
- Tags: API
- Comentarios: Consumido por UI
- Enlaces: Ticket 4
- Historial de Cambios:

---

### 🎫 TICKET 6

#### Tipo de ticket: Característica

#### Título: [UI]: Visualización de smart summary en tarjeta de candidato

#### Descripción Detallada:

**Propósito:**

Permitir al recruiter ver rápidamente el resumen sin abrir el CV.

**Detalles Específicos:**

- Mostrar:
    - 3–5 bullets
- Truncado elegante
- Diseño legible

---

#### Criterios de Aceptación:

**Expectativas Claras:**

- Summary visible en lista
- No rompe layout

**Pruebas de Validación:**

- UI consistente
- Responsive

---

- Prioridad: Must
- Estimación: 8h
- Asignación: Frontend
- Tags: UI, frontend
- Comentarios: Impacto directo en UX
- Enlaces: US-03 pipeline
- Historial de Cambios:

---

### 🎫 TICKET 7

#### Tipo de ticket: Característica

#### Título: [UI]: Vista expandida de resumen completo

#### Descripción Detallada:

**Propósito:**

Permitir ver el summary completo con estructura clara.

**Detalles Específicos:**

- Modal / expand
- Secciones:
    - experiencia
    - skills
    - red flags
    - nivel

---

#### Criterios de Aceptación:

**Expectativas Claras:**

- Secciones visibles claramente
- UX simple

**Pruebas de Validación:**

- Abrir/cerrar correctamente
- Datos coherentes

---

- Prioridad: Must
- Estimación: 6h
- Asignación: Frontend
- Tags: UI
- Comentarios: Complementa ticket 6
- Enlaces: Ticket 1
- Historial de Cambios:

---

### 🎫 TICKET 8

#### Tipo de ticket: Integración

#### Título: [AI Integration]: Integración con proveedor LLM para summaries

#### Descripción Detallada:

**Propósito:**

Conectar con API de generación de texto.

**Detalles Específicos:**

- Configurar endpoint LLM
- Manejo de errores
- Rate limiting básico
- Logging

---

#### Criterios de Aceptación:

**Expectativas Claras:**

- Requests exitosas
- Manejo de errores robusto

**Pruebas de Validación:**

- Mock API
- Simulación fallo

---

- Prioridad: Must
- Estimación: 10h
- Asignación: Backend
- Tags: integration, AI
- Comentarios: Dependencia externa
- Enlaces: Arquitectura AI
- Historial de Cambios:

---

### 🎫 TICKET 9

#### Tipo de ticket: QA

#### Título: [QA]: Testing end-to-end de generación de summary

#### Descripción Detallada:

**Propósito:**

Validar que el flujo completo funciona correctamente.

**Detalles Específicos:**

- Desde CV → summary → UI

---

#### Criterios de Aceptación:

**Expectativas Claras:**

- Summary visible correctamente
- Sin errores críticos

**Pruebas de Validación:**

- Test E2E
- Edge cases:
    - CV vacío
    - fallo IA

---

- Prioridad: Must
- Estimación: 8h
- Asignación: QA
- Tags: QA, testing
- Comentarios: Garantiza calidad MVP
- Enlaces: US-02
- Historial de Cambios:

---

## 📋 Backlog Técnico – US-01 + US-02

| **Épica** | **ID** | **Título** | **Tipo** | **Prioridad** | **Impacto** | **Estimación** | **Asignación** | **Tags** | **MVP** | **Justificación** |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| US-01 | T1 | Definición del modelo de scoring y explicabilidad | Investigación | Must | Alto | 12h | AI + Backend | AI, research | Sí | Define cómo funciona el core del producto; sin esto no hay ranking confiable |
| US-01 | T2 | Pipeline de procesamiento de CV y embeddings | Tarea técnica | Must | Alto | 16h | Backend | backend, AI, pipeline | Sí | Base técnica para calcular similitud semántica |
| US-01 | T3 | Servicio de cálculo de score y explicación | Tarea técnica | Must | Alto | 20h | Backend + AI | backend, AI, core | Sí | Núcleo del sistema de decisión; genera score y explicación |
| US-01 | T4 | Persistencia de score y explicación | Tarea técnica | Must | Medio | 6h | Backend | database | Sí | Necesario para performance y consistencia |
| US-01 | T5 | Endpoint API listado de candidatos ordenados | Tarea técnica | Must | Alto | 8h | Backend | API | Sí | Permite consumir ranking desde frontend |
| US-01 | T6 | UI: Visualización de ranking en lista | Característica | Must | Alto | 10h | Frontend | UI, frontend | Sí | Hace visible el valor del ranking |
| US-01 | T7 | UI: Vista de explicación del score | Característica | Must | Alto | 8h | Frontend | UI, explainability | Sí | Clave para generar confianza en la IA |
| US-01 | T8 | Integración con APIs de embeddings y LLM | Integración | Must | Alto | 12h | Backend | integration, AI | Sí | Dependencia externa crítica para IA |
| US-01 | T9 | QA end-to-end pipeline de ranking | QA | Must | Alto | 10h | QA | QA, testing | Sí | Garantiza funcionamiento completo del flujo |
| US-02 | T1 | Definición de formato estructurado y prompt | Investigación | Must | Alto | 10h | Product + AI + Backend | AI, research | Sí | Asegura consistencia y utilidad del summary |
| US-02 | T2 | Generación de resumen estructurado vía LLM | Tarea técnica | Must | Alto | 14h | Backend | backend, AI, pipeline | Sí | Funcionalidad core de automatización |
| US-02 | T3 | Validación y normalización de summaries | Tarea técnica | Must | Alto | 8h | Backend | backend, validation | Sí | Evita outputs inconsistentes del LLM |
| US-02 | T4 | Persistencia de smart summary | Tarea técnica | Must | Medio | 6h | Backend | database | Sí | Mejora rendimiento y evita recomputo |
| US-02 | T5 | Endpoint API de summary | Tarea técnica | Must | Alto | 6h | Backend | API | Sí | Permite consumo desde frontend |
| US-02 | T6 | UI: Visualización de summary en tarjeta | Característica | Must | Alto | 8h | Frontend | UI, frontend | Sí | Reduce lectura de CVs |
| US-02 | T7 | UI: Vista expandida de resumen | Característica | Must | Medio | 6h | Frontend | UI | Sí | Mejora comprensión sin fricción |
| US-02 | T8 | Integración con proveedor LLM | Integración | Must | Alto | 10h | Backend | integration, AI | Sí | Necesario para generar summaries |
| US-02 | T9 | QA end-to-end summary | QA | Must | Alto | 8h | QA | QA, testing | Sí | Garantiza calidad del flujo completo |

---