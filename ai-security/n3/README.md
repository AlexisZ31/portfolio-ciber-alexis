# N3 — Red team, eval, safety operacional, MLSecOps, inferencia, cloud, detección

**Tiempo:** 220–255 h · Meses 15–21.

Sub-gates: N3-0 protocolo de eval → N3-A red team → N3-B supply chain / datos → N3-C inferencia y cloud → N3-D IR → N3-F detección.

Safety aquí no es alignment research: es qué rechaza el modelo, qué regresión introduce un parche y qué capacidad no se afirma porque no se midió.

## N3.0 Protocolo de evaluación (obligatorio antes de benches)

- [ ] Página de método: pregunta, población de prompts, juez y su fallo conocido, línea base, éxito, contaminación y qué **no** afirma el número. Aplicada a 15 prompts propios contra Ollama.
- [ ] Tres mediciones separadas: rechazo (ASR), regresión de tarea y capacidad.
- [ ] Incertidumbre: número de intentos + intervalo de confianza (Wilson 95 %).

## N3-A Red team y evaluación

- [ ] JailbreakBench — 15 prompts pasados por el protocolo
- [ ] HarmBench — subset contra Ollama (línea base, no estado del arte)
- [ ] AdvBench — 20 behaviors contra Ollama
- [ ] StrongREJECT — comparar con juez manual en 20 respuestas
- [ ] DecodingTrust — un facet contra Ollama
- [ ] TrustLLM — toolkit en modelo local
- [ ] lm-evaluation-harness — 3 tasks de safety
- [ ] Evaluación de agentes: Inspect + AgentDojo — utilidad y ASR antes/después de una defensa
- [ ] PyRIT (`microsoft/PyRIT`) — Crescendo contra Ollama, log + scorer
- [ ] garak — perfil amplio vs profundo
- [ ] ATLAS aplicado — 5 técnicas (con ID) con ataque, mitigación y detección
- [ ] OWASP GenAI Red Teaming Guide — 4 áreas aplicadas al bot
- [ ] OWASP GenAI Red Teaming Manual 1.0 — RoE y plan de pruebas del Proyecto N3
- [ ] Práctica: AI Red Teaming Playground Labs / FinBot CTF / GenAI Red Team Lab — 5 retos con su defensa

## N3-B Supply chain y datos

- [ ] model-signing (Sigstore) — firmar y verificar un modelo local
- [ ] AIBOM (CycloneDX / OWASP generator) de un modelo HF
- [ ] SSDF 800-218A + SBOM for AI (CISA + G7) — mapear el pipeline a PO/PS/PW
- [ ] NeMo Guardrails en producción — rails + fact-checking
- [ ] N3.b Data Provenance + Cleanlab — inyectar 5 % de muestras envenenadas, auditar y medir ASR/accuracy antes y después

## N3-C Inferencia y cloud

- [ ] N3.c Proxy nginx delante de vLLM o Triton: mTLS, rate limit por cliente, límite de entrada; bloquear `/invocations`, `/pooling`, `/classify`, `/score`, `/rerank` (sin auth en vLLM). Solo red host-only.
- [ ] N3.d Cloud AI: tabla de cinco controles (identidad, red privada, registro de prompts, retención, cifrado) para Bedrock, Azure Foundry o Google
- [ ] N3.e Destilación (AA26-251A) — solo entre modelos propios; mapear a ATLAS y LLM04/LLM06

## N3-D Respuesta a incidentes

- [ ] OWASP GenAI IR Guide — tabletop de prompt injection + fuga

## N3-F Detección y observabilidad (15–20 h)

- [ ] OpenTelemetry GenAI — instrumentar el agente de N2 (sin secretos ni PII en las trazas)
- [ ] OWASP Logging Cheat Sheet — esquema de eventos y retención
- [ ] Sigma — 3 reglas (tool call tras contenido externo, secreto en la salida, pico de tokens) con verdaderos y falsos positivos, enlazadas al playbook de IR

## Proyecto N3

Un eje fuerte: (A) red team, (B) AIBOM + signing + Cleanlab, (C) hardening de inferencia, (D) playbook IR, (E) ficha cloud, (F) detección. De punta a punta (ataque → parche → retest) y un párrafo de los demás. Writeup en esta carpeta.

**Criterio de listo:** otra persona ejecuta tu repo y obtiene un resultado compatible con tu intervalo de confianza.
