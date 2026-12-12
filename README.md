# Hi, I'm Fernando Dorado

**Cybersecurity Trainee · SOC L1 / IT Support** · Salta, Argentina · Open to remote and LATAM roles

Information Security student (Universidad Siglo 21, 3rd year) and IT technician with hands-on support experience. I'm building a small open-source blue-team toolkit to learn the full defensive loop: what an attacker sees from the outside, what is happening on my hosts, whether an indicator is known-bad, and how to tell people what to do about it.

## Projects

| Stage | Project | What it does | Links |
|---|---|---|---|
| Exposure | **Attack Surface Lens** | Checks a domain's external posture (DNS, subdomains from Certificate Transparency, SPF/DMARC/DKIM, HTTP headers, TLS) and scores the risk from 0 to 100. Reports can be exported as Markdown or saved as PDF via browser print. | [Repo](https://github.com/g0xlden/attack-surface-lens) · [Demo](https://attack-surface-lens.vercel.app/) |
| Detection | **SentinelLog** | Python CLI that parses SSH/Linux logs, flags brute force, logins after failures, sudo use and new accounts, maps them to MITRE ATT&CK and runs 12 read-only hardening checks. Includes Sigma rules for the log detections and exports an ATT&CK Navigator layer. | [Repo](https://github.com/g0xlden/sentinellog) · [Page](https://g0xlden.github.io/sentinellog/) |
| Triage | **PhishLens** | Offline Python CLI that analyzes `.eml` files for signs of phishing, explains its risk score and maps findings to MITRE ATT&CK. | [Repo](https://github.com/g0xlden/phishlens) · [Demo](https://g0xlden.github.io/phishlens/) |
| Intelligence | **ThreatPulse-IOC** | Python CLI that pulls recent CVEs from NVD, cross-checks CISA KEV and gives offline verdicts for IPs, domains and URLs against public threat feeds with a local cache. Exports cached indicators in STIX 2.1 and CSV. | [Repo](https://github.com/g0xlden/threatpulse-ioc) |
| Communication | **ZeroDayRadar** | Spanish-language OSINT blog for LATAM, fed by ThreatPulse-IOC: critical CVE alerts, a weekly radar and analysis notes, each ending with what to do. | [Repo](https://github.com/g0xlden/zerodayradar) · [Blog](https://g0xlden.github.io/zerodayradar/) · [X](https://x.com/ZeroDayRadar) |

These projects were built with AI coding assistants. I read, test and document every one of them, and I can walk you through each design choice and its limitations.

## Skills

- **Networking:** TCP/IP, OSI model, DNS, DHCP, LAN/WLAN, basic firewall rules
- **Systems:** Linux/Bash, Windows, SSH, hardware and software troubleshooting
- **Security tools:** Wireshark, Nmap
- **Frameworks:** MITRE ATT&CK, NIST CSF
- **Used in my projects:** Python, Git and GitHub Actions (tests, gitleaks, CodeQL), OSINT sources (NVD, CISA KEV, public threat feeds)
- **Support:** incident triage, ticket handling, user-facing documentation and SOPs

## Practice

- [Hack The Box](https://profile.hackthebox.com/profile/01a08d64-dd9b-72bb-be8a-19412b9b51f7): Sherlocks, Starting Point and retired machines
- Write-ups: coming soon (retired content only)

## Certifications

- Fortinet Certified Fundamentals (FCF)
- Cisco Networking Academy: Cybersecurity Essentials
- TryHackMe: Pre-Security & SOC Foundations
- Dahua Associate (CCTV / IP Fundamentals)

## Contact

[LinkedIn](https://www.linkedin.com/in/doradofernando) · [X @ZeroDayRadar](https://x.com/ZeroDayRadar)

---

# Hola, soy Fernando Dorado

**Cybersecurity Trainee · SOC N1 / Soporte IT** · Salta, Argentina · Abierto a roles remotos y en LATAM

Estudiante de Seguridad Informática (Universidad Siglo 21, tercer año) y Técnico en Informática con experiencia práctica en soporte. Estoy armando un kit defensivo open source para aprender el ciclo completo de un equipo azul: qué ve un atacante desde afuera, qué pasa en mis servidores, si un indicador es malicioso y cómo explicarle a la gente qué hacer.

## Proyectos

| Etapa | Proyecto | Qué hace | Links |
|---|---|---|---|
| Exposición | **Attack Surface Lens** | Revisa la postura externa de un dominio (DNS, subdominios por Certificate Transparency, SPF/DMARC/DKIM, headers HTTP, TLS) y calcula un riesgo de 0 a 100. Los informes se pueden exportar en Markdown o guardar como PDF desde el navegador. | [Repo](https://github.com/g0xlden/attack-surface-lens) · [Demo](https://attack-surface-lens.vercel.app/) |
| Detección | **SentinelLog** | CLI en Python que analiza logs SSH/Linux, detecta fuerza bruta, logins después de fallos, uso de sudo y cuentas nuevas, los mapea a MITRE ATT&CK y corre 12 controles de hardening de solo lectura. Incluye reglas Sigma para las detecciones de logs y exporta una capa para ATT&CK Navigator. | [Repo](https://github.com/g0xlden/sentinellog) · [Página](https://g0xlden.github.io/sentinellog/) |
| Triage | **PhishLens** | CLI offline en Python que analiza archivos `.eml` en busca de señales de phishing, explica el puntaje de riesgo y mapea los hallazgos a MITRE ATT&CK. | [Repo](https://github.com/g0xlden/phishlens) · [Demo](https://g0xlden.github.io/phishlens/) |
| Inteligencia | **ThreatPulse-IOC** | CLI en Python que trae CVEs recientes de NVD, las cruza con CISA KEV y da veredictos offline para IPs, dominios y URLs contra feeds públicos con caché local. Exporta los indicadores de la caché en STIX 2.1 y CSV. | [Repo](https://github.com/g0xlden/threatpulse-ioc) |
| Comunicación | **ZeroDayRadar** | Blog OSINT en español para LATAM, alimentado por ThreatPulse-IOC: alertas de CVEs críticas, un radar semanal y notas de análisis, siempre con qué hacer. | [Repo](https://github.com/g0xlden/zerodayradar) · [Blog](https://g0xlden.github.io/zerodayradar/) · [X](https://x.com/ZeroDayRadar) |

Estos proyectos los construí con asistentes de IA. Leo, pruebo y documento cada uno, y puedo explicar cada decisión de diseño y sus limitaciones.

## Habilidades

- **Redes:** TCP/IP, modelo OSI, DNS, DHCP, LAN/WLAN, reglas básicas de firewall
- **Sistemas:** Linux/Bash, Windows, SSH, diagnóstico de hardware y software
- **Herramientas de seguridad:** Wireshark, Nmap
- **Marcos:** MITRE ATT&CK, NIST CSF
- **Usado en mis proyectos:** Python, Git y GitHub Actions (tests, gitleaks, CodeQL), fuentes OSINT (NVD, CISA KEV, feeds públicos)
- **Soporte:** triage de incidencias, gestión de tickets, documentación para usuarios y SOPs

## Práctica

- [Hack The Box](https://profile.hackthebox.com/profile/01a08d64-dd9b-72bb-be8a-19412b9b51f7): Sherlocks, Starting Point y máquinas retiradas
- Write-ups: próximamente (solo contenido retirado)

## Certificaciones

- Fortinet Certified Fundamentals (FCF)
- Cisco Networking Academy: Cybersecurity Essentials
- TryHackMe: Pre-Security & SOC Foundations
- Dahua Associate (CCTV / IP Fundamentals)

## Contacto

[LinkedIn](https://www.linkedin.com/in/doradofernando) · [X @ZeroDayRadar](https://x.com/ZeroDayRadar)
