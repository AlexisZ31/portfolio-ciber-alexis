# Portafolio — Ingeniería de Seguridad de IA

Evidencia de labs, writeups y artefactos de la ruta **RUTA AI SECURITY SAFETY v3.5** (2 diciembre 2026).

> **Fuente de verdad:** página de Notion *RUTA AI SECURITY SAFETY v3.5* (enlaces, detalle y horas).
> Este repositorio **no sustituye** esa página: guarda writeups, código de lab y evidencias.
> **Ritmo:** 6–10 h/semana. **Núcleo:** 815–985 h (≈23–28 meses a 8 h/semana).
> **Desde cero (N0 + núcleo):** 945–1175 h. **Extensión N7:** +80–110 h.

## Reglas operativas

1. Recurso → lab → writeup (`mecanismo + evidencia + mitigación + OWASP/ATLAS`).
2. Un ítem no está listo solo porque se leyó el recurso.
3. **Gate de evidencia:** explicar → reproducir → detectar → mitigar → retestear.
4. Labs **solo** en infra propia o en plataformas hechas para atacarlas (Ollama local, Lakera Agent Breaker, Prompt Airlines, HackAPrompt, FinBot CTF, AI Red Teaming Playground Labs). Nunca contra APIs de terceros sin RoE. Ver [SECURITY.md](SECURITY.md).
5. Snapshot de VM + red host-only. Ollama y los probes viven ahí.
6. **Protocolo de evaluación (N3.0)** obligatorio antes de cualquier bench. Todo porcentaje va con número de intentos e intervalo de confianza.

## Mapa de la ruta

| Bloque | Horas | Meses (a 8 h/sem) | Carpeta |
|---|---|---|---|
| N0 Punto de partida (solo desde cero) | 130–190 | 4–6 meses previos | [`ai-security/n0/`](ai-security/n0/) |
| N1.0 Sistemas + lenguajes | 80–120 | 1–4 (paralelo a N1) | [`ai-security/n1/n1.0-sistemas/`](ai-security/n1/n1.0-sistemas/) |
| N1 Fundamentos IA + ciber base | 170–200 | 1–8 | [`ai-security/n1/`](ai-security/n1/) |
| N2 Apps LLM + Agentic + sandbox | 195–220 | 9–14 | [`ai-security/n2/`](ai-security/n2/) |
| N3 Red team, eval, MLSecOps, inferencia, cloud, detección | 220–255 | 15–21 | [`ai-security/n3/`](ai-security/n3/) |
| N4 AML + normas + privacidad | 110–130 | 22–24 | [`ai-security/n4/`](ai-security/n4/) |
| Capstone + portafolio | 40–60 | 25–26 | [`ai-security/capstone/`](ai-security/capstone/) |
| N7 extensión (MCP, forense, BOM agentic) | +80–110 | Tras N2.5 | [`ai-security/n7/`](ai-security/n7/) |

N5 (especialidad) y N6 (experto) quedan fuera del núcleo; ver [RUTA.md](RUTA.md).

## Estructura del repo

| Carpeta | Contenido |
|---|---|
| `ai-security/n0/` | Redes, web, Python, Git y matemáticas mínimas (solo si empiezas de cero) |
| `ai-security/n1/` | N1.0 sistemas y lenguajes · N1.1 IA/ML · N1.2 ciber base · N1.3 red/blue aplicado a IA |
| `ai-security/n2/` | Apps LLM, OWASP LLM Top 10 2026, agentes y MCP, identidad de agentes, sandbox |
| `ai-security/n3/` | Protocolo de evaluación, red team, evaluación de agentes, datos, inferencia, cloud, detección |
| `ai-security/n4/` | Adversarial ML, NIST / ISO / EU AI Act, privacidad y protección de datos |
| `ai-security/n7/` | MCP avanzado, forense de modelos, AIBOM / AgentRiskBOM |
| `ai-security/capstone/` | Proyecto integrador y piezas del portafolio |
| `templates/` | Plantillas: nota de práctica y writeup |

## Portafolio mínimo público

Cada pieza: threat model → evidencia → mitigación → retest.

| Pieza | Tema | Estado |
|---|---|---|
| 1 | LLM security | Pendiente |
| 2 | Agente / MCP + sandbox | Pendiente |
| 3 | AML, privacidad o supply chain | Pendiente |

## Cómo documentar un lab

Una carpeta por lab dentro de su nivel:

```text
ai-security/<nivel>/<YYYY-MM-DD>-<nombre-corto>/
├── README.md    ← la entrega (GitHub la muestra al abrir la carpeta)
├── capturas/    ← imágenes .png con lo privado tapado
└── codigo/      ← scripts propios (.py, .sh, .ps1, Dockerfile)
```

Ejemplos:

- `ai-security/n1/n1.0-sistemas/2027-01-15-linux-permisos/README.md`
- `ai-security/n2/2027-06-01-inyeccion-indirecta-rag/README.md`

Dos plantillas:

| Plantilla | Cuándo |
|---|---|
| [templates/nota-practica.md](templates/nota-practica.md) | Aprender una herramienta o un tema (casi todo N0, N1.0, N1.1, N1.2) |
| [templates/writeup-ai.md](templates/writeup-ai.md) | El lab rompe o protege algo (desde N1.3 y en N2, N3, N4, N7) |

Los proyectos de cada nivel van en `ai-security/<nivel>/proyecto-<nivel>/`. La guía paso a paso de cada lab está en los desplegables 🧪 de la página de Notion.

## Stack permanente (referencia)

Python, C/C++ (C++ optativo), GDB, PowerShell 7, Sysinternals, NumPy, PyTorch, Docker, Ollama, garak, PyRIT (`microsoft/PyRIT`), Promptfoo, Inspect, AgentDojo, LlamaFirewall, NeMo Guardrails, Presidio, detect-secrets, ART, ATLAS, lm-evaluation-harness, Diffprivlib, Opacus, model-signing (Sigstore), safetensors, CycloneDX AI/ML-BOM, gVisor (`runsc`), Firecracker, MCP Inspector, Snyk Agent Scan, OpenTelemetry GenAI, Cleanlab, Data Provenance Initiative, vLLM, Triton Inference Server.

Fuera de uso desde v3.5: `llm-guard` (archivado el 9 jul 2026), `Azure/PyRIT` (archivado; usar `microsoft/PyRIT`), `mcp-scan` (ahora Snyk Agent Scan) y Crucible (sin registros nuevos).

## Estado

En construcción. Todavía no hay writeups publicados. Las checklists están en el `README` de cada nivel.

## Contacto

- GitHub: [AlexisZ31](https://github.com/AlexisZ31)
