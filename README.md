# 🚘 DemoTrak · Plataforma de Trazabilidad y Gestión de Flotas Demo

![Python](https://shields.io)
![FastAPI](https://shields.io)
![PostgreSQL](https://shields.io)
![Streamlit](https://shields.io)
![Docker](https://shields.io)
![n8n](https://shields.io)
![Nginx](https://shields.io)

Plataforma integral para auditar, controlar y automatizar el ciclo de vida de vehículos de demostración en redes de concesionarios. Combina telemetría GPS, lectura automatizada de infracciones de tránsito, integración con sistemas DMS y un registro de auditoría inmutable.

> 🎓 **Contexto Académico & Propiedad:** Proyecto desarrollado íntegramente por **Verónica Luciana Franceschini** como Trabajo Final de Graduación para la *Licenciatura en Informática* (Universidad Siglo 21). Todos los registros incluidos son sintéticos en cumplimiento con la Ley 25.326 de Protección de Datos Personales.

---

## ✨ Capacidades Principales

* **🔐 Control de Acceso y Sincronización DMS:** Gestión de roles granulares (8 perfiles operativos y gerenciales) sincronizados con el directorio de empleados de un DMS simulado, incluyendo bloqueo automático ante bajas laborales.
* **🔄 Motor de Estados y Usos:** Trazabilidad completa para pruebas de manejo comerciales, préstamos por garantía de posventa y movimientos internos entre sucursales.
* **🤖 Circuito Automatizado de Infracciones (n8n):** Recepción de correos con actas adjuntas, procesamiento y extracción de datos mediante flujos en **n8n**, y asignación directa en bandeja de gestión.
* **📍 Telemetría GPS y Alertas:** Monitoreo en tiempo real sobre posiciones simuladas con **Traccar**, tableros operativos y alertas preventivas por desvíos o vencimientos.
* **🛡️ Auditoría Inmutable y Respaldos:** Registro histórico protegido contra alteraciones y copias de seguridad diarias automatizadas con rotación de 7 días.

---

## 🏗️ Arquitectura del Sistema

El ecosistema se despliega como un **monolito modular contenerizado** detrás de un proxy inverso **Nginx** con terminación TLS/HTTPS, orquestando 7 servicios independientes:

```text
                    ┌──────────────────────────────┐
                    │      Nginx (HTTPS / TLS)     │
                    └──────────────┬───────────────┘
                   ┌───────────────┴───────────────┐
                   ▼                               ▼
     ┌───────────────────────────┐   ┌───────────────────────────┐
     │   Frontend (Streamlit)    │   │    Backend API (FastAPI)  │
     │   UI Multi-rol / DarkMode │   │  Lógica de Negocio & Auth │
     └───────────────────────────┘   └─────────────┬─────────────┘
                                                   │
       ┌───────────────────┬───────────────────────┼───────────────────┐
       ▼                   ▼                       ▼                   ▼
┌─────────────┐     ┌─────────────┐         ┌─────────────┐     ┌─────────────┐
│ PostgreSQL  │     │     n8n     │         │   Traccar   │     │ DMS & Mail  │
│ 16 (Audit)  │     │ (Workflows) │         │ (GPS Mock)  │     │ (GreenMail) │
└─────────────┘     └─────────────┘         └─────────────┘     └─────────────┘
```

### Decisiones de Seguridad e Ingeniería
* **Inmutabilidad de doble capa en PostgreSQL:** La tabla de eventos históricos (`evento_unidad`) está blindada mediante un trigger `BEFORE UPDATE OR DELETE` que bloquea cualquier intento de alteración. Además, la API opera con un usuario restringido (`demo_app`) que solo posee permisos `SELECT` e `INSERT`, aislando el rol propietario (`demo_migraciones`) exclusivamente para migraciones.
* **Backups automatizados con verificación:** Un contenedor dedicado ejecuta diariamente (23:30 hs) un volcado de base de datos (`pg_dump`) empaquetado junto a los PDFs de infracciones en formato `.tar.gz`, reteniendo las últimas 7 versiones y notificando el estado por correo interno.

---

## 🚀 Despliegue Rápido

Cloná el repositorio (o descargalo desde **Code → Download ZIP**):

```bash
git clone https://github.com
cd DemoTrak-demo
```

### Entorno Linux / macOS
*Requisitos: Docker Engine 24+, Docker Compose v2, `make` y `bash`.*

```bash
cp .env.example .env   # Opcional: 'make demo' lo genera automáticamente
make demo              # Construye contenedores, aplica migraciones, siembra datos y genera actas
```

### Entorno Windows (PowerShell)
*Requisito: Docker Desktop activo.*

```powershell
powershell -ExecutionPolicy Bypass -File scripts\demo.ps1
```

> ⏱️ **Nota:** El primer arranque compila las imágenes y siembra los datos iniciales, por lo que demora algunos minutos. Asegurate de tener libres los puertos `80` y `443`. Para levantar instancias paralelas sin colisionar volúmenes, modificá `COMPOSE_PROJECT_NAME` en el archivo `.env`.

---

## 🌐 Accesos y Servicios Desplegados

* **Aplicación Principal (Web):** `https://localhost` *(aceptar certificado autofirmado en el primer acceso)*
* **Documentación API (Swagger):** `https://localhost/api/v1/docs`
* **Estado del Servicio (Healthcheck):** `https://localhost/api/v1/salud`
* **Orquestador de Flujos (n8n):** `http://localhost:5678`
* **Servidor GPS (Traccar):** `http://localhost:8082`

### Comandos útiles del `Makefile`
* `make up` / `make down`: Inicia o detiene los servicios.
* `make reset`: Elimina volúmenes y reinicia el entorno desde cero.
* `make test`: Ejecuta la suite de pruebas automatizadas (`pytest`).
* `make respaldo`: Fuerza una copia de seguridad inmediata.
* `make capturas`: Genera capturas automáticas de las pantallas en modo claro u oscuro (`CAPTURAS_TEMA=oscuro make capturas`).

---

## 🔑 Credenciales de Prueba (`ENTORNO=demo`)

Estas cuentas se crean únicamente cuando `ENTORNO=demo` está activo; en producción la carga semilla queda deshabilitada.

<details>
<summary><b>👉 Hacer clic para desplegar usuarios y contraseñas de prueba</b></summary>
<br>

* **Administrador:** `admin@demo.local` · `DemoAdmin2026!`
* **Gerencia:** `gerencia@demo.local` · `DemoGerencia2026!`
* **Marketing y Ventas:** `mkt@demo.local` · `DemoMkt2026!`
* **Asesor (Formosa):** `asesor@demo.local` · `DemoAsesor2026!`
* **Asesor (Casa Central):** `asesor.central@demo.local` · `DemoCentral2026!`
* **Asesor (Sáenz Peña):** `asesor.saenz@demo.local` · `DemoSaenz2026!`
* **Posventa:** `posventa@demo.local` · `DemoPosventa2026!`
* **Administración:** `administracion.usuario@demo.local` · `DemoAdministracion2026!`
* **Integración n8n:** `tecnico-n8n@demo.local` *(Autenticación por API Key en cabecera)*
* **Usuario dado de baja (DMS):** `baja@demo.local` *(Para validar bloqueo de acceso)*

</details>

---

## 📚 Documentación Técnica Adicional

El repositorio incluye documentación detallada sobre arquitectura y operación en la carpeta [`docs/`](docs/):

* [`INSTRUCTIVO_DemoTrak.pdf`](INSTRUCTIVO_DemoTrak.pdf): Manual completo de instalación y guía paso a paso por pantalla.
* [`docs/especificacion.md`](docs/especificacion.md): Especificación funcional y arquitectura detallada.
* [`docs/decisiones.md`](docs/decisiones.md): Registro de decisiones técnicas (ADR).
* [`docs/guion_demo.md`](docs/guion_demo.md) y [`docs/navegacion.md`](docs/navegacion.md): Recorrido guiado para demostraciones.

---

## 👩‍💻 Autoría

Desarrollado por **Verónica L. Franceschini** ([@VFranceschini-Dev](https://github.com/VFranceschini-Dev)) bajo la marca **Aditron Tech**.  
📧 `aditron.tech@gmail.com` · 📸 Instagram: [@aditron.tech](https://instagram.com)

© Aditron Tech. Todos los derechos reservados.



