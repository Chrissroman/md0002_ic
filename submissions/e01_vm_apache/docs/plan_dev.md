# Plan de desarrollo v2 — VirtualBox + Fedora + Apache (con automatización)

**Alcance:** VirtualBox + VM Fedora + Apache (httpd) + pruebas de validación + documento de 2 páginas.
**Cambio respecto a v1:** el montaje se hace con un script propio en Python que orquesta `VBoxManage`, un kickstart y SSH. El montaje manual por interfaz queda como plan B.
**Esfuerzo estimado:** 3–4 h (≈1 h de script, ≈30 min de ejecución desatendida, ≈1 h de documento, ≈30 min de margen).
**Anfitrión:** Windows 11 Home, VirtualBox 7.2.22 ya instalado.

## Decisión de diseño
- Script propio en Python + `VBoxManage` (no Vagrant): cada paso es visible y citable en el documento (apartados 2 y 3).
- El script es un **anexo reproducible**. El razonamiento sigue en el documento, porque la rúbrica puntúa comprensión y razonamiento.
- [Suposición] Hay que confirmar que el enunciado no exige instalar a mano. Si lo exige, se hace la Fase 2B (manual) y el script queda como extra.

## Fase 0 — Preparación (15 min)
- [ ] Virtualización (VT-x / AMD-V) activa en BIOS/UEFI.
- [ ] Windows 11 Home: revisar Hyper-V / WSL2 / Plataforma de hipervisor. Es el riesgo principal. Anotar el resultado para el apartado 4.
- [ ] Reservar ≥ 25 GB de disco y 2–4 GB de RAM libres.
- [ ] Confirmar VirtualBox: `VBoxManage --version` → 7.2.22 (anotar para el apartado 1).
- [ ] Carpeta de evidencias creada (`evidencias/`).

## Fase 1 — Hipervisor (5 min)
- [ ] VirtualBox ya instalado: no se reinstala.
- [ ] Captura de Ayuda → Acerca de y de la salida de `VBoxManage --version`.

## Fase 2A — Automatización con script (principal, ≈1 h escribir + 20–30 min ejecutar)
Módulos del script (Python, un solo CLI que encadena las fases):
1. **Preflight del anfitrión:** VirtualBox, espacio en disco, Hyper-V.
2. **ISO de Fedora:** descarga desde el `releases.json` oficial y verificación SHA-256.
3. **VM con `VBoxManage`:**
   - `createvm` (Linux/Fedora 64), `modifyvm` (2 vCPU, 2–4 GB RAM)
   - `createmedium` (disco dinámico de 20–25 GB), `storagectl` / `storageattach`
   - NAT con `--nat-pf1=` (anfitrión 8080 → invitado 80 y 2222 → 22)
4. **Instalación desatendida:** kickstart propio (usuario no root con sudo, hostname identificable, SSH activo).
5. **Apache por SSH:** `dnf install httpd`, `systemctl enable --now httpd`, `firewall-cmd`, `index.html` propio.
6. **Evidencias:** registro con fecha y salida de cada paso.

- [ ] Probar cada módulo por separado antes de ejecutar todo.
- [ ] Ejecución completa y desatendida (10–20 min de instalación; es normal).

## Fase 2B — Plan B manual (solo si falla la automatización o el enunciado lo exige)
- [ ] Crear la VM por la interfaz: Linux/Fedora 64-bit, 2 vCPU, 2–4 GB, disco 20–25 GB.
- [ ] NAT con reenvío de puertos 8080 → 80.
- [ ] Instalar desde la ISO, actualizar y anotar versión de Fedora y kernel.

## Fase 3 — Apache (15 min; la ejecuta el script)
```bash
sudo dnf install -y httpd
sudo systemctl enable --now httpd
sudo firewall-cmd --permanent --add-service=http
sudo firewall-cmd --reload
```
- [ ] `systemctl status httpd` en estado active (running).
- [ ] `index.html` propio en `/var/www/html` (nombre + fecha).

## Fase 4 — Validación (15 min)
- [ ] Prueba 1: la VM arranca, tiene red y `dnf` funciona.
- [ ] Prueba 2: `curl http://localhost` devuelve la página propia (dentro de la VM).
- [ ] Prueba 3: desde Windows, `http://localhost:8080` muestra la página.
- [ ] Prueba 4 (nueva): repetir el script desde cero en una VM limpia para demostrar la reproducibilidad. Es opcional y cuesta unos 30 min.

## Fase 5 — Documento (máx. 2 páginas) (60 min)
- [ ] Seguir exactamente el índice del enunciado.
- [ ] 2–3 capturas pequeñas.
- [ ] Código del script como anexo o enlace, **fuera** del límite de 2 páginas si el enunciado lo permite. Si no, citar solo 3–4 comandos clave.
- [ ] Nombre de archivo: `[AAMMDD]_[login].docx`; subir en eStudy.

## Mapa índice → contenido (actualizado)
1. **Punto de partida:** VirtualBox, Fedora, Apache, versiones y anfitrión. Añadir el objetivo: *montar el entorno de forma reproducible*.
2. **Resumen de la instalación (Hipervisor / Linux / Apache):** parámetros de la VM, comandos `VBoxManage` principales y el kickstart. Una línea explicando por qué se automatizó.
3. **Funcionalidades, ventajas e inconvenientes:**
   - Apache: contenido estático/dinámico, virtual hosts, módulos, TLS.
   - VM: aislamiento, snapshots, reproducibilidad frente a sobrecarga.
   - **Nuevo:** ventajas y límites de la automatización. Gana repetibilidad (infraestructura como código, línea con IaaS); pierde esfuerzo inicial y depende de versiones de VirtualBox y Fedora.
4. **Problemas y soluciones:** los reales (Hyper-V/VT-x, red NAT, firewalld, SELinux). Añadir los del script: sintaxis de `VBoxManage` 7.2 (`--opcion=valor`), formato del kickstart en el Anaconda actual, espera a que SSH esté disponible.
5. **Conclusiones:** relación con IaaS y responsabilidad por capas (Sesión 3); la automatización como paso hacia infraestructura como código.

## Capturas
- Ajustes de la VM en VirtualBox (CPU, RAM, disco, red).
- Salida del script (resumen de fases en verde).
- `cat /etc/fedora-release` y `systemctl status httpd`.
- Navegador de Windows en `localhost:8080`.

## Riesgos
| Riesgo | Mitigación |
|---|---|
| Hyper-V/WSL2 en conflicto con VirtualBox | Comprobar en la Fase 0; desactivar y anotarlo |
| Kickstart incompatible con el Anaconda de la versión elegida | Probar el kickstart aislado; Fase 2B como plan B |
| Descarga de la ISO caída (`dl.fedoraproject.org` ha devuelto 500) | Usar `releases.json` o un mirror; guardar el SHA-256 |
| El enunciado exige instalación manual | Fase 2B; el script queda como valor añadido |
| El script consume más tiempo que el montaje manual | Límite de 1 h; si se supera, pasar a la Fase 2B |

## Rúbrica
- **Comprensión (2,5) y razonamiento (2,5):** justificar NAT + reenvío de puertos y la elección de script propio frente a Vagrant.
- **Objetivos y metodología (1,5):** objetivo explícito y orden de fases.
- **Conceptos teóricos (2):** virtualización, IaaS, infraestructura como código, responsabilidad por capas.
- **Redacción (1,5):** índice exacto, terminología correcta, ≤ 2 páginas.
