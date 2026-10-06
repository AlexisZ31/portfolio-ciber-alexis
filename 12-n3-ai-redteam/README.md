# N3 — AI Red Team, safety, MLSecOps, datos e inferencia

**Tiempo:** 160–180 h · Meses 12–17.

Orden de Notion:

1. **N3.0** Protocolo de evaluación (obligatorio antes de benches)
2. **N3-A** AI Red Team
3. **N3-B** supply chain / datos
4. **N3-C** inferencia
5. **N3-D** safety / MLSecOps restante

## N3.0 — Protocolo de evaluación

Antes de cualquier bench (JailbreakBench, HarmBench, DecodingTrust, TrustLLM):

- [ ] Definir tarea y métrica (ASR, tasa de falso positivo, regresión).
- [ ] Línea base sin control.
- [ ] Control de contaminación del dataset de eval.
- [ ] Acuerdo entre jueces (si hay LLM-as-judge).
- [ ] Comparar dos controles sobre el mismo hallazgo.
- [ ] Writeup con el protocolo como anexo.

Sin esta página, el bench no cuenta como evidencia.

## Pendiente (esqueleto)

### N3-A Red team

- [ ] garak contra modelo local — informe + falsos positivos
- [ ] PyRIT — campaña mínima documentada
- [ ] Promptfoo red team — baseline vs post-mitigación
- [ ] Mapear hallazgos a ATLAS + OWASP GenAI Red Teaming Guide

### N3-B Datos / supply chain

- [ ] Cleanlab — etiquetas ruidosas / anomalías en un dataset propio
- [ ] Data Provenance — nota de procedencia de un corpus
- [ ] model-signing (Sigstore) — firmar y verificar un artefacto de modelo local
- [ ] Destilación/extracción (AA26-251A) — lab contra modelo local propio

### N3-C Inferencia

- [ ] vLLM — leer `security` docs y documentar superficie (sin explotar terceros)
- [ ] Triton — misma disciplina: superficie, no explotación fuera de lab
- [ ] Cloud AI: superficie de control plane documentada

### N3-D Safety / MLSecOps

- [ ] Pipeline mínimo: test → gate → registro de incidente (OWASP GenAI IR Guide)
