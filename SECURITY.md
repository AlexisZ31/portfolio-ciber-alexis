# Reglas de seguridad del repositorio

## Alcance autorizado

Labs únicamente en:

- VMs propias (snapshot + red host-only).
- Plataformas con autorización explícita: TryHackMe, HackTheBox, PortSwigger Academy, OverTheWire, Gandalf, Crucible, Prompt Airlines, Proving Grounds.
- Modelos locales (Ollama) en la interfaz aislada.

**Prohibido:** atacar APIs, tenants o modelos de terceros sin Rules of Engagement por escrito.

## Qué no se commitea

- Tokens, API keys, cookies, hashes crackeables de sistemas reales.
- Modelos y datasets pesados.
- Pcaps, memory dumps, samples.
- Configuraciones que expongan Ollama / vLLM / Triton a `0.0.0.0`.

## Lab de Ollama (mínimo aceptable)

1. Red host-only o interfaz dedicada.
2. `ufw default deny incoming` (o nftables equivalente) + SSH solo desde el host.
3. Verificar con `ss -tulpn` que el servicio no escucha fuera de la red aislada.
4. Unidad systemd documentada (`systemctl cat/status`, `journalctl -u ollama -xe`).

## Writeups

Describir mecanismo, evidencia y mitigación. No publicar exploits listos para usar contra servicios ajenos.
