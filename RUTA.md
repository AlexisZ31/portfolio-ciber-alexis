# Mapa operativo — RUTA AI SECURITY & SAFETY v3.3

Snapshot de estructura para el repo. La página de Notion es la fuente de verdad (checklists, URLs y horas).

**Versión:** 3.3 — septiembre 2026.  
**Núcleo:** N1.0 + N1 + N2 + N3 + N4 + capstone = 690–830 h / 24 meses.  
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

## Enlaces canónicos 2026

- OWASP GenAI LLM Top 10 2026: https://genai.owasp.org/resource/owasp-genai-llm-top-10-2026/
- Markdown: https://github.com/GenAI-Security-Project/GenAI-LLM-Top10
- OWASP Top 10 for Agentic Applications 2026: https://genai.owasp.org/resource/owasp-top-10-for-agentic-applications-for-2026/
- Agent Control Standard (ACS v0.1, emergente): https://genai.owasp.org/resource/agent-control-standard-acs/
- OWASP GenAI Red Teaming Guide: https://genai.owasp.org/resource/genai-red-teaming-guide/
- OWASP GenAI Incident Response Guide 1.0: https://genai.owasp.org/resource/genai-incident-response-guide-1-0/
- MITRE ATLAS: https://atlas.mitre.org
- NIST AI RMF 1.0: https://doi.org/10.6028/NIST.AI.100-1
- NIST AI 600-1 (perfil GenAI): https://doi.org/10.6028/NIST.AI.600-1
- NIST AI 100-2 (taxonomía AML): https://doi.org/10.6028/NIST.AI.100-2e2025
- ISO/IEC 42001:2023: https://www.iso.org/standard/81230.html
- EU AI Act (Reg. 2024/1689): https://eur-lex.europa.eu/eli/reg/2024/1689/2026-07-27/eng

## N1 — Fundamentos (meses 1–5)

### N1.0 Sistemas y lenguajes (paralelo)

Linux (Journey, TLCL, THM, Bandit 0–20, systemd/nftables/UFW) · Windows Fundamentals + PowerShell + Sysinternals + logging · C (CS50x / Beej) · C++ (LearnCpp 1–17) · Python oficial / CS50P.

**Lab ancla:** VM Ubuntu con usuario sin sudo, unidad systemd de Ollama, `journalctl -u ollama -xe`, firewall host-only, `ss -tulpn` verificando que Ollama no escucha fuera de la interfaz aislada.

### N1.1 IA / ML

Álgebra visual · redes neuronales · Google ML Crash Course · fast.ai · Hugging Face NLP · embeddings · PEFT.

### N1.2 Ciber base para IA

PortSwigger (SQLi, XSS, access control) · Wireshark/TLS · Bandit · Pro Git.

## N2 — LLM apps + OWASP 2026 + Agentic + sandbox (meses 6–11)

Aplicaciones LLM, Top 10 GenAI 2026, Top 10 Agentic 2026, guardrails, aislamiento con gVisor/Firecracker. Labs en Ollama local + plataformas autorizadas (Gandalf, Crucible, Prompt Airlines).

## N3 — AI Red Team / safety / MLSecOps (meses 12–17)

Orden de Notion: **N3-A** AI Red Team → **N3-B** supply chain / datos → **N3-C** inferencia → **N3-D** (safety / MLSecOps restante).

Herramientas: garak, PyRIT, Promptfoo, ART, Cleanlab, model-signing, vLLM/Triton (superficie documentada; explotar solo en lab propio).

## N4 — AML + normas + privacidad (meses 18–21)

ART · NIST AI 100-2 · AI RMF / 600-1 · ISO 42001 · EU AI Act · Diffprivlib / Opacus.

## Capstone (meses 22–24)

Un sistema LLM/agente propio, con amenaza modelada, tests de red team, mitigaciones, BOM y writeup ejecutivo + técnico.

## N7 — Extensión (no es núcleo)

MCP (superficie y políticas), forense de agentes, CycloneDX AI/ML-BOM / AgentRiskBOM. ACS y BOM agentic se etiquetan por **madurez** (emergente).

## Qué no va en este repo

- Pesos de modelos (`.gguf`, `.safetensors`, `.pt`).
- Capturas de red, volcados, samples de malware.
- Secretos, tokens, `.env`, claves API.
- Prompts o payloads que sirvan como receta ofensiva contra terceros.
