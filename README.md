# Portafolio de Ciberseguridad Ofensiva y Análisis de Malware

Evidencia de capacidades en red team, reverse engineering y análisis de malware.

> **Estado:** en construcción. Cada carpeta se llena conforme avanza la ruta de estudio (Notion v7). Labs solo en infraestructura propia o plataformas autorizadas (HTB, THM, GOAD, PortSwigger, Proving Grounds).

## Estructura

| Carpeta | Contenido |
|---|---|
| `01-ofensiva/` | Writeups de labs, exploits propios, scripts de automatización |
| `02-malware/` | Análisis estático/dinámico, reglas YARA-X, extracción de configuración C2 |
| `03-forense/` | Timelines, volcados de memoria (Volatility 3), artefactos de host |
| `04-deteccion/` | Reglas YARA-X, Sigma, Snort/Suricata, detección de IOCs |
| `05-informes/` | Informes de pentest y de malware (formato ejecutivo + técnico) |
| `06-herramientas/` | Scripts y utilidades propias |
| `07-certificaciones/` | Certificados y badges |
| `templates/` | Plantillas reutilizables (writeup, informe) |

## Ruta de estudio

Documento maestro en Notion: **RUTA DE ESTUDIO CIBER** (v7, septiembre 2026). Tronco común + Vía A (ofensiva) + Vía A (malware/RE). Cada fase tiene recurso → lab → nota.

## Plantilla de writeup

Cada lab o análisis sigue esta estructura. Copia `templates/writeup.md` como punto de partida.

```markdown
# [Nombre del lab / muestra]

**Plataforma:** HackTheBox / TryHackMe / GOAD / muestra propia
**Dificultad:** Fácil / Medio / Difícil / Insane
**Fecha:** YYYY-MM-DD
**Vía:** Ofensiva / Malware / Forense

## Resumen
Máximo 3 líneas: qué era el objetivo y cómo se resolvió.

## Reconocimiento
- Herramientas: nmap, enum4linux, BloodHound...
- Hallazgos clave (IPs, puertos, usuarios, hashes)

## Explotación / Análisis
- Vulnerabilidad o técnica usada (CVE, TTPs de MITRE ATT&CK)
- Pasos reproducibles, con comandos
- Capturas o evidencia (sin secretos reales)

## Post-explotación / Impacto
- Qué se obtuvo (shell, credenciales, persistencia)
- Movimiento lateral o escalada, si aplica

## Detección y remediación
- Cómo se habría detectado (Sigma, YARA-X, logs)
- Cómo se mitiga

## Lecciones aprendidas
- 2-3 puntos técnicos que te llevaste

## Referencias
- Enlaces a writeups ajenos, papers, docs oficiales
```

## Contacto

- GitHub: [AlexisZ31](https://github.com/AlexisZ31)
