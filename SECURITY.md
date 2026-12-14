# SECURITY

## Alcance

Este repositorio documenta una ruta de aprendizaje de AI Security & Safety.
No contiene exploits, payloads ofensivos ni material que sirva como receta
contra terceros.

## Qué NO va aquí

- Pesos de modelos (`.gguf`, `.safetensors`, `.pt`, `.bin`).
- Capturas de red, volcados de memoria, samples de malware.
- Secretos, tokens, `.env`, claves API, credenciales (incluido `SNYK_TOKEN`).
- Prompts o payloads que funcionen como receta ofensiva contra sistemas ajenos.
- Datos personales o datasets con PII. Los logs y trazas se publican redactados (Presidio o regla propia).

## Dónde viven los labs

- VM local aislada (Ubuntu, red host-only, snapshot).
- Ollama en esa VM.
- Plataformas hechas para atacarlas: Lakera Agent Breaker, Prompt Airlines, HackAPrompt, FinBot CTF, Microsoft AI Red Teaming Playground Labs, PortSwigger, TryHackMe.
- Herramientas que ejecutan comandos o envían datos fuera (por ejemplo Snyk Agent Scan) solo con configuraciones de laboratorio dentro de la VM.
- Nunca contra APIs comerciales sin reglas de enfrentamiento (RoE) escritas.

## Si encuentras un secreto en el historial

1. Revócalo de inmediato en el proveedor.
2. Purgar del historial con `git filter-repo` o BFG.
3. Forzar push solo si el repo es privado y no hay forks.
