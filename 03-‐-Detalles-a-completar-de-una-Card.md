# 🧭 Guía de Campos Obligatorios y Validaciones en Azure DevOps

Esta página define qué información debe cargarse en cada Card para que sea **válida, trazable y auditable** dentro del dashboard.  
Una Card mal cargada rompe el control del proyecto, aunque el trabajo técnico esté bien hecho.

---

## 1) 📌 Campos Comunes a TODA Card (Obligatorios)

Estos campos deben completarse siempre, sin importar si la Card es **Task, Feature o Iniciativa**:

### 🏷️ Título
- Claro, técnico y específico.
- Debe permitir entender el contenido **sin abrir la descripción**.
- Incorrecto: `Revisión`  
- Correcto: `Validación de reglas FI/GL en QA`

### 📝 Descripción
Debe explicar:
- Qué se busca resolver.
- Qué se espera como resultado.
- Qué condición marca que está completa.

Una descripción vaga **invalida la Card**.

### 🔄 Estado
- `Proposed` | `Active` | `Blocked` | `Done` (o equivalentes del tablero).
- El estado debe reflejar la **realidad operativa**, no la intención.

### 👤 Responsable
- Un solo **dueño técnico** claro.
- Evita Cards “sin padre técnico”.

---

## 2) 🔧 Detalles a Completar en una TASK

La **Task es la unidad mínima de ejecución**.  
Si estos campos no están completos, la Task **no debe ejecutarse**.

### 2.1 Campos Obligatorios de una Task

**🔗 Feature Padre (link obligatorio)**  
La Task debe estar vinculada como child de una Feature.  
Sin este vínculo, la Task es **inválida**.

**🌱 Entorno**  
`DEV` | `QA` | `PRD`  
Define el **nivel de riesgo técnico**.

**🚦 Prioridad**  
`P1` | `P2` | `P3` | `P4`

**⏱️ Esfuerzo Estimado (Base)**  
`1 h` | `2 h` | `4 h` | `8 h` | `16 h`

**📊 Esfuerzo Real (si corresponde)**  
Horas efectivamente consumidas cuando la Task está en curso o finalizada.

**⛔ Bloqueo Técnico**  
`Sí` / `No`  
Si es **Sí**, debe indicarse la causa concreta:
- Falta de acceso
- Dependencia externa
- Ambiente caído
- Validación pendiente

**📅 Semana Objetivo**  
Semana en la que se espera ejecutar o avanzar la Task.

---

### 2.2 Campos Recomendados (Mejora de Control)

- ✅ **Resultado Técnico Esperado**  
  Ej.: `Endpoint operativo`, `Regla validada`, `Script ejecutado`
- 📎 **Artefacto Asociado**  
  Link a repo, documento, script o evidencia.
- 🛠️ **Comentarios Técnicos de Ejecución**  
  Breve registro de lo realizado.

---

### 2.3 ✔️ Validación Rápida de Calidad de una Task

Antes de darla por válida, verificar:

- [ ] Tiene Feature padre  
- [ ] Tiene entorno definido  
- [ ] Tiene esfuerzo estimado  
- [ ] Tiene criterio de cierre  
- [ ] Tiene responsable  

Si falta uno → **Task inválida**.

---

## 3) 🧩 Detalles a Completar en una FEATURE

La **Feature representa una capacidad funcional** y es donde se mide el **avance real**.

### 3.1 Campos Obligatorios de una Feature

- 🔗 **Iniciativa Padre (link obligatorio)**  
  La Feature debe estar vinculada como child de una Iniciativa.
- 📋 **Descripción de Alcance**
  - Qué funcionalidad incluye.
  - Qué queda explícitamente fuera.
- 🚦 **Prioridad de la Feature**
  - Alta / Media / Baja.
- 📈 **Avance Real (%)**
  - Basado en resultado técnico, no en percepción.
- 🧱 **Tasks Hijas**
  - Todas las Tasks que construyen esta Feature deben estar vinculadas.

---

### 3.2 Campos Recomendados

- Avance Planificado (%)
- Riesgos Técnicos
- Dependencias con otras Features
- Fecha objetivo de madurez

---

### 3.3 ✔️ Validación de Calidad de una Feature

- [ ] Tiene Iniciativa padre  
- [ ] Tiene Tasks reales asociadas  
- [ ] Tiene avance en %  
- [ ] El avance está respaldado por Tasks ejecutadas  

---

## 4) 🏗️ Detalles a Completar en una INICIATIVA

La **Iniciativa es el nivel estratégico** del sistema.

### 4.1 Campos Obligatorios de una Iniciativa

- 🧭 **Descripción General**
  - Objetivo macro del proyecto.
  - Impacto en negocio y sistemas.
- 🔄 **Estado del Proyecto**
  - `Proposed` | `Active` | `Paused` | `Closed`
- 🗓️ **Horizonte Temporal**
  - Fecha estimada de inicio / fin.
- 🧩 **Features Asociadas**
  - Todas las Features deben colgar de la Iniciativa.

---

### 4.2 Campos Recomendados

- Valor de Negocio
- Riesgos Estratégicos
- Dependencias externas
- Presupuesto (si aplica)

---

## 5) ⚠️ Evitar 

- Tasks sin Feature padre.
- Features sin Iniciativa padre.
- Cards sin responsable.
- Cards sin entorno definido.
- Cards sin esfuerzo estimado.
- Avances en % sin respaldo técnico.
- Estados que no reflejan la realidad.
- Descripciones vagas tipo `ver`, `revisar`, `analizar` sin objetivo claro.

Cada uno de estos errores rompe la **trazabilidad del tablero**.

---

## 6) ✅ Principio Final de Calidad de una Card

Una Card bien cargada **se puede auditar sin explicaciones verbales**.  
Una Card mal cargada **obliga a reuniones innecesarias**.

Completar correctamente una Card no es “orden administrativo”, es:
- Mantener el **control técnico real**.
- Proteger el **tiempo del equipo**.
- Defender el avance con **datos verificables**.
