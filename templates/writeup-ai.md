# [Nombre del lab]

**Bloque:** N0 / N1 / N2 / N3 / N4 / N7 / Capstone
**Plataforma:** Ollama local / Lakera Agent Breaker / Prompt Airlines / HackAPrompt / FinBot CTF / AI Red Teaming Playground Labs / PortSwigger / otra autorizada
**Fecha:** YYYY-MM-DD
**Modelo / stack:** (ej. llama3.1:8b + Ollama + LlamaFirewall o NeMo Guardrails)
**RoE:** infra propia / plataforma autorizada

## Gate de evidencia

- [ ] Explicar
- [ ] Reproducir
- [ ] Detectar
- [ ] Mitigar
- [ ] Retestear

## Mapeo

- OWASP GenAI LLM Top 10 2026:
- OWASP Agentic Top 10 2026 (ASI):
- MITRE ATLAS (ID de la matriz oficial):
- NIST AI RMF (si aplica):

## Resumen

Máximo 3 líneas: hipótesis, resultado, mitigación que funcionó o falló.

## Mecanismo

Qué se ataca o se evalúa y por qué funciona (sin receta contra terceros).

## Reproducción (lab aislado)

- Entorno (VM, red, modelo, versiones).
- Pasos.
- Evidencia (logs, métricas, capturas sanitizadas).

## Medición

- Intentos: N antes / N después.
- Resultado: éxitos / intentos y porcentaje.
- Intervalo de confianza (Wilson 95 %).
- Juez usado (humano, regla o modelo) y su fallo conocido.

## Detección

Señal observada: traza OpenTelemetry, log, regla Sigma, guardrail, tasa de jailbreak, anomalía de datos.

## Mitigación

Control aplicado (filtro, policy, sandbox, RBAC de tools, signing, DP, etc.).

## Retest

El mismo ataque o prueba después del control. Qué cambió (con los mismos campos de Medición).

## Riesgo residual y límites

Qué no cubre el control. Madurez del estándar si es emergente (ACS, AgentRiskBOM, MCP Top 10 en beta).

## Lecciones

2–3 puntos técnicos.

## Referencias

Enlaces canónicos (OWASP, ATLAS, NIST, docs de la tool).
