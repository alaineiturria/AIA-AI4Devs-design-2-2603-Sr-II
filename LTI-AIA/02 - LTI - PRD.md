# 02 - LTI - PRD

**Estado:** Draft v2 (Engineering Ready)

**Owner:** Product

**Stakeholders:** Engineering, Design, Data, Sales

**Última actualización:** Abril 2026

---

## 1. 🎯 Objetivo del Producto

Construir un ATS AI-native que reduzca el trabajo manual de reclutamiento mediante:

- Automatización del cribado
- Mejora de la colaboración recruiter–manager
- Eliminación de fricción operativa

### 🎯 Objetivos de negocio (6 meses)

- Reducir **Time-to-Hire en 30%**
- Aumentar **Manager Response Rate > 80% en <24h**
- Reducir tiempo operativo recruiter en **≥10h/semana**

---

## 2. 👥 Usuarios y Jobs-To-Be-Done

### Recruiter

- Filtrar candidatos rápido
- Coordinar managers
- Mantener pipeline actualizado

### Hiring Manager

- Dar feedback sin fricción
- Decidir rápido sin cambiar de herramienta

### Candidate

- Tener visibilidad del proceso
- Agendar fácilmente

---

## 3. 🚀 Alcance del MVP (v1)

### ✅ Incluido (P0)

1. **AI Ranking básico**
2. **Smart summaries**
3. **Integración Slack (solo lectura + aprobación)**
4. **Auto-scheduling entrevistas**
5. **Pipeline básico (kanban por etapas)**

---

### ⚠️ Incluido (P1)

- Workflow automation (triggers simples)
- Feedback estructurado
- Notificaciones automáticas

---

### ❌ Fuera de alcance (v1)

- Cultural fit AI
- Analytics predictivo avanzado
- Multi-language AI tuning
- Marketplace de integraciones

---

## 4. 🧩 User Stories + Acceptance Criteria

---

### US-01: AI Ranking

**Como** recruiter

**Quiero** ver candidatos ordenados automáticamente

**Para** priorizar revisión

### Acceptance Criteria

- Ranking visible en lista de candidatos
- Score entre 0–100
- Se recalcula al subir CV o editar JD
- Tiempo de procesamiento < 30s (async permitido)

### Edge cases

- CV vacío → score = null
- JD incompleta → warning visible

---

### US-02: Smart Summary

**Como** recruiter

**Quiero** un resumen automático

**Para** no leer CV completo

### Acceptance Criteria

- Máx. 5 bullets
- Incluye:
    - experiencia relevante
    - skills clave
    - red flags (si existen)
- Generación async (< 60s)

---

### US-03: Slack Approval

**Como** manager

**Quiero** aprobar candidatos desde Slack

**Para** no entrar al ATS

### Acceptance Criteria

- Notificación con:
    - nombre
    - score
    - resumen
- Botones:
    - ✅ Aprobar
    - ❌ Rechazar
- Sync en tiempo real con sistema

---

### US-04: Auto Scheduling

**Como** candidato

**Quiero** elegir horario

**Para** evitar emails

### Acceptance Criteria

- Link único por candidato
- Slots generados desde calendarios
- Confirmación automática
- Creación de evento en calendario

---

## 5. 🏗️ Requisitos Funcionales (Engineering Breakdown)

---

### 5.1 AI Processing Pipeline

- Input: CV + Job Description
- Output:
    - embedding vector
    - similarity score
    - summary

### Constraints

- Procesamiento async via queue
- Idempotencia requerida
- Retry en fallo (DLQ)

---

### 5.2 Collaboration System

- Slack integration (webhooks)
- Event-driven updates:
    - candidate_status_updated
    - feedback_added

---

### 5.3 Scheduling Engine

- Integración:
    - Google Calendar
    - Outlook (fase posterior opcional)
- Lógica:
    - intersección de disponibilidad
    - timezone-aware

---

## 6. ⚙️ Requisitos No Funcionales

### Performance

- Listado candidatos < 500ms
- Procesamiento AI async

### Escalabilidad

- Soportar 10k candidatos / día (MVP)
- Arquitectura event-driven

### Seguridad

- Multi-tenancy (RLS o equivalente)
- GDPR compliance:
    - delete candidate
    - data export

### Disponibilidad

- SLA 99.9%

---

## 7. 📊 Métricas y Telemetría

### Producto

- Time-to-hire
- % candidatos top entrevistados
- Tiempo medio de feedback manager

### Sistema

- Latencia AI processing
- Error rate pipelines
- Queue backlog

---

## 8. ⚠️ Riesgos y Mitigaciones

### Riesgo 1: Baja confianza en IA

- Mitigación:
    - mostrar score + explicación
    - no ocultar candidatos

---

### Riesgo 2: Sesgos algorítmicos

- Mitigación:
    - eliminar atributos sensibles
    - auditoría de outputs

---

### Riesgo 3: Dependencia de APIs externas

- Mitigación:
    - retries + fallback
    - cache parcial

---

### Riesgo 4: Baja adopción de managers

- Mitigación:
    - UX ultra simple en Slack
    - notificaciones accionables

---

## 9. 🧪 Plan de Lanzamiento

### Fase 1 (0–2 meses)

- Core pipeline + ranking
- UI básica recruiter

### Fase 2 (2–4 meses)

- Slack integration
- Scheduling

### Fase 3 (4–6 meses)

- Automatizaciones
- Optimización IA