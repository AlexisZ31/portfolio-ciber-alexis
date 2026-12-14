# N1.0 — Sistemas y lenguajes

Base de ingeniería para que N2–N4 no se trabe. El lab de seguridad vive en Linux y Windows.

## Pendiente

### Linux

- [ ] Linux Journey — Command Line + Permissions + Process + Text Fu
- [ ] The Linux Command Line (Shotts) caps. 1–12 + script bash de dependencias
- [ ] THM Linux Fundamentals 1–3
- [ ] Bandit 0–20
- [ ] Avanzado: `ss -tulpn`, systemd, `journalctl -p err -b` y `journalctl -xe`, UFW / nftables
- [ ] Lab ancla: usuario sin sudo + unidad systemd de Ollama + `journalctl -u ollama -xe` + firewall host-only + `ss -tulpn`

### Windows

- [ ] THM Windows Fundamentals WF1–WF3
- [ ] PowerShell 101 — script que lista procesos y exporta CSV
- [ ] Sysinternals: Process Explorer + Autoruns + TCPView en VM propia
- [ ] Event ID 4625 reproducido y extraído
- [ ] Optativo: diagrama AD de lab casero

### Lenguajes

- [ ] CS50x weeks 1–5 (punteros, `malloc`/`free`)
- [ ] Beej: leer archivo y contar bytes con `gcc -Wall -Wextra`
- [ ] GDB: breakpoint + backtrace de segfault deliberado
- [ ] Python tutorial + venv + argparse (CS50P si no hay base; es el mismo ítem de N0.2)
- [ ] Optativo: C++ LearnCpp 1–8 (9–17 solo para forense de binarios o parsers de pesos)

**Orden sugerido:** Linux básico → Python → C (CS50x weeks 1–5) → Windows Fundamentals → Bandit 0–20 → PowerShell. C++ y Active Directory son optativos.

## Prueba de salida N1.0

- [ ] Administras una VM Linux sin copiar comandos a ciegas (usuarios, permisos, servicios, firewall, logs) y un script tuyo lo verifica.
