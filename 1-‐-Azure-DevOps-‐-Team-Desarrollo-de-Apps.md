# WIKI — Modelo de Cards en Azure DevOps
**CPSA – PMO | App de Negocio – Desarrollo**

---

## 1. ¿Qué es una Card en el Dashboard?

Una **Card en Azure DevOps** es la **unidad básica de trabajo y control**.  
Cada Card representa un **elemento concreto de ejecución** asignado a tu equipo, con una **jerarquía clara** y un **rol definido**.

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

Siempre se debe cumplir la cadena:

Task → pertenece a una Feature
Feature → pertenece a una Iniciativa

Ejemplo real de tu estructura:

Iniciativa 272 – GCOM
 ├─ Feature 744 – Implementación CTCO
 │   ├─ Task 701 – Discovery CTCO – Gas Natural
 │   ├─ Task 944 – Discovery CTCO – Combustible Líquidos
 │   └─ Task 857 – Revisión de integraciones | PI
 ├─ Feature 692 – Implementación CTM
 ├─ Feature 693 – Implementación NP-PN
 └─ Feature 876 – Implementación CTSL



Una Card que no respete esta jerarquía **no es válida dentro del sistema**.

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

### 4.1 Viernes — Cierre Técnico y Planning Personal

Cada viernes por la tarde, cada integrante realiza su **cierre técnico interno** con estos objetivos:

- Consolidar lo trabajado en cada **Task**.
- Actualizar su **dashboard personal** con estado real.
- Planificar la **semana siguiente**.
- Preparar qué avances se mostrarán el **martes**.

---

### 4.2 Martes — Reunión de Coordinación y Avances

Cada martes se realiza la reunión para:

- Mostrar el avance **consolidado de Features**.
- Alinear **dependencias y riesgos** entre proyectos.
- Ajustar **prioridades** si es necesario.

---

## 5. Principio Fundamental del Marco de Trabajo

> **El avance se mide a nivel de Features  
> y se gobierna a nivel de Iniciativas.**

Metáfora operativa:

- Las **Tasks** son los **ladrillos**.
- Las **Features** son el **edificio**.
- Las **Iniciativas** son la **ciudad**.
