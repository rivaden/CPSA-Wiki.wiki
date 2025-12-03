# 🧭 Gestión del Trabajo desde el Ingreso del Proyecto
**Del Backlog de Proyectos → Iniciativa → Features → Tasks → Sprints**

Esta página define cómo se **organiza, desglosa y planifica el trabajo** desde que entra un proyecto hasta su ejecución semanal, de forma **clara, trazable y controlada**.

El objetivo del sistema es simple:  
**evitar tasquear sin diseño, trabajar sin foco y perder el control del avance real.**

---

## 1) Cuando Entra un Proyecto

Cuando llega una demanda nueva, puede originarse por:

- Pedido del negocio
- Pedido de gerencia
- Necesidad técnica estructural 

Se aplica **SIEMPRE** este orden:

- ❌ **NO se crean Tasks**
- ✅ **Se crea una INICIATIVA**

La **Iniciativa es el registro formal del proyecto**.

### Datos mínimos obligatorios de la Iniciativa
- Nombre del proyecto
- Objetivo general
- Área solicitante
- Sistemas involucrados
- Estado: `Proposed` / `Active`

> 👉 En esta etapa el proyecto queda **registrado**, pero **todavía no hay ejecución**.

---

## 2) De la Iniciativa se Definen las FEATURES (Mapa del Proyecto)

Luego se define qué partes concretas del sistema hay que construir.  
Esas partes son las **Features**.

Cada Feature representa, por ejemplo:
- Un módulo
- Una integración
- Un bloque funcional completo

### Ejemplo
**Iniciativa:** Sistema de Gestión de Combustibles  
**Features:**
- Integración con el Sistema de Despacho
- Módulo de Laboratorio Químico
- Módulo de Registraciones de Movimientos de Tanques
- Reportes Operativos

### Reglas
- Cada Feature se crea como **child de la Iniciativa**.
- En esta etapa **NO se crean Tasks**.
- Acá se arma el **mapa completo del proyecto**.

---

## 3) Priorización de FEATURES (Qué se Trabaja Ahora)

No se trabajan todas las Features a la vez.

Antes de tasquear se define:
- Qué Feature queda **activa**
- Cuáles quedan **en espera**

Solo las Features **activas** pueden generar Tasks.

> **Regla operativa:**  
> Feature sin prioridad activa = **no se tasquea**.

Esto mantiene foco y evita **frentes abiertos innecesarios**.

---

## 4) Derivación de FEATURES en TASKS (Ejecución)

Solo cuando una Feature está **activa**:

- Se crean las **Tasks como hijas de esa Feature**.
- Cada Task representa una **acción técnica concreta y verificable**.

### Ejemplo
**Feature:** Integración con el Sistema de Despacho
**Tasks:**
- Analizar estructura de interfaz
- Mapear campos
- Probar envío en QA
- Validar datos de integración

### Reglas
- Toda Task debe tener **Feature padre obligatoriamente**.
- No se crean Tasks por actividad genérica (`revisar`, `ver`, `analizar`).
- Las Tasks describen **resultados técnicos**, no esfuerzos mentales.

---

## 5) Criterios de Desglose con Visión a Futuros Sprints

El desglose **no se hace solo para la semana en curso**.  
Se hace con una **visión mínima de continuidad**.

El trabajo se separa en **tres capas**:

### Capa 1 — Tasks del Sprint Actual
- Son las únicas que entran a planificación.
- Tienen dependencias resueltas.
- Producen avance inmediato.

### Capa 2 — Tasks del Próximo Sprint
- Ya están identificadas.
- Quedan en estado `Proposed`.
- No se comprometen aún.

### Capa 3 — Trabajo Futuro
- Se deja como **notas en la Feature**.
- No se crean como Tasks todavía.
- No se estiman.

> **Regla práctica:**  
> Nunca se desglosa en detalle más allá de  
> **1 sprint completo + 1 sprint tentativo**.  
> Esto evita **retrabajo y planificación ficticia**.

---

## 6) Flujo Operativo Resumido del Sistema

En el orden real de trabajo:

    🚀 Llega un Proyecto al Backlog
            │
            ▼
    📘 Se crea la Iniciativa
            │
            ▼
    🧩 Se crean las Features
       (mapa funcional)
            │
            ▼
    🎯 Se priorizan Features
            │
            ▼
    ✅ Solo Features activas
          generan Tasks
            │
            ▼
    🗓️ Tasks → Planificación
            por Sprint
            │
            ▼
    ⚙️ Avanza la Task
          ↓
        Avanza la Feature
            │
            ▼
    🏁 Avanza la Feature
          → Avanza la Iniciativa


