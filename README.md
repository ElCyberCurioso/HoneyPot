# Custom Honeypot Stack for VPS (Plesk Compatible)

Este proyecto despliega una arquitectura de Honeypot ligera y profesional diseñada para coexistir en servidores VPS de producción (como aquellos que ejecutan Plesk), sin comprometer el rendimiento ni la seguridad del sistema principal.

El objetivo es recolectar inteligencia de amenazas (Threat Intelligence) detectando ataques de fuerza bruta, escaneos de puertos y explotación de servicios, centralizando todos los logs para su análisis en tiempo real.

## 🏗 Arquitectura

La solución utiliza **Docker** para aislar los servicios y un stack de monitorización eficiente (PLG: Promtail, Loki, Grafana) en lugar del pesado stack ELK.

### Componentes Principales:
*   **[Cowrie](https://github.com/cowrie/cowrie):** Honeypot de interacción media para SSH y Telnet. Simula un sistema de archivos UNIX y registra comandos, descargas de archivos y sesiones completas.
*   **[Dionaea](https://github.com/DinoTools/dionaea):** Honeypot de baja interacción para capturar malware y ataques a servicios de red (SMB, HTTP, FTP, MSSQL, VoIP).
*   **Promtail:** Agente ligero que recolecta los logs de los contenedores y los envía a Loki.
*   **Loki:** Sistema de agregación de logs optimizado (similar a Prometheus pero para logs).
*   **Grafana:** Plataforma de visualización para explorar datos y crear dashboards de amenazas.

## 🚀 Requisitos Previos

*   VPS con Linux (Ubuntu/Debian/CentOS).
*   Docker y Docker Compose instalados.
*   Acceso root o sudo.
*   **Importante:** Debes mover tu servicio SSH real a otro puerto (ej. 22222) antes de desplegar, para liberar el puerto 22 para el honeypot.

## 🛠 Instalación y Despliegue

1.  **Clonar el repositorio:**
    ```bash
    git clone https://github.com/tu-usuario/custom-honeypot.git
    cd custom-honeypot/honey_stack
    ```

2.  **Configurar el entorno:**
    Asegúrate de que los directorios de configuración existen (la estructura ya está incluida en el repo).

3.  **Desplegar el stack:**
    ```bash
    docker-compose up -d
    ```

4.  **Configurar Redirecciones de Red (IPTables):**
    Para que el honeypot reciba tráfico en los puertos estándar (22, 23, 445) sin exponer los contenedores directamente como root, usamos reglas NAT en el host.

    Ejecuta en el host:
    ```bash
    # Redirigir SSH (Puerto 22 host -> Puerto 2222 contenedor)
    iptables -t nat -A PREROUTING -p tcp --dport 22 -j REDIRECT --to-port 2222
    
    # Redirigir Telnet (23 -> 2223)
    iptables -t nat -A PREROUTING -p tcp --dport 23 -j REDIRECT --to-port 2223
    
    # Redirigir SMB (445 -> 445) - ¡Verificar que no esté en uso por el sistema!
    iptables -t nat -A PREROUTING -p tcp --dport 445 -j REDIRECT --to-port 445
    ```
    *Recomendación:* Instala `iptables-persistent` para mantener las reglas tras reiniciar.

## 📊 Acceso a Dashboards

*   **URL:** `http://TU_IP:3000`
*   **Usuario por defecto:** `admin`
*   **Contraseña:** `HoneyAdminSecurePass123!` (¡Cámbiala inmediatamente!)

Ve a la sección **Explore** y selecciona **Loki** como fuente de datos para empezar a consultar logs.

### Ejemplos de consultas (LogQL):
*   **Intentos de intrusión SSH:** `{job="cowrie"} |= "login attempt"`
*   **Malware capturado:** `{job="dionaea"} |= "download"`

## 🔒 Seguridad y Hardening

*   **Aislamiento:** Los servicios corren en una red Docker aislada (`honeynet`).
*   **Límites de Recursos:** Los contenedores tienen límites estrictos de CPU (0.5) y RAM (512MB) definidos en `docker-compose.yml` para evitar DoS.
*   **Anti-Pivot:** Se recomienda bloquear el tráfico saliente desde la red de Docker hacia puertos sensibles (como SMTP puerto 25) para evitar que tu VPS sea usado para spam.

## 📂 Estructura del Proyecto

```
honey_stack/
├── cowrie/
│   └── etc/
│       └── cowrie.cfg       # Configuración de Cowrie
├── grafana/
│   └── provisioning/        # Provisionamiento automático de Datasources
├── promtail/
│   └── config.yaml          # Configuración de recolección de logs
└── docker-compose.yml       # Definición del stack completo
```

## ⚠️ Disclaimer

Este software es para fines educativos y de investigación. Ejecutar un honeypot conlleva riesgos. Asegúrate de monitorearlo regularmente y mantener el sistema host actualizado. El autor no se hace responsable del mal uso o daños derivados de su implementación.
