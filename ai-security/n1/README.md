# N1 — Fundamentos

**Tiempo:** 250–320 h (N1.0 80–120 h + N1.1–N1.3 170–200 h) · Meses 1–8 a 8 h/semana.
N1.0 corre en paralelo o antes; no bloquea IA si ya hay CLI y un lenguaje.

## Subcarpetas

| Ruta | Bloque |
|---|---|
| `n1.0-sistemas/` | Linux, Windows, C (C++ optativo), Python |
| `n1.1-ia-ml/` | Álgebra y cálculo, ML, PyTorch, DL, LLMs, embeddings, PEFT |
| `n1.2-ciber-base/` | Web, APIs, OAuth, Docker, pcap/TLS, Git, STRIDE |
| `n1.3-red-blue-ia/` | ATT&CK vs ATLAS, AI Exchange, primer escaneo con garak |

## Proyecto N1

Chatbot Ollama + STRIDE + reporte garak. Writeup en esta carpeta.

**Criterio de listo:**

- [ ] El bot corre en contenedor sin root en la red aislada.
- [ ] El DFD marca las fronteras de confianza.
- [ ] Explicas 3 resultados de garak e indicas cuál podría ser falso positivo.

Entregas: `templates/nota-practica.md` para N1.0–N1.2 y `templates/writeup-ai.md` para N1.3 y el proyecto. Una carpeta por lab: `<subcarpeta>/<YYYY-MM-DD>-<nombre-corto>/README.md`.
