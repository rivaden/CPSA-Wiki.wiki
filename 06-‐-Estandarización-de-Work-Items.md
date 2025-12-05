# 🧩 Script — Nomenclatura y Patrones de Estandarización de Work Items

---

## 1) Propósito del Estándar

Este estándar define **cómo nombramos y estructuramos las Cards** (Iniciativas, Features, Tasks y Subtasks) para garantizar:

- Trazabilidad extremo a extremo.
- Separación clara entre nivel jerárquico y tipo de trabajo.
- Lectura limpia en tableros, queries y reportes.
- Control real de ejecución.
- Medición consistente de prioridad y esfuerzo.

> Toda Card que **no respete este estándar** se considera **fuera de norma**.

---

## 2) Niveles Jerárquicos Oficiales

Solo existen **TRES niveles oficiales**:

- **ITV** = Iniciativa estratégica  
- **FTR** = Feature funcional  
- **TKS** = Task técnica (unidad real de ejecución)

La **Subtask** es un nivel técnico auxiliar **dependiente de una TKS**.

---

## 3) Prefijos de Tipo de Trabajo (No Definen Nivel)

Estos prefijos **solo indican tipo de trabajo**:

- **BUG** = Incidente / error  
- **DOC** = Documentación, manuales, instructivos  
- **RFC** = Refactor técnico  
- **MEJ** = Mejora evolutiva / funcional  

Estos prefijos pueden usarse en títulos de **TKS o Subtasks**, pero **NO crean jerarquía**.

---

## 4) Jerarquía Oficial de Trabajo

<img width="376" height="81" alt="image" src="https://github.com/user-attachments/assets/f091f8f4-b1cb-4ab3-9d9b-2b4880b124de" />


### Principios
- Toda ejecución real **pasa por una TKS**.
- BUG, DOC, RFC y MEJ **viven como Subtasks** si dependen de una Feature activa.
- La Feature se gestiona por **una TKS responsable + sus Subtasks**.
- No se permite que BUG/DOC/RFC/MEJ compitan como Tasks **sin justificación técnica**.

---

## 5) Convención Oficial de Nombres

### Formato obligatorio del título
<img width="245" height="24" alt="image" src="https://github.com/user-attachments/assets/7685103b-0451-4cdf-8b09-f3f472de4b3e" />


### Ejemplos válidos
- `[ITV] - Automatizar circuito contable`
- `[FTR] - Generar asientos contables automáticos`
- `[TKS] - Implementar alta de operaciones`
- `[BUG] - Corregir validación de moneda`
- `[RFC] - Separar capa de validaciones`
- `[DOC] - Manual de uso para Tesorería`
- `[MEJ] - Validar duplicados antes de grabar`

### Prohibiciones
- No usar títulos genéricos.
- No repetir el tipo en el texto.
- No usar más de un prefijo.
- No escribir todo en mayúsculas.

---

## 6) Uso Correcto de Subtasks Técnicas

### Regla Base
Todo lo que **no entrega valor autónomo al negocio** es **Subtask**.

### Por defecto
- BUG → Subtask  
- DOC → Subtask  
- RFC → Subtask  
- MEJ → Subtask  

### Excepciones (pueden ser TKS independientes)
- **BUG:** Incidente real en PRD.  
- **DOC:** Documentación transversal del sistema.  
- **RFC:** Refactor estructural que afecta múltiples módulos.  
- **MEJ:** Mejora estratégica que debe tratarse como Feature.

---

## 7) Ejemplo Completo Normalizado

<img width="264" height="153" alt="image" src="https://github.com/user-attachments/assets/1ab2abce-9ce0-443e-a888-f5df24690bee" />


---

## 8) Reglas Operativas para el Equipo

1. Toda Feature del Sprint debe tener **al menos una TKS principal**.
2. Todo BUG/DOC/RFC/MEJ asociado a una Feature debe colgar como **Subtask de una TKS**.
3. Solo se crean como **TKS** cuando **no dependen de ninguna Feature activa**.
4. Las **horas, la prioridad y el avance** se consolidan en la **TKS principal**.
5. Una Feature solo se cierra cuando:
   - La TKS está cerrada.
   - Todas sus Subtasks están cerradas.

---

## 9) Impacto en Gestión y Reporting

Este modelo garantiza:

- Burndown limpio.
- Medición real de esfuerzo por Feature.
- Trazabilidad clara entre negocio y ejecución.
- Queries simples por prefijo.
- Eliminación de Tasks sueltas sin dueño.

---
## 10) Contenido Obligatorio de un Work Item

Todo Work Item debe estar definido con los siguientes **5 campos obligatorios**.  
Si falta alguno, **no es planificable ni cerrable**.

---

### Contexto
Marco breve de origen del requerimiento. Indica **de qué proyecto/Feature surge y por qué existe**.  
Máximo 2–3 líneas.

---

### Qué
**Entregable o cambio técnico concreto y observable.**  
Define exactamente **qué se va a producir o modificar**.

---

### Cómo
**Estrategia técnica resumida en pasos.**  
Describe la lógica de ejecución sin microdetalle. Permite detectar dependencias o Sub-Tasks.

---

### Para qué
**Impacto funcional u operativo.**  
Indica qué habilita, mejora o desbloquea dentro de la Feature/Iniciativa.

---

### Resultado esperado
**Condición objetiva de cierre.**  
Define cómo se valida que el trabajo está terminado (archivo, aprobación, evidencia, entorno).

---

## Template estándar (copiar y pegar)

<table width="100%">
<tr>
<td style="background:#0d1117; border:1px solid #30363d; border-radius:8px; padding:18px;">

<h3 style="margin-top:0; color:#58a6ff;">🧩 Contexto</h3>
<p style="color:#c9d1d9;"><i>Origen y necesidad del Work Item</i></p>

<hr style="border:0; border-top:1px solid #30363d;">

<h3 style="color:#7ee787;">🎯 Qué</h3>
<p style="color:#c9d1d9;"><i>Entregable o cambio técnico observable</i></p>

<hr style="border:0; border-top:1px solid #30363d;">

<h3 style="color:#f2cc60;">⚙️ Cómo</h3>
<p style="color:#c9d1d9;"><i>Estrategia técnica resumida</i></p>

<hr style="border:0; border-top:1px solid #30363d;">

<h3 style="color:#ffa657;">📈 Para qué</h3>
<p style="color:#c9d1d9;"><i>Impacto funcional u operativo</i></p>

<hr style="border:0; border-top:1px solid #30363d;">

<h3 style="color:#ff7b72;">✅ Resultado esperado</h3>
<p style="color:#c9d1d9;"><i>Condición objetiva de cierre</i></p>

</td>
</tr>
</table>




