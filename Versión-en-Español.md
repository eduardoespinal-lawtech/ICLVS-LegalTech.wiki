# 🧠 Sistema Inteligente de Verificación Legal Contextual (ICLVS)
### Prototipo Demostrativo Interactivo — Marco de Cumplimiento Regulatorio Asistido por IA

El **Intelligent Contextual Legal Verification System (ICLVS)** es un marco tecnológico-jurídico diseñado para automatizar la verificación, adaptación y trazabilidad de cláusulas legales entre diferentes jurisdicciones mediante el uso de inteligencia artificial.

Este repositorio incluye:
- Un **prototipo web demostrativo** (`pilot.html`) que muestra la verificación de cláusulas y la generación de trazas de auditoría.  
- Un **núcleo lógico en Python** (`iclvs_core.py`) que ejecuta el razonamiento normativo y la puntuación de cumplimiento.  
- Un **conjunto normativo de datos** (`normative_rules.json`) que define las reglas por jurisdicción.  
- Un **modelo de trazabilidad** que genera registros hash SHA-256 como evidencia verificable.

> ⚖️ Desarrollado como marco demostrativo para el *Cumplimiento Regulatorio y Transparencia Legal Basado en IA*, idóneo como evidencia funcional ante solicitudes bajo la categoría **EB-2 NIW (Exención por Interés Nacional)**.

---

## 1️⃣ Visión General del Proyecto

El proyecto *ICLVS* busca armonizar la verificación documental jurídica con la lógica computacional y la trazabilidad digital.

### Objetivos
- Automatizar la detección de inconsistencias jurisdiccionales.  
- Fortalecer la adaptación normativa y la coherencia contractual.  
- Proveer un sistema trazable y verificable para la gobernanza legal y la ética algorítmica.

### Metodología
1. **Ingesta:** Procesamiento del texto legal y sus metadatos.  
2. **Razonamiento:** Aplicación de reglas normativas basadas en IA contextual.  
3. **Adaptación:** Reescritura conforme al marco jurídico aplicable.  
4. **Trazabilidad:** Generación de registros de auditoría con firma digital hash.

> ICLVS conecta el análisis jurídico con la transparencia algorítmica y el cumplimiento regulatorio inteligente.

---

## 2️⃣ Arquitectura del Sistema

La arquitectura del ICLVS se estructura en cuatro capas funcionales:

| Capa | Función | Descripción |
|------|----------|-------------|
| **Ingesta** | Entrada documental | Analiza y clasifica el texto legal. |
| **Razonamiento** | Núcleo IA contextual | Evalúa cláusulas conforme a reglas jurisdiccionales. |
| **Adaptación** | Alineación normativa | Sugiere redacciones conformes a marcos legales. |
| **Trazabilidad** | Registro probatorio | Genera hash y trazas verificables con sello temporal. |

![Arquitectura del Sistema](https://tuusuario.github.io/ICLVS-LegalTech/assets/architecture.svg)

---

## 3️⃣ Prototipo Demostrativo

El **prototipo interactivo** (`pilot.html`) ofrece una simulación visual del flujo lógico de ICLVS.

### Funcionalidades Principales
- Análisis de cláusulas con puntuación de cumplimiento (0–100).  
- Aplicación de reglas por jurisdicción (Florida, Nueva York, California).  
- Generación automática de trazas SHA-256.  
- Exportación de registros JSON de auditoría.

> El prototipo opera localmente en el navegador y demuestra la factibilidad técnica del sistema con fines académicos y probatorios.

---

## 4️⃣ Conjunto Normativo (Dataset)

El archivo `normative_rules.json` define los parámetros normativos y las estructuras de cumplimiento por jurisdicción.

### Estructura del Conjunto de Datos
- **jurisdictions:** lista de jurisdicciones con sus reglas específicas.  
- **clause_types:** categorías de cláusulas (ley aplicable, competencia, resolución, etc.).  
- **weights:** ponderaciones para términos requeridos o a evitar.  
- **templates:** modelos textuales sugeridos para adecuación legal.

### Ejemplo
```json
{
  "name": "Florida",
  "clause_types": {
    "governing_law": {
      "must_keywords": ["Florida", "Estatutos de Florida"],
      "template": "Este contrato se regirá por las leyes del Estado de Florida."
    }
  }
}