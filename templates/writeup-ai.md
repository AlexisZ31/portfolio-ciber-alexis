# [Nombre del lab]

**Bloque:** N1 / N2 / N3 / N4 / N7 / Capstone
**Plataforma:** Ollama local / Lakera Agent Breaker / Crucible / Prompt Airlines / PortSwigger / otra autorizada
**Fecha:** YYYY-MM-DD
**Modelo / stack:** (ej. llama3.1:8b + Ollama + llm-guard)
**RoE:** infra propia / plataforma autorizada

## Gate de evidencia

- [ ] Explicar
- [ ] Reproducir
- [ ] Detectar
- [ ] Mitigar
- [ ] Retestear

## Mapeo

- OWASP GenAI LLM Top 10 2026:
- OWASP Agentic Top 10 2026:
- MITRE ATLAS:
- NIST AI RMF (si aplica):

## Resumen

Máximo 3 líneas: hipótesis, resultado, mitigación que funcionó o falló.

## Mecanismo

Qué se ataca o se evalúa y por qué funciona (sin receta contra terceros).

## Reproducción (lab aislado)

- Entorno (VM, red, modelo, versiones).
- Pasos.
- Evidencia (logs, métricas, capturas sanitizadas).

## Detección

Señal observada: log, guardrail, tasa de jailbreak, firma, anomalia de datos.

## Mitigación

Control aplicado (filtro, policy, sandbox, RBAC de tools, signing, DP, etc.).

## Retest

El mismo ataque o prueba después del control. Qué cambió.

## Riesgo residual y límites

Qué no cubre el control. Madurez del estándar si es emergente (ACS, BOM agentic).

## Lecciones

2–3 puntos técnicos.

## Referencias

Enlaces canónicos (OWASP, ATLAS, NIST, docs de la tool).
