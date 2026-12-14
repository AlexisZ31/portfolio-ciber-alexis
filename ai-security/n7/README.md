# N7 — Extensión (no es núcleo)

**Tiempo:** +80–110 h · Tras N2.5, en paralelo a N3–N4 o como parte de N5. No suma a las 815–985 h del núcleo.

## N7.1 Seguridad de MCP

- [ ] Spec MCP 2026-07-28 — 5 requisitos MUST (OAuth 2.1 + PKCE + RFC 8707) para tu servidor
- [ ] Security Best Practices — diagrama del token passthrough prohibido y la alternativa con audiencia propia (RFC 8693 como extra)
- [ ] OWASP MCP Security Cheat Sheet — least privilege + sandbox + pin de tool schemas
- [ ] OWASP MCP Top 10 (beta) — MCP01–MCP10 con precondición, payload, impacto y control
- [ ] OWASP MCP Taxonomy — mapear 3 CVEs reales de 2026
- [ ] Guía OWASP de servidores MCP de terceros — checklist de onboarding
- [ ] Microsoft: state of MCP security 2026 — 5 riesgos y controles
- [ ] NSA CSI MCP — qué añade sobre la spec (no repetir el checklist de N2.5)
- [ ] Snyk Agent Scan (antes `mcp-scan`) + MCP Inspector — solo con configuraciones de lab en la VM (ejecuta comandos stdio y envía datos a Snyk)
- [ ] Server MCP de alto riesgo bajo `runsc` o microVM, sin red irrestricta

## N7.2 Forense de modelos

- [ ] Black-Box Forensics (arXiv 2606.22698) — réplica a pequeña escala con 2–3 modelos en Ollama, 4/8/16 turnos
- [ ] Fingerprinting y watermarking (arXiv 2605.29245) — 3 técnicas y su robustez
- [ ] Detección de destilación sobre logs propios (AA26-251A ya está en N3.e)
- [ ] Anthropic Threat Intelligence (sep 2026) — defensas en capas
- [ ] `torch.load(..., weights_only=True)` con PyTorch ≥ 2.6 (CVE-2025-32434)
- [ ] ALTEDA — grafo de logs + SHAP
- [ ] Límite de la atribución (arXiv 2411.08003)
- [ ] Diff de checkpoints base vs fine-tuned (no prueba ni descarta un backdoor)

## N7.3 Supply chain agentic

- [ ] CycloneDX AI/ML-BOM de un modelo Ollama (completar a mano los datos del modelo)
- [ ] Validar el ML-BOM contra el JSON Schema 1.7
- [ ] AgentRiskBOM (emergente) vs AIBOM
- [ ] Snyk Agent Supply Chain — inventario de MCP servers y skills
- [ ] MASO SC-2.1 + SC-1.4
- [ ] CI con syft/trivy + ML-BOM + AgentRiskBOM que falle ante componente sin firmar
- [ ] Integrar procedencia y delta de ASR de N3.b al BOM

## Proyecto N7

Agente MCP de 2–3 tools con OAuth 2.1 + PKCE en sandbox (gVisor o Firecracker), AgentRiskBOM + ML-BOM, escaneo con Snyk Agent Scan y writeup forense: “si este agente fuera comprometido, ¿cómo lo atribuyes y contienes?”. Writeup en esta carpeta.
