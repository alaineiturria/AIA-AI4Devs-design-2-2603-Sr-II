# prompts

| Campo | Valor |
| --- | --- |
| **Autor** | Alaiñe Iturria Aguinaga |
| **Fecha** | 21/04/202 |
| **Ejercicio** | AI4Devs-design-2-2603_Sr-ll |
| **Agente** | Chatgpt |

> Este documento refleja el flujo de prompting utilizado para la resolución del ejercicio *AI4Devs-design-2-2603_Sr-ll*.

## 1. SETUP + CONTEXTO

Inicio una conversación con Chatgpt. Le copio el documento del ejercicio anterior.

```markdown
A continuación trabajaremos sobre este contexto → [01 - LTI – Documento de Definición de Producto y Arquitectura.md 
```

```markdown
Te paso tambien el PRD -> [02 - LTI - PRD.md]
```

## 2. GENERACIÓN DE USER STORIES

**Objetivo:** Crear las User Stories en base al MVP definido en el PDR.

**Prompt:**

```markdown
Basandote en el contexto de producto proporcionado,

Genera 5 User Stories del MVP siguiendo buenas prácticas.

Cada User Story debe incluir:

- ****ID:****
- ****Título:****
- ****Descripción:**** Como [rol], quiero [acción], para [beneficio]
- ****Prioridad:**** (P0 / P1 / P2)
- ****Acceptance Criteria (Gherkin):**** 
- Criterios INVEST (explica brevemente si cumple cada uno)

Hazlas listas para entrar en un sprint de desarrollo.
```

## 3. GENERACIÓN DEL BACKLOG

**Objetivo:** Generar el backlog.

**Prompt:**

```markdown
Actúa como un Senior Product Manager.

Con las historias de usuario dadas, genera un Product Backlog priorizado tipo jira. Cada historia de usuario US-xx una epica.

Requisitos:

- Usa MoSCoW o RICE (elige y explica por qué)
- Incluye:
    - ID
    - User Story
    - Prioridad
    - Impacto
    - Esfuerzo estimado (alto/medio/bajo)
- Indica qué entra en el MVP (primer release)
- Damelo resumido en modo tabla:

## 📋 Backlog

| ID | User Story | Prioridad | Impacto | Esfuerzo | MVP | Justificación |
| --- | --- | --- | --- | --- | --- | --- |
| US-01 | [Título] | Must | Alto | Medio | Sí | [Razón] |
| US-02 | [Título] | Must | Alto | Alto | Sí | [Razón] |
| US-03 | [Título] | Should | Medio | Bajo | No | [Razón] |
```

**Respuesta de la selección:**

> 
> 
> 
> Voy a usar **MoSCoW** en lugar de RICE por una razón clara:
> 
> 👉 Estás en fase **MVP / early product**, donde:
> 
> - No tienes datos reales aún (RICE se vuelve especulativo)
> - Necesitas **decisiones rápidas y alineadas con valor core**
> - Lo importante es: *qué entra o no entra*, no optimizar al milímetro
> 
> MoSCoW te permite:
> 
> - Forzar foco
> - Evitar scope creep
> - Alinear negocio + ingeniería fácilmente

### 4. Tickets

Se han desarrollado únicamente las dos primeras historias de usuario.

```jsx
Dada la siguiente user story:

[PEGA LA USER STORY]

Desglósala en tickets técnicos listos para un sprint.

Incluye:
- Frontend
- Backend
- Base de datos
- Integraciones
- QA

Cada ticket debe tener:

- Tipo de ticket: caracteristica, tarea tecnica, bug, mejora, investigación
- Título: [características del producto]: titulo descriptivo
- Descripción Detallada:
	* Propósito: Explicación de por qué es necesaria la tarea y qué problema resuelve.
	* Detalles Específicos: Información adicional sobre requerimientos específicos, restricciones, o condiciones necesarias para la realización de la tarea.
- Criterios de Aceptación:
	* Expectativas Claras: Lista detallada de condiciones que deben cumplirse para que el trabajo en el ticket se considere completado.
	* Pruebas de Validación: Pasos o pruebas específicas que se deben realizar para verificar que la tarea se ha completado correctamente.
- Prioridad
- Estimación de Esfuerzo (en horas)
- Asignación: Quién o qué equipo será responsable
- Etiquetas o Tags: Etiquetas que ayudan a clasificar el ticket por tipo (bug, mejora, tarea, etc.), por características del producto (UI, backend, etc.), o por sprint/versión.
- Comentarios y Notas:
- Enlaces o Referencias: enlaces a documentos, diseños, especificaciones o tickets relacionados que proporcionen contexto adicional o información necesaria para la ejecución de la tarea.
- Historial de Cambios: vacio
 
```

```jsx
Dame un resumen en modo tabla con los campos
Epica | ID | titulo | tipo | prioridad | Impacto | estimacion | asignacion | tags | MVP | Justificación |
```