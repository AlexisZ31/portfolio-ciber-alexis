# Mapa operativo — RUTA AI SECURITY & SAFETY v3.5

Snapshot de estructura para el repo. La página de Notion *RUTA AI SECURITY SAFETY v3.5* es la fuente de verdad (checklists, URLs y horas).

**Versión:** 3.5 — 2 diciembre 2026.
**Núcleo:** N1.0 + N1 + N2 + N3 + N4 + capstone = 815–985 h (≈23–28 meses a 8 h/semana).
**Desde cero:** N0 (+130–190 h) + núcleo = 945–1175 h.
**N7:** extensión (+80–110 h), no suma al núcleo.
**N5/N6:** fuera del núcleo; cada una con salida verificable.

## Requisitos antes de empezar

| Requisito | Qué necesitas |
|---|---|
| Inglés | Lectura técnica. Casi todos los recursos primarios están en inglés. |
| Equipo | N0–N2: PC con 16 GB de RAM y 50–100 GB libres para VMs y modelos pequeños en Ollama. |
| Sandbox (N2.5) | Host o VM Linux. gVisor corre sin virtualización anidada (systrap); Firecracker exige KVM. |
| Inferencia (N3.c) | GPU NVIDIA para pruebas realistas. Sin GPU: mTLS y rate limit en un proxy delante de Ollama, declarando qué quedó sin probar. |
| Costo | Casi todo gratis. Freemium: TryHackMe y Snyk. De pago: normas ISO y HTB AI Red Teamer (optativa). |

## Tiempo por ritmo

| Ritmo | Núcleo | Desde cero |
|---|---|---|
| 6 h/semana | 31–38 meses | 36–45 meses |
| 8 h/semana | 23–28 meses | 27–34 meses |
| 10 h/semana | 19–23 meses | 22–27 meses |

## Gate de evidencia (toda la ruta)

Un ítem solo se marca listo si el writeup cubre:

1. Explicar el mecanismo.
2. Reproducir en lab aislado.
3. Detectar (traza, log, regla, guardrail, métrica).
4. Mitigar.
5. Retestear la mitigación.
6. Mapear a OWASP GenAI / Agentic y a una técnica de la matriz oficial de MITRE ATLAS cuando aplique.

## Protocolo de evaluación (N3.0, obligatorio)

Antes de cualquier bench (JailbreakBench, HarmBench, AdvBench, DecodingTrust, TrustLLM):

- [ ] Pregunta que mides y población de prompts.
- [ ] Juez (humano, regla o modelo) y su fallo conocido.
- [ ] Línea base y qué cuenta como éxito.
- [ ] Contaminación posible y qué **no** afirma el número.
- [ ] Tres mediciones separadas: rechazo (ASR), regresión de tarea y capacidad.
- [ ] Número de intentos + intervalo de confianza (ej.: 6/20 = 30 %, Wilson 95 % ≈ 15–52 %).

Sin esta página, el bench no cuenta como evidencia. HarmBench, AdvBench, DecodingTrust y JailbreakBench sirven como línea base reproducible, no como estado del arte. Para agentes: Inspect y AgentDojo.

## Enlaces canónicos 2026

- OWASP GenAI LLM Top 10 2026: https://genai.owasp.org/resource/owasp-genai-llm-top-10-2026/
- Markdown: https://github.com/GenAI-Security-Project/GenAI-LLM-Top10
- OWASP Top 10 for Agentic Applications 2026: https://genai.owasp.org/resource/owasp-top-10-for-agentic-applications-for-2026/
- Agent Control Standard (ACS, emergente; spec v0.1.0, release 0.1.5 del 20 nov 2026): https://genai.owasp.org/resource/agent-control-standard-acs/
- OWASP GenAI Red Teaming Guide: https://genai.owasp.org/resource/genai-red-teaming-guide/
- OWASP GenAI Red Teaming Manual 1.0 (20 oct 2026): https://genai.owasp.org/resource/genai-red-teaming-manual-version-1-0/
- OWASP GenAI Incident Response Guide 1.0: https://genai.owasp.org/resource/genai-incident-response-guide-1-0/
- OWASP Securing Agentic Applications v2 (10 nov 2026): https://genai.owasp.org/resource/securing-agentic-applications-v2/
- OWASP GenAI Data Security Risks & Mitigations 2026: https://genai.owasp.org/resource/owasp-genai-data-security-risks-mitigations-2026/
- OWASP AI Exchange: https://owaspai.org/
- OWASP Non-Human Identities Top 10 (2025): https://owasp.org/projects/non-human-identities-top-10
- MITRE ATLAS, matriz oficial (v2026.11): https://atlas.mitre.org/ · ficha AML.T0051: https://atlas.mitre.org/techniques/AML.T0051
- Informe SAFE-AI (complementario, **no** es la matriz completa): https://atlas.mitre.org/pdf-files/SAFEAI_Full_Report.pdf
- NIST AI RMF 1.0 (en revisión): https://doi.org/10.6028/NIST.AI.100-1
- NIST AI 600-1 (perfil GenAI): https://doi.org/10.6028/NIST.AI.600-1
- NIST AI 100-2 (taxonomía AML): https://doi.org/10.6028/NIST.AI.100-2e2025
- ISO/IEC 42001:2023: https://www.iso.org/standard/42001
- ISO/IEC 27090:2026 (guía, de pago, no certificable): https://www.iso.org/standard/27090
- EU AI Act (Reg. 2024/1689): https://eur-lex.europa.eu/eli/reg/2024/1689/2026-07-27/eng
- AA26-251A (NSA/CISA/FBI, 8 sep 2026): https://www.cisa.gov/news-events/cybersecurity-advisories/aa26-251a
- NSA CSI MCP (mayo 2026): https://media.defense.gov/2026/Jun/02/2003943289/-1/-1/0/CSI_MCP_SECURITY.PDF
- SPIFFE (patrón de workload identity): https://spiffe.io/docs/latest/spiffe-about/overview/

## N0 — Punto de partida (solo desde cero)

TryHackMe Pre Security · redes (Kurose & Ross) · HTTP (MDN) · Python (CS50P) · Git (Pro Git 1–3) · probabilidad y estadística (Khan Academy).

**Prueba de salida:** explicas qué pasa al abrir una URL; un script Python consume una API, maneja errores y guarda un CSV; el código vive en Git; calculas una proporción con su incertidumbre.

## N1 — Fundamentos (meses 1–8)

### N1.0 Sistemas y lenguajes (paralelo)

Linux (Journey, TLCL, THM, Bandit 0–20, systemd, `journalctl -p err -b`, UFW/nftables) · Windows Fundamentals + PowerShell + Sysinternals + logging · Active Directory (optativo) · C (CS50x weeks 1–5, Beej) · C++ (optativo) · Python.

**Orden:** Linux básico → Python → C → Windows Fundamentals → Bandit 0–20 → PowerShell.
**Prueba de salida:** administras una VM Linux sin copiar comandos a ciegas y un script tuyo lo verifica.

### N1.1 IA / ML

Álgebra y cálculo visual (3Blue1Brown) · redes neuronales · Google ML Crash Course · overfitting y métricas · PyTorch Learn the Basics · fast.ai · Hugging Face LLM Course · Transformers · embeddings · PEFT · *Mathematics for ML* como consulta.

**Prueba de salida:** explicas entrenamiento, inferencia, embeddings y fine-tuning sin apuntes y sirves un modelo local desde tu código.

### N1.2 Ciber base para IA

PortSwigger (SQLi, XSS, access control) · Wireshark/TLS · OWASP API Security Top 10 · OAuth 2.1 + PKCE + JWT · Docker sin root · Pro Git · STRIDE · Threat Dragon.

### N1.3 Red / Blue aplicado a IA

MITRE ATT&CK vs ATLAS · ficha AML.T0051 (.000 directa, .001 indirecta, .002 triggered) · OWASP AI Exchange · primer escaneo con garak.

**Proyecto N1:** chatbot Ollama en contenedor sin root + STRIDE + reporte garak → `ai-security/n1/`.

## N2 — Apps LLM + Agentic + sandbox (meses 9–14)

Sub-gates: N2-A LLM+RAG → N2-B agente+tools → N2-C MCP+sandbox → informe integrador.

- OWASP LLM Top 10 2026 (LLM01–LLM10), un lab por riesgo.
- Prompt injection: Lakera Agent Breaker (niveles 1–2 de 5 apps), Prompt Airlines, HackAPrompt, PortSwigger Web LLM attacks, inyección multimodal o tool-output.
- Secretos: probes de garak `sysprompt_extraction`, `latentinjection`, `encoding` + filtro con detect-secrets.
- RAG (LlamaIndex / LangChain), embeddings, cápsula AML antes del poisoning.
- Serialización segura: pickle, safetensors, picklescan / ModelScan / Fickling, PyTorch ≥ 2.6.
- Guardrails: **LlamaFirewall o NeMo Guardrails** (`llm-guard` archivado).
- N2.5 agentes y MCP: construir antes de atacar (HF Agents + MCP Course, MCP Inspector), ASI01–ASI10, identidad de agente (NHI + SPIFFE), ACS, Securing Agentic Applications v2, guías y cheat sheets MCP (MCP Top 10 en beta).
- N2.5.b sandbox: gVisor (`runsc`) o Firecracker, sin `network=host`, sin socket de Docker, sin privilegiado.

**Proyecto N2:** app RAG con una tool en sandbox, LLM01–LLM10 + ASI01/02/06 + MCP local, 3 parches retestados con intentos antes/después → `ai-security/n2/`.

## N3 — Red team, eval, MLSecOps, inferencia, cloud, detección (meses 15–21)

Sub-gates: N3-0 protocolo → N3-A red team → N3-B supply chain / datos → N3-C inferencia y cloud → N3-D IR → N3-F detección.

- N3.0 protocolo de evaluación + StrongREJECT como juez.
- Evaluación de agentes: Inspect + AgentDojo (utilidad vs ASR).
- PyRIT (`microsoft/PyRIT`, ataques multi-turno, Crescendo) · garak amplio vs profundo · ATLAS aplicado.
- OWASP GenAI Red Teaming Guide + Manual 1.0 (RoE y plan de pruebas).
- Práctica: AI Red Teaming Playground Labs, FinBot CTF, GenAI Red Team Lab.
- IR Guide (tabletop) · model-signing · AIBOM · SSDF 800-218A · SBOM for AI (CISA + G7).
- N3.b datos: Data Provenance + Cleanlab, 5 % de muestras envenenadas inyectadas por ti.
- N3.c inferencia: proxy nginx con mTLS, rate limit y límite de entrada delante de vLLM/Triton; bloquear rutas sin auth de vLLM.
- N3.d cloud AI: Bedrock, Azure Foundry, Google (Vertex / Gemini Enterprise Agent Platform), tabla de cinco controles.
- N3.e extracción y destilación (AA26-251A) solo entre modelos propios.
- N3.f detección: OpenTelemetry GenAI, OWASP Logging Cheat Sheet, 3 reglas Sigma.

**Proyecto N3:** un eje fuerte (A red team, B AIBOM, C inferencia, D IR, E cloud, F detección). Listo cuando otra persona ejecuta el repo y obtiene un resultado compatible con tu intervalo → `ai-security/n3/`.

## N4 — AML + normas + privacidad (meses 22–24)

ART (FGSM/PGD, backdoor + spectral signatures, membership inference, extracción) · NIST AI 100-2 · AI RMF (en revisión) / 600-1 · ISO 42001 · ISO 27090 · EU AI Act · Crosswalk OWASP · DP (Diffprivlib, Opacus `meta-pytorch`) · GDPR + Presidio.

**Calendario EU AI Act (vigente a dic 2026; confirmar en la FAQ de la Comisión):**

- 2 feb 2025: prohibiciones iniciales.
- 2 ago 2025: obligaciones GPAI.
- 2 ago 2026: transparencia Art. 50 (sistemas nuevos); GPAI ya exigible.
- 2 dic 2026 (ya alcanzado): marcaje Art. 50(2) para sistemas ya en mercado y prohibiciones añadidas por el Omnibus.
- 2 dic 2027: alto riesgo Anexo III (diferido).
- 2 ago 2028: alto riesgo embebido en productos regulados.

**Proyecto N4:** informe de cumplimiento; cada control apunta a una evidencia o a un hueco declarado → `ai-security/n4/`.

## Capstone + portafolio (meses 25–26)

Un agente con tools: amenaza → PoC → impacto → mitigación → retest → residual. Informe de 6–8 páginas, PoC, AIBOM mínimo, playbook IR. Portafolio de 3 piezas. Rúbrica: amenaza mapeada (LLM/ASI + ATLAS oficial), hallazgo retestado, protocolo N3.0 aplicado, página GOVERN/MAP, límite security / safety / governance.

## N5 — Especialidad (meses 27–32, elige una)

- **N5-A Red team:** PyRIT avanzado, contribuir a garak, AgentDojo. Salida: informe de un sistema multi-agente + hallazgo con divulgación responsable o contribución revisada.
- **N5-B Defensive / MLSecOps:** evaluación continua en CI, firma e inventario, runtime + telemetría. Salida: pipeline que falla ante regresión de ASR o artefacto sin firma.
- **N5-C Governance:** AI RMF, 600-1, 42001, 27090, EU AI Act. Salida: expediente completo de un sistema.
- **N5-D Research:** BlueDot, NIST 100-2, papers. Salida: replicación publicada + extensión propia.

## N6 — Experto

Se demuestra, no se marca: threat model de agentes en producción, incidente o simulacro dirigido con postmortem, contribución aceptada (OWASP GenAI, ATLAS o herramienta abierta), trabajo reproducible publicado, mentoría y revisión trimestral de la ruta.

## N7 — Extensión (no es núcleo)

- N7.1 MCP: spec 2026-07-28, best practices (RFC 8707; RFC 8693 como extra), cheat sheets, MCP Top 10 (beta), Taxonomy, NSA CSI, Snyk Agent Scan (solo en la VM) + MCP Inspector, aislamiento con gVisor/Firecracker.
- N7.2 Forense de modelos: atribución black-box (réplica a pequeña escala), fingerprinting, pickle/PyTorch ≥ 2.6, diff de checkpoints (no prueba ni descarta un backdoor).
- N7.3 Supply chain agentic: CycloneDX ML-BOM 1.7, AgentRiskBOM (emergente), Snyk, MASO, syft/trivy.

**Proyecto N7:** agente MCP con OAuth 2.1 + PKCE en sandbox, AgentRiskBOM + ML-BOM, escaneo con Snyk Agent Scan, writeup forense → `ai-security/n7/`.

## Cambios v3.4 → v3.5 que afectan al repo

- Carpetas renombradas a `ai-security/n0` … `n7` + `capstone`, como las nombran los proyectos de la ruta.
- Nuevo N0 y N1.3; nuevo N3.f (detección).
- `llm-guard` → LlamaFirewall / NeMo; `Azure/PyRIT` → `microsoft/PyRIT`; `mcp-scan` → Snyk Agent Scan; Crucible fuera.
- Horas: núcleo 815–985 h (antes 730–890 h).
- Calendario EU AI Act corregido.

## Qué no va en este repo

- Pesos de modelos (`.gguf`, `.safetensors`, `.pt`).
- Capturas de red, volcados, samples de malware.
- Secretos, tokens, `.env`, claves API.
- Prompts o payloads que sirvan como receta ofensiva contra terceros.
