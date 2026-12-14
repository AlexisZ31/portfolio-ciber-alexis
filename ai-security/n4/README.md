# N4 — AML + normas + privacidad

**Tiempo:** 110–130 h · Meses 22–24.

## Alcance

ART · NIST AI 100-2 · AI RMF (en revisión) / 600-1 · ISO 42001 (estructura pública, no PDF de pago) · ISO 27090 · EU AI Act · Crosswalk OWASP · Diffprivlib / Opacus · GDPR + Presidio.

Si una firma de ART no coincide con su documentación (readthedocs va en 1.17.0, la librería en 1.20.1), manda el código del repositorio.

## Calendario EU AI Act (vigente a dic 2026)

- 2 feb 2025: prohibiciones iniciales.
- 2 ago 2025: obligaciones GPAI.
- 2 ago 2026: transparencia Art. 50 (sistemas nuevos); GPAI ya exigible.
- 2 dic 2026 (ya alcanzado): marcaje Art. 50(2) para sistemas ya en mercado y prohibiciones añadidas por el Omnibus.
- 2 dic 2027: alto riesgo Anexo III (diferido).
- 2 ago 2028: alto riesgo embebido en productos regulados.

Confirmar en la FAQ de la Comisión antes de citarlo.

## Pendiente

- [ ] NIST AI 100-2 — clasificar 10 ataques (evasion / poisoning / privacy / misuse)
- [ ] ART evasión — FGSM y PGD, tabla accuracy vs ε
- [ ] ART poisoning — backdoor en MNIST + `SpectralSignatureDefense`
- [ ] ART membership inference — shadow models
- [ ] Differential privacy — Diffprivlib (ε=1 vs ε=10 vs baseline) + Opacus (budget gastado)
- [ ] ART extracción — KnockoffNets o CopycatCNN contra modelo propio (fidelidad y queries)
- [ ] AI RMF — 4 funciones aplicadas a un sistema GenAI
- [ ] NIST AI 600-1 — riesgos GenAI mapeados al perfil
- [ ] ISO 42001 — gap analysis de un AI MS (estructura, no implementación)
- [ ] ISO 27090 — alcance y relación con 27001/42001 desde la ficha pública
- [ ] EU AI Act — clasificar 3 sistemas y situar cada obligación en el calendario
- [ ] OWASP Crosswalk — 5 riesgos OWASP ↔ NIST / ISO / EU AI Act
- [ ] Protección de datos — mapa de datos personales del chatbot, redacción con Presidio y lista de lo que no se puede borrar (GDPR + ley local)

## Proyecto N4

Informe de cumplimiento: AI RMF + ISO 42001 + EU AI Act + taxonomía AML 100-2 aplicados a un caso real. Writeup en esta carpeta.

**Criterio de listo:** cada obligación o control citado apunta a una evidencia (o a un hueco declarado) y distingues lo legal de lo voluntario.
