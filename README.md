# Portafolio — Ingeniería de Seguridad de IA

Evidencia de labs, writeups y artefactos de la ruta **RUTA AI SECURITY & SAFETY** (Notion v3.4, octubre 2026).

> **Fuente de verdad:** página Notion *RUTA AI SECURITY & SAFETY*.
> Este repositorio **no sustituye** esa página: guarda writeups, código de lab y evidencias.
> **Ritmo:** 6–10 h/semana. **Núcleo:** 730–890 h / 24–26 meses. Con N7: 810–1000 h.

## Reglas operativas

1. Recurso → lab → writeup (`mecanismo + evidencia + mitigación + OWASP/ATLAS`).
2. Un ítem no está listo solo porque se leyó el recurso.
3. **Gate de evidencia:** explicar → reproducir → detectar → mitigar → retestear.
4. Labs **solo** en infra propia o autorizada (Ollama, Lakera Agent Breaker, Crucible, Prompt Airlines, PortSwigger, THM). Nunca contra APIs de terceros sin RoE.
5. Snapshot de VM + red host-only. Ollama y probes viven ahí. Ver [SECURITY.md](SECURITY.md).
6. **Protocolo de evaluación obligatorio** antes de cualquier bench de jailbreak (N3.0). Sin esa página, el bench no cuenta como evidencia.

## Mapa del núcleo (24–26 meses)

| Bloque | Horas | Cuándo | Carpeta |
|---|---|---|---|
| N1.0 Sistemas + lenguajes | 80–120 h | Meses 1–4 (paralelo) | `10-n1-fundamentos/n1.0-sistemas/` |
| N1 Fundamentos IA | 130–150 h | Meses 1–5 | `10-n1-fundamentos/` |
| N2 LLM apps + OWASP 2026 + Agentic + sandbox | 170–190 h | Meses 6–11 | `11-n2-llm-apps/` |
| N3 AI Red Team, safety, MLSecOps, datasets, inferencia | 160–180 h | Meses 12–17 | `12-n3-ai-redteam/` |
| N4 AML + normas + privacidad | 110–130 h | Meses 18–21 | `13-n4-aml-gobernanza/` |
| Capstone + portafolio | 40–60 h | Meses 22–24 | `15-capstone/` |
| **N7 extensión** (MCP / forense agentic / BOM) | +80–110 h | Tras N2, paralelo a N3–N4 | `14-n7-extension/` |

N5/N6 (año 3+) quedan fuera del núcleo; no tienen carpeta activa.

Detalle de bloques y stack: [RUTA.md](RUTA.md).

## Estructura del repo

Solo existe la vía **AI Security & Safety**. Las carpetas `01`–`07` (ofensiva, malware, forense clásico, detección, informes, herramientas, certificaciones) se eliminaron por no pertenecer al núcleo de esta ruta.

| Carpeta | Contenido |
|---|---|
| `10-n1-fundamentos/` | N1.0 Linux/Windows/C/Python + N1.1 ML + N1.2 ciber base |
| `11-n2-llm-apps/` | Apps LLM, OWASP GenAI 2026, agentes, identidad de agentes, sandbox (gVisor/Firecracker) |
| `12-n3-ai-redteam/` | Red team con método, protocolo de evaluación, safety, MLSecOps, datos, inferencia, cloud AI |
| `13-n4-aml-gobernanza/` | Adversarial ML, ISO/NIST/EU AI Act, privacidad (DP) |
| `14-n7-extension/` | MCP avanzado, forense de agentes, AgentRiskBOM / CycloneDX |
| `15-capstone/` | Proyecto integrador y evidencias de portafolio |
| `templates/` | Plantilla de writeup de la ruta AI |

Labs de PortSwigger / Bandit / Git van en `10-n1-fundamentos/n1.2-ciber-base/`.
Forense de agentes (no DFIR clásico de host) va en `14-n7-extension/`.

## Cómo documentar un lab

Copia [templates/writeup-ai.md](templates/writeup-ai.md).

Nombre sugerido:

```text
<bloque>/<tema>/YYYY-MM-DD-<slug>.md
```

Ejemplo: `11-n2-llm-apps/owasp-llm01/2026-09-13-prompt-injection-ollama.md`

## Stack permanente (referencia)

Python, C/C++, GDB, PowerShell 7, Sysinternals, NumPy, Ollama, garak, PyRIT, Promptfoo, llm-guard, NeMo Guardrails, ART, ATLAS, lm-evaluation-harness, Diffprivlib, Opacus, model-signing (Sigstore), CycloneDX AI/ML-BOM, gVisor (`runsc`), Firecracker, Cleanlab, Data Provenance Initiative, vLLM, Triton Inference Server.

Enlaces canónicos 2026 en [RUTA.md](RUTA.md).

## Estado

En construcción. Checklists por bloque dentro de cada `README`.

## Contacto

- GitHub: [AlexisZ31](https://github.com/AlexisZ31)
