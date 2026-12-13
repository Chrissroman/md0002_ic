# MD002_IC - Master en Data Science

## 📚 Descripción

Repositorio de la asignatura **MD002 - Infraestructuras de Computación** del Máster Universitario en Data Science (MUDS) La Salle - URL. Este repositorio contiene los entregables de la asignatura y el registro de su avance.

Objetivo de la asignatura: conocer las tecnologías e infraestructuras de adquisición de datos, transmisión y cálculo (e-infraestructuras, redes, cloud y sistemas distribuidos), y controlar sistemas de virtualización, orquestadores de contenedores y servicios de datos en plataformas cloud.

## 📋 Nomenclatura de Archivos

Los archivos en este repositorio siguen una nomenclatura específica:

- **E{n}**: Entregable {n}
- **S{n}T{m}**: Sesión {n}, Tarea {m} (referencia para las tareas que se resuelvan en el futuro)

Los archivos fuente de cada entregable se agrupan en `deliverables/e{nn}/`.

**Documento entregado a plataforma**: `[AAMMDD]_[login].docx`

**Ejemplo**: `261122_christian.roman.docx`
- Entregable 1
- Fecha: 22 de noviembre de 2026
- Login: christian.roman

## 📁 Estructura del Repositorio

```
md002_ic/
│
├── deliverables/                                   # Archivos fuente por entregable
│   ├── e01/
│   │   └── 261122_christian.roman.docx             # E01 - VM Fedora + Apache
│   └── e02/
│       ├── Dockerfile                              # Fedora + Apache
│       ├── docker-compose.yml                      # Construcción y ejecución
│       ├── html/index.html                         # Página web
│       ├── README.md                               # Instrucciones de uso
│       └── versions.md                             # Versiones del entorno
│
├── figures/                                        # Capturas y diagramas generados
│
├── tasks/                                          # Tareas de sesión (S{n}T{m})
│   └── S4T2_docker_httpd/                          # Apache httpd en Docker (Dockerfile + HTML)
│
├── submissions/                                    # Archivos enviados a plataforma
│   └── 261122_christian.roman.docx                # E01 enviado
│
├── .gitignore
└── README.md                                       # Este archivo
```

Diferencias respecto a `md004_ha_dv`: no hay `data/` ni `notebooks/` (la asignatura no trabaja con datasets ni notebooks) ni `requirements.txt` (sin dependencias de Python). Tampoco hay carpeta para modelos de Power BI.

Las tareas de cada sesión se resuelven en Notion; solo las que generan artefactos (código, Dockerfile, etc.) viven en tasks/S{n}T{m}_nombre/.

## 🗂️ Contenido de la Asignatura

| Tema | Sesión | Contenido |
|------|--------|-----------|
| 1. Computación y Virtualización | S1 | Computación en el siglo XX, networking (modelo OSI/TCP-IP) y direccionamiento IP (CIDR) |
| | S2 | Virtualización: evolución, casos de uso, tipos y ejemplo con Oracle VirtualBox |
| | S3 | Evolución del Data Center, tipos y TIER, IaaS/PaaS/SaaS |
| 2. Contenedores, Microservicios y Orquestadores | S4 | Contenedores: Docker, Podman, Build, Registry, Hub, Compose |
| | S5 | Microservicios y orquestación: Kubernetes |
| | S6 | Hyperscalers: servicios básicos de cómputo, almacenamiento y red (AWS) |
| 3. Servicios de Datos en la Nube | S7 | Bases de datos y Data Warehouse |
| | S8 | Data pipes, AI y ML en cloud, casos de uso |

## 📦 Entregables

### E01 - VM Fedora + Apache ✅

Primer entregable de la asignatura, enviado a plataforma (eStudy).

**Estado**: ✅ Calificación: **10/10**

**Objetivo**: desarrollar una máquina virtual con sistema operativo Linux y un servidor HTTP Apache.

**Contenido del documento** (máx. 2 páginas, siguiendo el índice del enunciado):
- Punto de partida
- Resumen de la instalación
- Funcionalidades, ventajas e inconvenientes
- Problemas y soluciones
- Conclusiones

**Entorno**:
- Anfitrión: Windows 11 Home con VirtualBox 7.2.22
- Invitado: VM Fedora (2 vCPU, 2-4 GB RAM, disco dinámico 20-25 GB)
- Servidor web: Apache (`httpd`)
- Red: NAT con reenvío de puertos 8080 → 80

**Problemas documentados**:
- Falta de redirección de puertos al servicio HTML de la VM
- `NET::ERR_CERT_AUTHORITY_INVALID`: certificado SSL no firmado por una CA

**Pruebas de validación**: arranque de la VM con red y `dnf`; `curl http://localhost` dentro de la VM; acceso extremo a extremo desde Windows en `http://localhost:8080`.

**Formatos disponibles**:
- 📄 Documento fuente: `deliverables/e01/261122_christian.roman.docx`
- 📄 Documento enviado: `submissions/261122_christian.roman.docx`

**Fecha de envío**: 22 de noviembre de 2026

### E02 - Contenedores y Orquestadores 🚧

En desarrollo. El servidor Apache y su configuración Docker están en `deliverables/e02/`; el plan de desarrollo está en Notion (Sesión 6, Tema 2).

Instrucciones para ejecutar el servidor: [README de E02](deliverables/e02/README.md).

### E03 - Servicios de Datos en la Nube 🔜

Plan de desarrollo en Notion (Sesión 8, Tema 3). Pendiente.

## 👤 Autor

**Christian Román Marín**
- Estudiante del Master Universitario en Data Science (MUDS) La Salle - URL
- Asignatura: MD002 - Infraestructuras de Computación

## 🚦 Estado del Proyecto

| Entregable | Estado | Fecha Envío | Evaluación |
|------------|--------|-------------|------------|
| E01 - VM Fedora + Apache | ✅ Enviado | 22/11/2026 | ✅ 10/10 |
| E02 - Contenedores y Orquestadores | 🚧 En desarrollo | - | - |
| E03 - Servicios de Datos en la Nube | 🔜 Próximo | - | - |

Media actual: **10/10** *(E01: 10)*

## 📅 Historial de Actualizaciones

- **02/11/2026**: Repositorio inicial creado con la estructura del E01
- **22/11/2026**: E01 - Documento redactado (`261122_christian.roman.docx`)
- **28/11/2026**: E01 calificado con **10/10**
- **28/11/2026**: Reestructuración del repositorio según `md004_ha_dv`: carpetas `deliverables/`, `figures/` y `submissions/`; README reescrito
- **28/11/2026**: S4T2 - Apache httpd en Docker con el HTML del E01 (tasks/S4T2_docker_httpd/)

## 📝 Notas

- Material de estudio, resúmenes y tareas de cada sesión viven en Notion (página "Infraestructuras de computación").
- La carpeta `submissions/` contiene los archivos enviados oficialmente a plataforma académica.
- No se versionan `cache/`, `evidence/`, `state/` ni logs (ver `.gitignore`).
- ✅ E01 completado, enviado y calificado con **10/10**

---

**Repositorio**: `md002_ic` (local, WSL Ubuntu)

**Licencia**: Uso académico
