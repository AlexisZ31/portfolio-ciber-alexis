# Portafolio de Ciberseguridad Ofensiva y Análisis de Malware

Portafolio profesional de Alexis. Evidencia de capacidades en red team, reverse engineering y análisis de malware, alineada con la ruta de estudio.

> **Estado:** en construcción. Cada carpeta se llena conforme avanza la ruta. Los labs se hacen solo en infraestructura propia o plataformas autorizadas (HTB, THM, GOAD, PortSwigger).

## Estructura

| Carpeta | Contenido |
|---|---|
| `01-ofensiva/` | Writeups de labs, exploits propios, scripts de automatización |
| `02-malware/` | Análisis estático/dinámico, reglas YARA, extracción de configuración C2 |
| `03-forense/` | Timelines, volcados de memoria (Volatility), artefactos de host |
| `04-deteccion/` | Reglas YARA, Sigma, Snort/Suricata, detección de IOCs |
| `05-informes/` | Informes de pentest y de malware (formato ejecutivo + técnico) |
| `06-herramientas/` | Scripts y utilidades propias |
| `07-certificaciones/` | Certificados y badges |
| `templates/` | Plantillas reutilizables (writeup, informe) |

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
- Cómo se habría detectado (Sigma, YARA, logs)
- Cómo se mitiga

## Lecciones aprendidas
- 2-3 puntos técnicos que te llevaste

## Referencias
- Enlaces a writeups ajenos, papers, docs oficiales
```

## Perfil sugerido de GitHub

Pega esto en tu perfil (Settings → Profile) para que un reclutador entienda quién eres en diez segundos:

```text
Alexis | Ciberseguridad ofensiva y análisis de malware
Estudiante de red team, reverse engineering y DFIR.
Labs: HackTheBox · TryHackMe · PortSwigger · GOAD
En ruta hacia OSCP / GREM.
Contacto: [tu email o LinkedIn]
```

Topics recomendados para el repo: `cybersecurity`, `offensive-security`, `malware-analysis`, `reverse-engineering`, `yara`, `volatility`, `active-directory`, `pentesting`.

## Contacto

- GitHub: [AlexisZ31](https://github.com/AlexisZ31)
- Ruta de estudio: Notion (enlace privado)
