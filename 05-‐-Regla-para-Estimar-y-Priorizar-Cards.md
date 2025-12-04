# ⚖️ Modelo de Asignación de Esfuerzo y Prioridad Operativa

Esta página define cómo se **mide el trabajo**, cómo se **ordena por urgencia real** y cómo se **decide qué entra a cada Sprint**, evitando:
- sobrecargas de trabajo,
- falsas tareas prioritarias,
- planificación y organización,
- eficiencia en trabajo.

El tablero debe reflejar **capacidad real**.

---

## 1) 🧩 Qué Cards se Estiman y Cuáles No

En el sistema conviven tres tipos de Cards. **Solo una se estima en horas.**

### 📘 Iniciativa
- No se estima en horas.
- Es un contenedor estratégico.
- Se mide por estado: `Active`, `Paused`, `Closed`.

### 🧩 Feature
- No se estima en horas.
- Se mide por avance funcional (%).
- Representa valor entregable al proyecto.

### 🔧 Task
- ✅ Sí se estima en horas.
- Es la única unidad que **consume capacidad del Dev**.
- Es la única que **puede entrar al Sprint**.

**Regla dura:**  
Si algo va a consumir tiempo de un Dev, **tiene que ser una Task y estar estimada**.

Esto evita:
- trabajo “invisible”,
- consumo de horas sin control,
- desvíos imposibles de explicar a posteriori.

---

## 2) ⏱️ Unidad Oficial de Estimación

Todas las Tasks se estiman solo en estos bloques:

´1 h – 2 h – 4 h – 8 h – 16 h´


No se permiten:
- valores intermedios (3 h, 5 h, 6 h),
- decimales,
- ni “aproximados finos”.

**Fundamento técnico**
- La incertidumbre real del software no justifica precisión de media hora.
- La estimación es un **orden de magnitud**, no una predicción exacta.
- Los bloques permiten:
  - mover trabajo entre sprints,
  - redividir Tasks grandes,
  - detectar rápidamente subestimaciones.

**Regla de control:**  
- Una Task `>16 h` está mal descompuesta.  
- Una Task `<1 h` suele ser ruido operativo.

---

## 3) 🧠 Qué se Tiene en Cuenta al Estimar una Task

El Dev debe considerar explícitamente:
- Complejidad técnica.
- Grado de incertidumbre.
- Dependencias externas.
- Experiencia previa.
- Riesgo de retrabajo.
- Cantidad de validaciones necesarias.

La estimación no parte del optimismo, parte del **peor escenario razonable**.

---

## 4) 🔀 Ajuste por Carga Cognitiva (Multiproyecto)

El esfuerzo base **no es el esfuerzo real** si la persona trabaja en más de un proyecto.

**Ajuste obligatorio**

´
1 proyecto activo → × 1.00
2 proyectos activos → × 1.10
3 o más proyectos → × 1.20
´


**Fórmula operativa**

**Fundamento operativo**
Cambiar de proyecto implica:
- rearmar contexto mental,
- recordar decisiones previas,
- entender estados intermedios,
- validar supuestos.

Ese tiempo no produce avance funcional directo, pero **sí consume energía y horas reales**.

**Regla dura:**  
Toda Task planificada debe usar **esfuerzo ajustado**, no esfuerzo base.

No aplicar este ajuste genera:
- sprints sistemáticamente incumplidos,
- falsa percepción de baja productividad,
- presión estructural sobre el equipo.

---

## 5) 📊 Capacidad Real vs. Capacidad Teórica

**Referencia del sistema**
- Capacidad semanal teórica: **30 h**
- Capacidad máxima planificable: **26 h**
- Buffer obligatorio: **4 h**

El buffer absorbe:
- reuniones imprevistas,
- bloqueos de terceros,
- pruebas fallidas,
- validaciones tardías,
- soporte urgente.

**Regla de planificación:**  
Nunca se planifican más de **26 h por Dev**.

Planificar 30/30 equivale a asumir que:
- no habrá errores,
- no habrá bloqueos,
- no habrá cambios.

Eso **nunca ocurre** en sistemas reales.

---

## 6) ✅ Filtro de Entrada de una Task al Sprint

Una Task solo entra al Sprint si cumple **todas** estas condiciones:

- Tiene Feature padre.
- Tiene esfuerzo base.
- Tiene esfuerzo ajustado.
- Tiene responsable asignado.
- Entra dentro de la capacidad real del Dev.
- No tiene bloqueos conocidos.
- Tiene criterio de cierre definido.

Si falla una sola condición:
- ❌ No entra al Sprint.
- ✅ Queda para replanificación.

Esto garantiza que el Sprint represente **trabajo ejecutable**, no una lista de deseos.

---

# 🎯 PRIORIDAD DE CARDS

## 7) Dónde se Define la Prioridad

La prioridad se maneja en **dos planos**:

**Prioridad de Feature**
- Define qué parte del proyecto se trabaja ahora.
- La establece liderazgo técnico con validación de negocio.
- Impacta en asignación de capacidad y áreas en espera.

**Prioridad de Task**
- Define el orden interno de ejecución dentro de una Feature activa.

**Regla absoluta:**  
Nunca se planifican Tasks de Features **sin prioridad activa**.

---

## 8) 📶 Escala de Prioridad de Tasks

| Prioridad | Nombre corto          | Qué se bloquea si NO se hace                                   | Indicadores técnicos observables                                                                 | Tratamiento en el Sprint                                                                 |
|------------|------------------------|------------------------------------------------------------------|---------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------|
| **P1 🔥** | Incidente crítico      | 🛑 Operación en PRD o Feature crítica completa del Sprint        | PRD caído, usuarios sin poder operar, datos productivos incorrectos, integración productiva rota, cierre diario/mensual imposible | **Entra siempre.** Desplaza cualquier otra Task. Se atiende primero.                       |
| **P2 ⚠️** | Bloqueo de Feature     | ⛔ Una Feature del Sprint no puede cerrarse                     | QA bloqueado, dependencia técnica no resuelta, demo imposible, paso clave de la lógica de negocio sin implementar | **Entra sí o sí** si la Feature está en el Sprint. Se planifica después de los P1.        |
| **P3 ✅** | Avance normal          | ▶️ El Sprint sigue avanzando aunque esta Task se demore        | Desarrollo funcional normal, refactor local necesario pero no bloqueo, mejora funcional no crítica | **Entra solo si hay capacidad** después de P1 y P2. Puede moverse de Sprint sin romper nada. |
| **P4 🧹** | Orden / mejora menor   | ➖ No cambia el resultado del Sprint ni bloquea nada           | Ajustes visuales, limpieza de código, logging menor, documentación no crítica, README             | **No entra por defecto.** Solo si sobra capacidad o como trabajo de fondo.                |

---

## 🎯 Regla Única de Decisión (la que manda de verdad)

La prioridad se asigna por **lo que queda bloqueado de forma objetiva** si la Task no se hace.  
**Nunca** por:

- quién lo pide,
- quién grita más fuerte,
- qué “parece” urgente.

---

## 🧠 Mini-check mental para el Dev antes de elegir la prioridad

> “Si esta Task no se hace a tiempo, ¿qué se frena exactamente?”

- Si se frena **PRD o una Feature clave completa** → **P1 🔥**  
- Si se frena **solo la Feature del Sprint** → **P2 ⚠️**  
- Si **no se frena nada**, pero suma avance → **P3 ✅**  
- Si **no cambia el resultado del Sprint**, solo ordena → **P4 🧹**

---

Este esquema, combinado con el **modelo de esfuerzo y capacidad**, convierte la planning en un proceso **técnico, defendible y repetible**, no en una discusión de percepciones, egos o urgencias inventadas.


---

## 9) 🔄 Orden Correcto entre Prioridad, Esfuerzo y Capacidad

´Se define la Feature prioritaria
→ Se definen sus Tasks candidatas
→ Se estima cada Task
→ Se ajusta por carga cognitiva
→ Se valida contra la capacidad real
→ Recién entonces se ordenan por prioridad
→ Entran al sprint solo las que entran en capacidad´



Nunca al revés.

---

## 10) 🚨 Cuando “Todo es Prioritario”

Orden técnico de decisión:
1. Bloqueos productivos.
2. Riesgos de corte de servicio.
3. Compromisos externos.
4. Avance normal de proyecto.
5. Mejora interna.

Y además se debe:
- bajar Tasks,
- postergar Features,
- o reasignar capacidad.

Si todo es P1, el sistema **pierde capacidad de decisión**.

---

## 11) ⏭️ Qué Pasa con una Task No Finalizada

Una Task no finalizada **no se hereda automáticamente** al Sprint siguiente.

Debe pasar por:
- nueva estimación,
- nueva validación contra capacidad,
- nueva asignación de prioridad.

Arrastrar Tasks por inercia:
- oculta desvíos,
- falsea estadísticas,
- acumula deuda de planificación.

---
## 12) 🧪 Diferencia Técnica entre Trabajo y Avance 

### Tabla Operativa

| Concepto | Qué es en la práctica                                                                 | Qué NO es                                                     | Ejemplos concretos                                                                 |
|----------|----------------------------------------------------------------------------------------|---------------------------------------------------------------|--------------------------------------------------------------------------------------|
| **Trabajo** | Horas que un Dev estuvo codificando, configurando, probando o analizando              | Que algo ya funcione en el sistema                            | Programé, armé la lógica, hice pruebas locales, ajusté el flujo                      |
| **Avance**  | Algo que ya corre en el entorno del equipo (DEV / QA / PRD) y funciona como se esperaba | Código sin subir, pruebas a medias, cosas solo en local       | Endpoint responde OK en QA, validación pasa en DEV, bug ya no ocurre en PRD          |

---
**Avance** = Algo que ya funciona en un entorno del equipo y **se puede probar**.  
**Trabajo** = Todo lo que pasa **antes** de que eso ocurra.

---

## ✔️ Condiciones Mínimas para que Haya AVANCE

Para que algo cuente como **avance**, deben cumplirse **todas** estas condiciones:

- Está **deployado** en alguno de los entornos del equipo: `DEV`, `QA` o `PRD`.
- Se puede **probar con un caso real**  
  (input real → output correcto).
- El sistema **cambió de estado**:
  - hace algo nuevo, o
  - dejó de fallar donde antes fallaba.

> Si **falta una sola condición** → hubo **trabajo**, no hubo **avance**.

---

## 🛑 No es Avance
- Está codeado pero **no subido**.
- **Compila**, pero **no fue probado**.
- “**Anda en mi máquina**”.
---

## ✅ Sí es Avance
- En **QA pasó correctamente**.
- En **PRD el error ya no ocurre**.
- La **funcionalidad aparece operativa** para el usuario o el sistema.

---

## 📢 Regla del Daily: 
> **Si no lo puedo probar fuera de tu máquina, no es avance.**




---



