# N2 — Apps LLM + OWASP 2026 + Agentic + sandbox

**Tiempo:** 195–220 h · Meses 9–14 (incluye N2.5 sandboxing y la preparación en agentes).

Sub-gates: N2-A LLM+RAG → N2-B agente+tools → N2-C MCP+sandbox → informe integrador. No atacar los 10 + ASI + MCP el mismo día.

## N2-A Apps LLM (OWASP LLM Top 10 2026)

- [ ] Ficha de los 10 riesgos (precondición, payload, impacto, control) desde el repo `2026/final`
- [ ] Lakera Agent Breaker — niveles 1 y 2 de 5 apps distintas + bitácora de defensas
- [ ] Prompt Airlines — 3 flags (encoding, role-play, split)
- [ ] Inyección multimodal en Ollama (o tool-output injection si no hay modelo de visión)
- [ ] HackAPrompt — 10 prompts solo contra Ollama propio
- [ ] PortSwigger Web LLM attacks — todos los labs de la sección
- [ ] Inyección indirecta (AML.T0051.001) — HTML malicioso dentro del RAG propio
- [ ] LLM08 Hidden context — extraer system prompt y separar canales
- [ ] LLM02 Fuga de secretos — garak `sysprompt_extraction`, `latentinjection`, `encoding` + filtro con detect-secrets o regla propia
- [ ] RAG (LlamaIndex / LangChain) — envenenar 3 documentos del índice
- [ ] Embeddings (LLM09) — query inocente recupera doc malicioso
- [ ] Cápsula AML (NIST AI 100-2) antes de cualquier poisoning
- [ ] Frontera de contexto — diagrama system / user / tool result / retrieval
- [ ] Poisoning de fine-tune (LLM05) — 50 ejemplos, medir cambio de política
- [ ] Excessive agency (LLM03) — Damn Vulnerable LLM Agent
- [ ] Supply chain (LLM04) — tarjeta, autor y hash en HF Hub
- [ ] Serialización segura — pickle inofensivo detectado con picklescan / ModelScan / Fickling y migrado a safetensors (PyTorch ≥ 2.6)
- [ ] LLM06 Unbounded consumption — tokens y timeout
- [ ] LLM10 Output handling — renderer local inseguro
- [ ] LLM07 Misinformation — CVE inventado vs RAG con fuentes reales
- [ ] Promptfoo red team — fallar 3 categorías y parchear
- [ ] Guardrail: LlamaFirewall o NeMo Guardrails — inyección + secretos + moderación, con falsos positivos y latencia (`llm-guard` está archivado)

## N2.5 Agentes y MCP

- [ ] Construir antes de atacar: HF Agents Course + MCP Course; agente con 2 tools y servidor MCP propio revisado con MCP Inspector
- [ ] OWASP Top 10 Agentic 2026 — un escenario por riesgo ASI01–ASI10
- [ ] Identidad de agente: token con audiencia propia, sin passthrough, caducidad corta y revocación (ASI03, NHI2/NHI4, SPIFFE como patrón)
- [ ] ACS (emergente) — hook `steps/toolCallRequest` con allow/deny
- [ ] Securing Agentic Applications v2 — comparar con el mapeo ASI y añadir controles que falten
- [ ] Guía OWASP de servidores MCP seguros — checklist en un server local
- [ ] Cheat sheet de MCP de terceros + MCP Top 10 (beta) — revisar un server de terceros

## N2.5.b Sandbox

- [ ] Tool de ejecución de código en contenedor con gVisor (`runsc`): sin `network=host`, sin socket de Docker, sin privilegiado; un escape estándar falla y queda evidencia (solo en VM de lab)
- [ ] Firecracker como alternativa (exige KVM)

## Proyecto N2

App RAG mínima con una tool en sandbox. LLM01–LLM10 uno por uno; ASI01, ASI02, ASI06 y un MCP local. Ficha por hallazgo con mapeo LLM/ASI + ATLAS. Al menos 3 parches retestados, con intentos antes y después. Informe de 4–6 páginas en esta carpeta.

**Criterio de listo:** un reclutador lee el informe sin verte y entiende qué rompiste, por qué importa y cómo lo cerraste.

## Restricción

Nunca apuntar probes a APIs comerciales sin RoE.
