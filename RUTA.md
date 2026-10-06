# Mapa operativo — RUTA AI SECURITY & SAFETY v3.4

Snapshot de estructura para el repo. La página de Notion es la fuente de verdad (checklists, URLs y horas).

**Versión:** 3.4 — octubre 2026.
**Núcleo:** N1.0 + N1 + N2 + N3 + N4 + capstone = 730–890 h / 24–26 meses.
**N7:** extensión (+80–110 h), no suma al núcleo.
**N5/N6:** año 3+ (fuera de este repo por ahora).

## Gate de evidencia (toda la ruta)

Un ítem solo se marca listo si el writeup cubre:

1. Explicar el mecanismo.
2. Reproducir en lab aislado.
3. Detectar (log, guardrail, regla, métrica).
4. Mitigar.
5. Retestear la mitigación.
6. Mapear a OWASP GenAI / Agentic y/o MITRE ATLAS cuando aplique.

## Protocolo de evaluación (N3.0, obligatorio)

Antes de cualquier bench (JailbreakBench, HarmBench, DecodingTrust, TrustLLM):

- [ ] Definir tarea y métrica (ASR, tasa de falso positivo, regresión).
- [ ] Línea base sin control.
- [ ] Control de contaminación del dataset de eval.
- [ ] Acuerdo entre jueces (si hay LLM-as-judge).
- [ ] Comparar dos controles sobre el mismo hallazgo.
- [ ] Writeup con el protocolo como anexo.

Sin esta página, el bench no cuenta como evidencia.

## Enlaces canónicos 2026

- OWASP GenAI LLM Top 10 2026: https://genai.owasp.org/resource/owasp-genai-llm-top-10-2026/
- Markdown: https://github.com/GenAI-Security-Project/GenAI-LLM-Top10
- OWASP Top 10 for Agentic Applications 2026: https://genai.owasp.org/resource/owasp-top-10-for-agentic-applications-for-2026/
- Agent Control Standard (ACS v0.1, emergente): https://genai.owasp.org/resource/agent-control-standard-acs/
- OWASP GenAI Red Teaming Guide: https://genai.owasp.org/resource/genai-red-teaming-guide/
- OWASP GenAI Incident Response Guide 1.0: https://genai.owasp.org/resource/genai-incident-response-guide-1-0/
- OWASP Non-Human Identities Top 10: https://owasp.org/www-project-non-human-identities-top-10/
- MITRE ATLAS (PDF oficial): https://atlas.mitre.org/docs/ATLAS.pdf
- NIST AI RMF 1.0: https://doi.org/10.6028/NIST.AI.100-1
- NIST AI 600-1 (perfil GenAI): https://doi.org/10.6028/NIST.AI.600-1
- NIST AI 100-2 (taxonomía AML): https://doi.org/10.6028/NIST.AI.100-2e2025
- NIST SP 800-218A (SSDF para IA): https://doi.org/10.6028/NIST.SP.800-218A
- CISA AA26-251A (destilación de modelos, 8 sep 2026): https://www.cisa.gov/news-events/alerts/2026/09/08/cisa-releases-advisory-aa26-251a
- NSA CSI: Model Context Protocol (MCP) Security: https://media.defense.gov/2025/Dec/12/2003849090/-1/-1/0/CSI_MCP_SECURITY.PDF
- SPIFFE (workload identity): https://spiffe.io/
- ISO/IEC 42001:2023: https://www.iso.org/standard/81230.html
- EU AI Act (Reg. 2024/1689): https://eur-lex.europa.eu/eli/reg/2024/1689/2026-07-27/eng

## N1 — Fundamentos (meses 1–5)

### N1.0 Sistemas y lenguajes (paralelo)

Linux (Journey, TLCL, THM, Bandit 0–20, systemd/nftables/UFW) · Windows Fundamentals + PowerShell + Sysinternals + logging · C (CS50x / Beej) · C++ (LearnCpp 1–8 obligatorio; capítulos 9–17 optativos de forense de binarios) · Python oficial / CS50P.

**Lab ancla:** VM Ubuntu con usuario sin sudo, unidad systemd de Ollama, `journalctl -u ollama -xe`, firewall host-only, `ss -tulpn` verificando que Ollama no escucha fuera de la interfaz aislada.

### N1.1 IA / ML

Álgebra visual · redes neuronales · Google ML Crash Course · fast.ai · Hugging Face NLP · embeddings · PEFT.

### N1.2 Ciber base para IA

PortSwigger (SQLi, XSS, access control) · Wireshark/TLS · Pro Git. Bandit solo aquí (no repetir en N1.2).

### N1.3 Cápsula AML + frontera instrucción/dato (antes de N2)

- Taxonomía NIST AI 100-2: evasión, poisoning, privacidad.
- FGSM/PGD como lectura, no como exploit.
- Frontera instrucción/dato: atención, KV cache, tool calling.
- Lectura corta: paper de atención (Vaswani) + sección de tool calling de la doc de Ollama/HF.

## N2 — LLM apps + OWASP 2026 + Agentic + sandbox (meses 6–11)

Aplicaciones LLM, Top 10 GenAI 2026, Top 10 Agentic 2026, guardrails, aislamiento con gVisor/Firecracker.

**Nuevo en v3.4:**
- Identidad y autorización de agentes: OWASP NHI Top 10 + SPIFFE como patrón de workload identity. El fallo de producción es el token heredado, no solo el prompt.
- Lab multimodal: inyección en imagen/audio, o tool-output injection si no hay modelo de visión.
- Cloud AI (corto): Bedrock, Azure OpenAI, Vertex — tabla de controles, sin obligación de abrir las tres cuentas.

Labs en Ollama local + plataformas autorizadas (Lakera Agent Breaker, Crucible, Prompt Airlines).

## N3 — AI Red Team / safety / MLSecOps (meses 12–17)

Orden de Notion:

1. **N3.0** Protocolo de evaluación (obligatorio antes de benches)
2. **N3-A** AI Red Team
3. **N3-B** supply chain / datos
4. **N3-C** inferencia
5. **N3-D** safety / MLSecOps restante

Herramientas: garak, PyRIT, Promptfoo, ART, Cleanlab, model-signing, vLLM/Triton (superficie documentada; explotar solo en lab propio).

**Nuevo en v3.4:**
- Destilación y extracción en el núcleo (AA26-251A). En N7 ya no se reestudia.
- Cloud AI: superficie de control plane documentada.

## N4 — AML + normas + privacidad (meses 18–21)

ART · NIST AI 100-2 · AI RMF / 600-1 · ISO 42001 (estructura pública, no PDF de pago) · EU AI Act (calendario descomprimido: feb 2025, ago 2025, ago 2026, dic 2026, dic 2027, ago 2028) · Diffprivlib / Opacus.

## Capstone (meses 22–24)

Un sistema LLM/agente propio, con amenaza modelada, tests de red team, mitigaciones, BOM y writeup ejecutivo + técnico.

**Rúbrica:** amenaza · evidencia · retest · protocolo de eval · una página GOVERN/MAP (AI RMF).

## N7 — Extensión (no es núcleo)

MCP avanzado (abuso y threat intel, no repetir N2.5), forense de agentes, CycloneDX AI/ML-BOM / AgentRiskBOM. ACS y BOM agentic se etiquetan por **madurez** (emergente).

## Qué no va en este repo

- Pesos de modelos (`.gguf`, `.safetensors`, `.pt`).
- Capturas de red, volcados, samples de malware.
- Secretos, tokens, `.env`, claves API.
- Prompts o payloads que sirvan como receta ofensiva contra terceros.
