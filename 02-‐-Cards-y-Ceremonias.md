# WIKI - Modelo de Cards en Azure DevOps
**CPSA - PMO | App de Negocio – Desarrollo**

*Nuevo Marco de Trabajo*

---

## 1. 🗂️ ¿Qué es una Card en Azure DevOps?

Una **Card** es la **representación visual** de un **Work Item** dentro de un tablero (*DashBoard*, *Backlog* o *Sprint*).

Un **Work Item** es el **registro formal** de la unidad de trabajo en Azure DevOps.  
Es la entidad que guarda:

- tipo (ITV, FTR, TKS, Subtask, BUG, etc.),
- estado,
- responsable,
- prioridad,
- esfuerzo,
- relaciones jerárquicas,
- historial de cambios.

La **Card** simplemente muestra ese Work Item en un formato **operativo**, pensado para gestionar el trabajo diario.

---

## 📌 Qué representa cada Card / Work Item

Cada Card corresponde a:

- Un **trabajo concreto**.  
- Un **tipo definido** (ITV, FTR, TKS, Subtask, BUG, etc.).  
- Un **responsable** claro.  
- Una **prioridad** y un **esfuerzo**.  
- Relaciones jerárquicas formales (ITV → FTR → TKS → Subtasks).  
- **Trazabilidad completa** extremo a extremo.

No son simples tareas sueltas: son **piezas estructuradas dentro de un esquema mayor de gobierno y trazabilidad**.

---

## 2. Jerarquía de las Cards

El sistema se organiza en **tres niveles jerárquicos**.  
Cada Card **debe ubicarse obligatoriamente en uno de ellos**:

### 2.1 Iniciativa
Nivel más alto. Representa un **proyecto estratégico** o un **gran objetivo de negocio o transformación**.

### 2.2 Feature
Capacidad funcional concreta dentro de una **Iniciativa**.  
Aquí se mide el **progreso técnico real**.

### 2.3 Task
Unidad mínima de ejecución.  
Cada Task **debe estar asociada a una Feature** y producir un **resultado técnico verificable**.

---

### Regla de Trazabilidad (Obligatoria)

Toda Card **debe respetar estrictamente** la siguiente cadena jerárquica:

  `Task → Feature → Iniciativa`.

---

## Ejemplo real de estructura
<img width="496" height="217" alt="image" src="https://github.com/user-attachments/assets/d1e913e3-7cb7-414e-9037-585000c5cc96" />


> Una Card que no respete esta jerarquía **no es válida dentro del sistema**.

---

## 3. Detalles a Cargar en Cada Tipo de Card

### 3.1 Iniciativa

Debe contener como mínimo:

- Título claro y descriptivo del proyecto.
- Descripción del **objetivo macro**  
  (ej.: *“Sistema de Gestión de Combustibles”*).
- Estado: `Proposed`, `Active`, `On Hold`, etc.
- Avance global en **porcentaje (%)**.
- Presupuesto y **fechas clave**.

---

### 3.2 Feature

Debe contener como mínimo:

- Nombre que identifique la **capacidad funcional**  
  (ej.: *“Implementación CTCO”*).
- Iniciativa **padre** a la que pertenece.
- Prioridad dentro del proyecto.
- Avance en **% medible**.
- Lista de **Tasks hijas** que la componen.

---

### 3.3 Task

Debe contener como mínimo:

- Descripción **técnica concreta** de la tarea.
- Feature **padre** a la que pertenece.
- Esfuerzo **estimado en horas**.
- Estado actual:  
  `Active`, `Investigate`, `Blocked`, `Completed`, etc.
- Bloqueos o **riesgos asociados**.

---

## 4. Marco de Trabajo: Cierres y Planning Semanal

### 4.1 Viernes — Cierre Técnico / Planning

El viernes por la tarde cada integrante usa el espacio para **una de estas dos cosas**:

#### A) Planning de nuevo trabajo (nuevas Iniciativas / Features / Tasks)

- Registrar la nueva **Iniciativa / Feature / Tasks** en Azure DevOps.
- Definir objetivo técnico de la semana siguiente.
- Estimar esfuerzo y asignar responsables.
- Verificar que se respete la trazabilidad:  
  `Task → Feature → Iniciativa`.

#### B) Registro de avances para la revisión del martes

- Consolidar lo trabajado en cada **Task activa**.
- Actualizar el **dashboard personal** con estado real (horas, estado, bloqueos).
- Cerrar Tasks completadas o pasar a `Blocked` / `Investigate` según corresponda.
- Dejar claro qué avance se mostrará el **martes** a nivel de **Feature**.

---

## 5. Principio Fundamental del Marco de Trabajo

> **El avance se mide a nivel de Features  
> y se gobierna a nivel de Iniciativas.**
