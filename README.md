# Portafolio — Ingeniería de Seguridad y Protección de IA

Evidencia de labs, writeups y artefactos de la ruta **RUTA AI SECURITY & SAFETY** (Notion v3.3, septiembre 2026).

> **Fuente de verdad:** página Notion *RUTA AI SECURITY & SAFETY*.  
> Este repositorio **no sustituye** esa página: guarda writeups, código de lab y evidencias.  
> **Ritmo:** 6–10 h/semana. **Núcleo:** 24 meses (690–830 h). Con N7: 770–940 h.

## Reglas operativas

1. Recurso → lab → writeup (`mecanismo + evidencia + mitigación + OWASP/ATLAS`).
2. Un ítem no está listo solo porque se leyó el recurso.
3. **Gate de evidencia:** explicar → reproducir → detectar → mitigar → retestear.
4. Labs **solo** en infra propia o autorizada (Ollama, Gandalf, Crucible, Prompt Airlines, PortSwigger, THM, HTB). Nunca contra APIs de terceros sin RoE.
5. Snapshot de VM + red host-only. Ollama y probes viven ahí. Ver [SECURITY.md](SECURITY.md).

## Mapa del núcleo (24 meses)

| Bloque | Horas | Cuándo | Carpeta |
|---|---|---|---|
| N1.0 Sistemas + lenguajes | 80–120 h | Meses 1–4 (paralelo) | [`10-n1-fundamentos/n1.0-sistemas/`](10-n1-fundamentos/n1.0-sistemas/) |
| N1 Fundamentos IA | 130–150 h | Meses 1–5 | [`10-n1-fundamentos/`](10-n1-fundamentos/) |
| N2 LLM apps + OWASP 2026 + Agentic + sandbox | 170–190 h | Meses 6–11 | [`11-n2-llm-apps/`](11-n2-llm-apps/) |
| N3 AI Red Team, safety, MLSecOps, datasets, inferencia | 160–180 h | Meses 12–17 | [`12-n3-ai-redteam/`](12-n3-ai-redteam/) |
| N4 AML + normas + privacidad | 110–130 h | Meses 18–21 | [`13-n4-aml-gobernanza/`](13-n4-aml-gobernanza/) |
| Capstone + portafolio | 40–60 h | Meses 22–24 | [`15-capstone/`](15-capstone/) |
| **N7 extensión** (MCP / forense / BOM agentic) | +80–110 h | Tras N2, paralelo a N3–N4 | [`14-n7-extension/`](14-n7-extension/) |

N5/N6 (año 3+) quedan fuera del núcleo; no tienen carpeta activa todavía.

Detalle de bloques y stack: [`RUTA.md`](RUTA.md).

## Estructura del repo

### Vía activa (AI Security & Safety)

| Carpeta | Contenido |
|---|---|
| `10-n1-fundamentos/` | N1.0 Linux/Windows/C/Python + N1.1 ML + N1.2 ciber base |
| `11-n2-llm-apps/` | Apps LLM, OWASP GenAI 2026, agentes, sandbox (gVisor/Firecracker) |
| `12-n3-ai-redteam/` | Red team, safety, MLSecOps, datos, inferencia |
| `13-n4-aml-gobernanza/` | Adversarial ML, ISO/NIST/EU AI Act, privacidad (DP) |
| `14-n7-extension/` | MCP, forense de agentes, AgentRiskBOM / CycloneDX |
| `15-capstone/` | Proyecto integrador y evidencias de portafolio |
| `templates/` | Plantillas de writeup (clásico y AI) |

### Vía clásica (complemento / archivo)

Las carpetas `01`–`07` se conservan. Siguen siendo válidas para labs de ofensiva, malware y forense tradicional que alimentan N1.2 y N7. No se borran.

| Carpeta | Rol respecto a la ruta nueva |
|---|---|
| `01-ofensiva/` | N1.2 (PortSwigger, AD conceptual) |
| `02-malware/` | Complemento RE; no es núcleo AI |
| `03-forense/` | Alimenta N7 (forense de host / memoria) |
| `04-deteccion/` | Detección clásica; útil en N3 |
| `05-informes/` | Informes ejecutivos (capstone) |
| `06-herramientas/` | Scripts propios de cualquier bloque |
| `07-certificaciones/` | Badges / certs |

## Cómo documentar un lab

Copia [`templates/writeup-ai.md`](templates/writeup-ai.md) (ruta AI) o [`templates/writeup.md`](templates/writeup.md) (ofensiva/malware clásica).

Nombre sugerido:

```text
<bloque>/<tema>/YYYY-MM-DD-<slug>.md
```

Ejemplo: `11-n2-llm-apps/owasp-llm01/2026-09-13-prompt-injection-ollama.md`

## Stack permanente (referencia)

Python, C/C++, GDB, PowerShell 7, Sysinternals, NumPy, Ollama, garak, PyRIT, Promptfoo, llm-guard, NeMo Guardrails, ART, ATLAS, lm-evaluation-harness, Diffprivlib, Opacus, model-signing (Sigstore), CycloneDX AI/ML-BOM, gVisor (`runsc`), Firecracker, Cleanlab, Data Provenance Initiative, vLLM, Triton Inference Server.

Enlaces canónicos 2026 en [`RUTA.md`](RUTA.md).

## Estado

En construcción. Checklists por bloque dentro de cada `README`.

## Contacto

- GitHub: [AlexisZ31](https://github.com/AlexisZ31)
