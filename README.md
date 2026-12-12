# Red Team Field Manual (Guía Técnica de Campo)

Guía de campo técnica e interactiva, **OPSEC-first**, lista para desplegar en **GitHub Pages** (100% estática, sin dependencias de compilación ni backend). Diseñada como referencia operativa para ejercicios de emulación de adversarios autorizados (TLPT / TIBER-EU).

> ⚠️ **Uso exclusivo autorizado.** Todas las técnicas se aplican únicamente sobre sistemas con autorización escrita explícita (RoE firmado, alcance acordado). Fuera de ese marco son ilegales.

## Características principales

- **20 secciones** organizadas en 4 bloques: Doctrina & Marco · Infraestructura & Acceso · Playbooks Técnicos · Guía de Campo.
- **OPSEC como eje central:** una sección dedicada de **Doctrina OPSEC & Noise Budget** (matriz de coste de telemetría por acción), más una **nota OPSEC del operador en cada una de las 14 tácticas MITRE ATT&CK** y en cada playbook.
- **Marco teórico y regulatorio:** Red Team vs Pentest vs Vulnerability Assessment vs Purple Team, **TIBER-EU / DORA**, **CBEST**, **Cyber Kill Chain / Unified Kill Chain** y **MITRE ATT&CK Enterprise v16** (14 tácticas interactivas con técnicas, telemetría Blue Team y consideración OPSEC).
- **11 Fases Operativas** del ciclo de vida completo (Scoping & TTI → Purple Team Handover).
- **Playbooks Técnicos ampliados:**
  - Infraestructura C2 + Redirectors Nginx/UFW y separación por función.
  - OSINT/Recon (`subfinder`, `naabu`, `httpx`, `nuclei`, `ffuf`, `trufflehog`).
  - **Acceso Inicial & Phishing** (password spraying con conciencia de bloqueo, AiTM con `evilginx2`, device code phishing, MFA fatigue).
  - Active Directory & Kerberos (`nxc`, BloodHound, `kerbrute`, Kerberoasting, AS-REP, Delegación S4U/RBCD).
  - **Coerción & NTLM Relay** (PetitPotam, PrinterBug, DFSCoerce, ShadowCoerce; cadenas a AD CS/LDAP/RBCD/Shadow Creds).
  - **AD CS (ESC1–ESC16)** con `Certipy` (incluye ESC9/ESC10/ESC13/ESC15).
  - **AD Moderno:** Shadow Credentials, Certifried (CVE-2022-26923), SCCM/MECM, LAPS, gMSA/GoldenGMSA, DPAPI backup key, Golden/Diamond/Sapphire tickets.
  - Credenciales & Movimiento Lateral (`secretsdump`, `lsassy`, `DonPAPI`, `nanodump`, `evil-winrm`, `wmiexec`, `dcomexec`).
  - Pivoting (`Ligolo-ng`, `Chisel`, SSH, `netsh`).
  - Linux/Containers/Cloud (`LinPEAS`, `pspy64`, `Peirates`, `ROADtools`, `AADInternals`, `Pacu`, `Prowler`, `GraphRunner`).
  - Evasión moderna & Maldev (indirect syscalls, unhooking, AMSI/ETW, sleep obfuscation, BOFs, guardrails) + Purple Teaming.
  - **Reporting & Purple Handover** (informe ejecutivo/técnico, métricas MTTD/MTTC/Dwell Time, capa ATT&CK Navigator, reglas Sigma).
- **Variables de Campo en vivo:** configura `TARGET_IP`, `DC_IP`, `DOMAIN`, `USER`, `PASS`, `HASH`, `LHOST` y `LPORT` una sola vez y todos los comandos se actualizan automáticamente.
- **Buscador Global (`Ctrl + K`)**, **Arsenal de 47 herramientas** filtrable con *noise rating*, **Matrices rápidas** (Puertos, Hashcat, Event IDs/Sysmon), **Utilidades offline** (generador de transferencias/túneles, encoder UTF-16LE Base64 + inspector JWT offline, calculadora CIDR) y **Checklist operativo persistente**.

## Estructura de archivos

| Archivo | Contenido |
|---------|-----------|
| `index.html` | Marcado de las 20 secciones y modales. |
| `css/styles.css` | Sistema de diseño (tema oscuro/claro), componentes y responsive/print. |
| `js/data.js` | Datasets: MITRE (con OPSEC), arsenal, puertos, hashcat, event IDs, matriz de ruido OPSEC, coerción y checklists. |
| `js/app.js` | Motor interactivo: variables de campo, tabs, búsqueda, matrices, checklist. |

## Despliegue en GitHub Pages

1. Sube este repositorio a GitHub (`git init`, `git add .`, `git commit -m "Initial commit"`, `git push`).
2. Ve a **Settings → Pages** en tu repositorio de GitHub.
3. En **Source**, selecciona **Deploy from a branch**, elige la rama `main` y la carpeta `/ (root)`.
4. Guarda los cambios. En menos de un minuto tu guía estará publicada en `https://<tu-usuario>.github.io/<tu-repo>/`.

## Desarrollo local

Al ser 100% estático, basta con servir la carpeta:

```bash
python -m http.server 8000
# luego abre http://127.0.0.1:8000
```
