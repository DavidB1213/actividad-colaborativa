## Actividad colaborativa – El Arsenal de un Analista

En el marco de la actividad colaborativa *El Arsenal de un Analista*, se ha desarrollado el presente informe técnico con el objetivo de servir como un recurso práctico, realista y profesional para analistas de ciberseguridad, orientado a la identificación, análisis y explotación de vulnerabilidades en un entorno controlado.

Para esta actividad, se ha optado por elaborar una **guía completa de documentación de una prueba de penetración**, mostrando de forma estructurada todas sus fases: descubrimiento de red, enumeración de servicios, análisis de vulnerabilidades, explotación y post-explotación. El informe no se limita a describir herramientas de manera teórica, sino que documenta su **aplicación real en un caso práctico**, utilizando distintas herramientas del arsenal habitual de un analista de seguridad.

El entorno de pruebas está compuesto por una máquina atacante **Kali Linux** y una máquina vulnerable **VulnOSv2**, desplegadas en un laboratorio local mediante VirtualBox. A lo largo del desarrollo se emplean herramientas ampliamente utilizadas en el ámbito profesional, como **Nmap, Droopescan, Searchsploit y Metasploit**, integrándolas dentro de una metodología coherente de análisis de vulnerabilidades.

Este recurso está diseñado no solo para consolidar el conocimiento adquirido, sino también para **compartirlo con otros analistas**, sirviendo como guía de referencia, material de apoyo para compañeros. La documentación presentada refleja un enfoque práctico, reproducible y orientado al mundo real, tal y como se espera en entornos de trabajo colaborativos y equipos de seguridad ofensiva.



#  Informe de Prueba de Penetración – VulnOSv2 (Drupal)


##  Resumen Ejecutivo

Durante el proceso de evaluación de seguridad se identificaron **vulnerabilidades críticas** que permitieron:

* Compromiso completo de la aplicación web
* Ejecución remota de comandos
* Obtención de una shell interactiva
* Acceso al sistema operativo como usuario `www-data`
* Exposición de credenciales internas
* Identificación de múltiples vectores de escalada de privilegios

El sistema evaluado presenta **software obsoleto**, **configuraciones inseguras** y **falta de controles básicos**, lo que permite a un atacante comprometer completamente el servidor.

**Nivel de riesgo global:**  **CRÍTICO**

##  Información General

- **Nombre del proyecto:** Activated Collaborative – Pentesting Lab
- **Tipo de prueba:** Caja Negra (Black Box)
- **Entorno:** Laboratorio controlado
- **Máquina atacante:** Kali Linux
- **Máquina objetivo:** VulnOSv2
- **IP objetivo:** 10.0.2.7
- **Tester:** David Bravo
- **Fecha:** Enero 2026

---

##  Objetivo

El objetivo de esta actividad es documentar de forma estructurada y profesional una **prueba de penetración completa**, cubriendo todas sus fases, utilizando diferentes herramientas de seguridad ofensiva para identificar, explotar y analizar vulnerabilidades en un sistema vulnerable.

---

##  Metodología

Se siguió una metodología estándar de pentesting:

1. Descubrimiento de red
2. Enumeración de servicios
3. Enumeración web
4. Identificación de vulnerabilidades
5. Explotación
6. Post-explotación
7. Análisis de impacto
8. Recomendaciones

---

##  Fase 1 – Descubrimiento de Red

### Herramienta
- **Nmap**

### Comando utilizado
```
nmap -sn -n 10.0.2.0/24
```

![Descubrimiento](imagenes/Descubrimiento.png)


### Resultado

Mediante un escaneo de descubrimiento (`-sn`) se identificaron **tres hosts activos** dentro de la red `10.0.2.0/24`.

Tras el análisis de las direcciones IP activas, se determinó que la **máquina objetivo VulnOSv2** corresponde a la IP:

```
10.0.2.7
```

---

##  Fase 2 – Enumeración de Servicios

### Herramienta

* **Nmap**

### Comando utilizado

```bash
nmap -sS -sV -O -p- -sC -T4 -v -oN nmap_escaneo.txt 10.0.2.7
```

### Alcance del escaneo

* Escaneo completo de puertos (`-p-`)
* Detección de servicios y versiones (`-sV`)
* Detección de sistema operativo (`-O`)
* Ejecución de scripts NSE (`-sC`)
* Escaneo sigiloso SYN (`-sS`)

![Descubrimiento](imagenes/Enumera.png)
### Servicios detectados

| Puerto | Servicio | Descripción               |
| ------ | -------- | ------------------------- |
| 22     | SSH      | Servicio de acceso remoto |
| 80     | HTTP     | Servidor web Apache       |
| 6667   | IRC      | Servicio de mensajería    |

### Identificación del servicio web

* **Servidor:** Apache 2.4.7
* **Sistema operativo:** Ubuntu
* **Aplicación expuesta:** VulnOSv2

 **Conclusión:**
El servicio web en el puerto 80 representa la **principal superficie de ataque**.

---

##  Fase 3 – Enumeración Web (Puerto 80)

### Inspección manual

```bash
firefox http://10.0.2.7
```
![Descubrimiento](imagenes/web.png)

Durante la inspección manual se identificó que la aplicación web está desarrollada sobre el CMS **Drupal**.

![Descubrimiento](imagenes/web2.png)
---

### Enumeración del CMS

#### Herramienta

* **Droopescan**

#### Comando utilizado

```bash
droopescan scan drupal -u http://10.0.2.7
```

#### Resultados de Droopescan

* ✔ CMS confirmado: **Drupal**
* ✔ Rama detectada: **Drupal 7.x**
* ✔ Versiones posibles:

  * 7.22
  * 7.23
  * 7.24
  * 7.25
  * 7.26

---

##  Fase 4 – Identificación de Vulnerabilidades

### Búsqueda de exploits

```bash
searchsploit drupal 7
```
![Descubrimiento](imagenes/search.png)

### Vulnerabilidad crítica identificada

* **Nombre:** Drupalgeddon / Drupalgeddon2
* **CVE:** CVE-2018-7600
* **Tipo:** Remote Code Execution (RCE)
* **Autenticación requerida:** No
* **Impacto:** Ejecución remota de comandos

 Todas las versiones identificadas (7.22 – 7.26) son **vulnerables** a este exploit.

---

##  Fase 5 – Explotación

### Herramienta

* **Metasploit Framework**

### Método de explotación

Se utilizó un **módulo de Metasploit para Drupalgeddon**, logrando la ejecución remota de código y obteniendo una sesión **Meterpreter**.

![Descubrimiento](imagenes/drupal.png)
---

##  Fase 6 – Post-Explotación

### Información del sistema

Comando:

```bash
sysinfo
```

Resultado:

```text
Computer        : VulnOSv2
OS              : Linux VulnOSv2 3.13.0-24-generic
Architecture    : i686
System Language : C
Meterpreter     : php/linux
```

---

### Obtención de shell interactiva

```bash
shell
python -c 'import pty;pty.spawn("/bin/bash")'
export SHELL=/bin/bash
```
![Descubrimiento](imagenes/shell.png)

Usuario comprometido:

```text
www-data
```

---

### Información del sistema operativo

```bash
cat /etc/*release
```

Resultado:

```text
Ubuntu 14.04.4 LTS (Trusty Tahr)
```

 **Sistema operativo obsoleto y sin soporte**, altamente vulnerable.

---

### Directorio de la aplicación web

```bash
cd /var/www/html/jabc
ls
```

Contenido relevante:

```text
index.php
install.php
cron.php
xmlrpc.php
modules/
sites/
themes/
```

 Confirma la instalación completa de **Drupal** en el servidor.

---

##  Impacto de Seguridad

Un atacante podría:

* Ejecutar comandos arbitrarios sin autenticación
* Comprometer completamente el servidor web
* Acceder a configuraciones sensibles
* Escalar privilegios mediante exploits locales
* Usar el servidor como punto de pivotaje

**Nivel de riesgo:**  **CRÍTICO**

---

##  Recomendaciones

### Inmediatas

* Actualizar o reinstalar el sistema operativo
* Actualizar Drupal a una versión soportada
* Eliminar servicios innecesarios
* Aplicar control de permisos adecuado

### A mediano plazo

* Auditorías periódicas de seguridad
* Escaneo de vulnerabilidades automatizado
* Monitoreo de integridad del sistema

---

##  Conclusión

La máquina VulnOSv2 presenta **vulnerabilidades críticas explotables de forma remota**, que permiten el **compromiso total del sistema**.
El uso de software obsoleto y la falta de mantenimiento convierten este entorno en un objetivo trivial para un atacante.

 **Este sistema no es seguro para un entorno de producción.**

---

##  Autor

**David Bravo**
Pentesting | Ciberseguridad | Ethical Hacking
Laboratorio educativo

