# N2 — LLM apps + OWASP 2026 + Agentic + sandbox

**Tiempo:** 170–190 h · Meses 6–11.

## Alcance

Aplicaciones con LLM, Top 10 GenAI 2026, Top 10 Agentic 2026, guardrails y aislamiento (gVisor `runsc`, Firecracker).

## Pendiente (esqueleto)

- [ ] App LLM local (Ollama) con un único endpoint y logging
- [ ] Recorrer OWASP GenAI LLM Top 10 2026 — un writeup por ítem crítico (empezar por inyección)
- [ ] Recorrer OWASP Top 10 Agentic 2026 — al menos tool-abuse y exceso de permisos
- [ ] Guardrail: llm-guard **o** NeMo Guardrails sobre la misma app
- [ ] Promptfoo o equivalente — suite de tests de red team básica
- [ ] Sandbox: documentar por qué un tool de código corre en gVisor/Firecracker y no en el host
- [ ] Labs autorizados: Gandalf / Crucible / Prompt Airlines (con writeup + gate)

## Restricción

Nunca apuntar probes a APIs comerciales sin RoE.
