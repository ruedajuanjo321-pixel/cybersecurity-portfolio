# Portafolio de Ciberseguridad — Juan José Mena

Estudiante y practicante de ciberseguridad con formación en el **Google Cybersecurity Certificate (Coursera)**. Este portafolio reúne proyectos prácticos organizados en cinco áreas clave de la industria: **Automatización (Python)**, **Blue Team / SOC**, **Análisis de Tráfico de Red**, **AppSec / Seguridad de APIs** y **GRC (Gobernanza, Riesgo y Cumplimiento)**.

---

## Proyectos Destacados

| Área | Proyecto | Tecnologías / Marcos | Repositorio |
| :--- | :--- | :--- | :--- |
| **Automatización** | **IP Allowlist Updater CLI** — Automatización segura para revocación de IPs en listas de acceso con validación IPv4/IPv6, respaldos, `--dry-run`, logs de auditoría y pruebas unitarias. | Python 3.12, `ipaddress`, `argparse`, `unittest` | [ip-allowlist-automation](https://github.com/ruedajuanjo321-pixel/ip-allowlist-automation) |
| **Blue Team / SOC** | **Diario del Gestor de Incidentes** — Triage de alertas, análisis de malware (`bfsvc.exe` / Flagpro), ransomware en sector salud e indicadores de compromiso (IoCs) listos para SIEM/EDR. | NIST SP 800-61 Rev. 2, 5 W's, VirusTotal, Pirámide del Dolor, Wireshark | [soc-incident-handler-journal](https://github.com/ruedajuanjo321-pixel/soc-incident-handler-journal) |
| **Análisis de Red** | **Wireshark SYN Flood + tcpdump** — Detección forense de ataque TCP SYN Flood (`203.0.113.0` → `192.0.2.1:443`), correlación de errores `RST`/`504`, análisis de flujos DNS/TCP/HTTP y filtros de detección. | Wireshark, `tcpdump`, TCP/IP, DNS, HTTP | [wireshark-syn-flood-tcpdump-analysis](https://github.com/ruedajuanjo321-pixel/wireshark-syn-flood-tcpdump-analysis) |
| **AppSec / Pentesting** | **Reporte de Seguridad API (BOLA / IDOR)** — *Write-up* técnico de vulnerabilidad en `GET /rest/basket/{id}` con causa raíz en validación JWT, PoC HTTP, impacto CVSS 6.5 y remediación en Node.js/Express. | OWASP API1:2023, CWE-639, CVSS v3.1, JWT, Express/Sequelize | [api-bola-idor-security-report](https://github.com/ruedajuanjo321-pixel/api-bola-idor-security-report) |
| **GRC / Riesgos** | **Evaluación de Riesgos y Cumplimiento** — Matriz de riesgo para servidor MySQL expuesto bajo NIST SP 800-30 Rev. 1 y análisis de fuga de datos y control de mínimo privilegio (`AC-6`). | NIST SP 800-30 Rev. 1, NIST CSF (`PR.DS-5`), NIST SP 800-53 (`AC-6`) | [grc-mysql-risk-assessment](https://github.com/ruedajuanjo321-pixel/grc-mysql-risk-assessment) |

---

## Certificaciones y Formación
- **Google Cybersecurity — Assets, Threats, and Vulnerabilities** (Coursera, Septiembre 2026)  
  [Verificar certificado oficial](https://coursera.org/verify/IPV19D8J7EWP)

## Habilidades Técnicas
- **Operaciones SOC / Blue Team:** Triage de alertas, análisis de IoCs (hashes, IPs, dominios), respuesta a incidentes (NIST SP 800-61), análisis de tráfico con Wireshark, VirusTotal.
- **Seguridad de Aplicaciones y Redes:** OWASP API Top 10 (BOLA/IDOR), modelado de amenazas (PASTA, diagramas de flujo de datos y árboles de ataque), control de acceso (AAA, MFA, PoLP).
- **Gobernanza, Riesgo y Cumplimiento (GRC):** Evaluación de riesgos (NIST SP 800-30), controles de seguridad (NIST CSF, NIST SP 800-53), impacto regulatorio (PHI/HIPAA).
- **Automatización:** Python 3 (manejo de archivos, validación de red, CLI, pruebas unitarias con `unittest`), Git y GitHub.
