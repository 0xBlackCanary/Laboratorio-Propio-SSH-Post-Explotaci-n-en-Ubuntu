# 🔓 Laboratorio Propio: SSH & Post-Explotación en Ubuntu

![Laboratorio Propio](https://img.shields.io/badge/Laboratorio_Propio-VirtualBox-cc44ff?style=for-the-badge)
![Ubuntu](https://img.shields.io/badge/Ubuntu_24.04-E95420?style=for-the-badge&logo=ubuntu&logoColor=white)
![Kali Linux](https://img.shields.io/badge/Kali_Linux-557C94?style=for-the-badge&logo=kalilinux&logoColor=white)
[![Version Web](https://img.shields.io/badge/Version_Web-Terminal_Operativa-1aff8c?style=for-the-badge&logo=githubpages&logoColor=black)](https://0xblackcanary.github.io/Laboratorio-Propio-SSH-Post-Explotaci-n-en-Ubuntu/)

En este laboratorio práctico simulamos un escenario completo de intrusión en entorno controlado: desde la preparación de una máquina víctima en Ubuntu 24.04 con usuarios configurados con contraseñas débiles, hasta el reconocimiento de red, ataque de fuerza bruta sobre el servicio SSH desde Kali Linux y la posterior fase de enumeración interna para buscar vías de escalada de privilegios.

> 🌐 También disponible en formato web: [Terminal operativa](https://0xblackcanary.github.io/Laboratorio-Propio-SSH-Post-Explotaci-n-en-Ubuntu/)

**Kali Linux · Ubuntu 24.04 · Nmap · Hydra · SSH · Post-Exploitation · Blue Team Logs**

---

## 📑 Contenido

1. **Preparación del Entorno Víctima (Ubuntu)** — instalación y activación de OpenSSH, verificación del servicio y lectura de logs de autenticación (`pam_unix`) desde una perspectiva Blue Team.
2. **Fase de Reconocimiento y Enumeración (Kali Linux)** — comprobación de conectividad con `ping` y escaneo completo de puertos con `nmap` (`-p- --open -sS -sC -sV --min-rate 5000`), con el desglose de cada parámetro utilizado.
3. **Fase de Explotación (Acceso Inicial)** — ataque de fuerza bruta sobre SSH con `hydra` usando el diccionario `rockyou.txt`.
4. **Post-Explotación y Enumeración Interna** — acceso por SSH con las credenciales obtenidas y enumeración local: comprobación de privilegios `sudo`, búsqueda de binarios con bit SUID activo y revisión de tareas programadas (`cron`).

---

## 🧠 Conclusión

Este laboratorio demuestra cómo una única contraseña débil expuesta en un servicio de acceso remoto como SSH permite a un atacante obtener presencia inicial dentro del sistema, incluso cuando el servidor cuenta con una configuración limpia sin vectores triviales de escalada inmediata. Para mitigar este riesgo en entornos reales es imprescindible aplicar políticas de contraseñas robustas, deshabilitar el acceso SSH mediante contraseña en favor de claves criptográficas (**SSH Keys**) y monitorizar activamente los registros de autenticación (**auth.log / sshd**).

---

## ⚠️ Aviso legal y ético

> Este contenido tiene fines **exclusivamente divulgativos y educativos**, realizado en un entorno de laboratorio propio (VirtualBox) con máquinas y usuarios creados por la autora. Aplicar estas técnicas sobre sistemas ajenos sin autorización expresa y por escrito puede constituir delito según la legislación aplicable. La autora no se hace responsable del uso indebido de esta información.

---

<p align="center"><i>[ 0xBlackCanary // NODE_ID: UNKNOWN // STATUS: OFFLINE // 2026 ]</i></p>
