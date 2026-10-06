# N1 — Fundamentos

**Tiempo:** 210–270 h (N1.0 + N1.1–N1.3) · Meses 1–5.
N1.0 corre en paralelo o antes; no bloquea IA si ya hay CLI y un lenguaje.

## Subcarpetas

| Ruta | Bloque |
|---|---|
| `n1.0-sistemas/` | Linux, Windows, C/C++, Python |
| `n1.1-ia-ml/` | ML, DL, NLP, embeddings, PEFT |
| `n1.2-ciber-base/` | Web, pcap/TLS, Git |

## Cápsula AML + frontera instrucción/dato (antes de N2)

- Taxonomía NIST AI 100-2: evasión, poisoning, privacidad.
- FGSM/PGD como lectura, no como exploit.
- Frontera instrucción/dato: atención, KV cache, tool calling.
- Lectura corta: paper de atención (Vaswani) + sección de tool calling de la doc de Ollama/HF.

## Criterio de salida de N1

- [ ] VM aislada lista (snapshot + host-only).
- [ ] Script Python CLI con `argparse` + venv.
- [ ] Compilar C con `-Wall -Wextra` y depurar un segfault en GDB.
- [ ] Clasificador tabular guardado + embeddings locales con un falso positivo semántico.
- [ ] 6 labs PortSwigger (SQLi + XSS + access control) con CWE.
- [ ] Handshake TLS explicado (SNI).
- [ ] Cápsula AML leída + frontera instrucción/dato documentada.

Writeups: copiar `templates/writeup-ai.md`.
