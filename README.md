# UQDelivery

Aplicación web de gestión de envíos y entregas de paquetes en entorno urbano.
Proyecto de Ingeniería de Sistemas · Universidad del Quindío.

- **Back:** Spring Boot 4 (Java 21, Gradle) · API REST en `backend/`
- **Front:** Angular 22 + Angular Material · SPA en `frontend/`
- **Base de datos:** PostgreSQL 17 con Docker Compose

Las decisiones del proyecto (arquitectura, reglas de negocio, forma de trabajo) están en [CLAUDE.md](CLAUDE.md).

## Qué hace la aplicación

UQDelivery es un proyecto de equipo para gestionar envíos urbanos. Los remitentes consultan tarifas y solicitan envíos, los repartidores gestionan las entregas y los administradores configuran las tarifas. La interfaz de Angular consume la API REST de Spring Boot y la aplicación guarda los datos en PostgreSQL.

## Requisitos

- Java 21
- Node.js 24 y npm
- Docker Desktop (para PostgreSQL)

## Cómo levantar todo en local

### 1. Variables de entorno (una sola vez)

En la raíz del repo:

```bash
cp .env.example .env
```

Los valores del ejemplo ya sirven en local. Si tienes otro PostgreSQL instalado y ocupa el puerto 5432,
cambia `POSTGRES_PORT=5433` en tu `.env`.

### 2. Base de datos

En la raíz del repo:

```bash
docker compose up -d
```

### 3. Back

Abre la carpeta `backend/` en IntelliJ (no la raíz del repo) o, desde una terminal:

```bash
cd backend
./gradlew bootRun
```

En Windows (PowerShell): `.\gradlew.bat bootRun`.

- API: <http://localhost:8080/api>
- Comprobar que responde: <http://localhost:8080/api/health>
- Swagger UI: <http://localhost:8080/swagger-ui.html>

**Cada vez que arranca, el back borra y crea la base desde cero** y carga los datos de prueba de
`backend/src/main/resources/data.sql`. Lo que guardes mientras la app corre se pierde al reiniciarla.

El entorno local carga usuarios de prueba. Configura los datos de acceso de los perfiles que necesites antes de iniciar sesión.

También trae la configuración de tarifas y un envío en cada estado.

### 4. Front

```bash
cd frontend
npm install
ng serve
```

Abrir <http://localhost:4200> e iniciar sesión con uno de los usuarios de prueba (el back tiene que estar
encendido).

## Pruebas

```bash
cd backend
./gradlew test
```

## Documentación

| Documento | Qué tiene |
|---|---|
| [CLAUDE.md](CLAUDE.md) | Fuente de verdad: decisiones, reglas de negocio, endpoints, forma de trabajo |
| [docs/arquitectura.md](docs/arquitectura.md) | Cómo está organizado el back y el front, explicado para quien no conoce Angular |
| [docs/guia-historias.md](docs/guia-historias.md) | Qué archivos crea y toca cada historia, y cómo no pisarse |
| [docs/api.md](docs/api.md) | Contrato de cada endpoint (request, response y errores) |
| [docs/general/modelo-datos/diagrama-er.md](docs/general/modelo-datos/diagrama-er.md) | Diagrama entidad-relación (Sprint 1 y completo) |
| [docs/general/](docs/general/) | Diagramas generales del documento de arquitectura (modelo 4+1), en PNG y draw.io: [casos de uso](docs/general/casos-de-uso/Diagrama%20de%20casos%20de%20uso.png), [clases de dominio](docs/general/clases/G2-clases.png), [paquetes](docs/general/paquetes/G7-paquetes.png), [componentes](docs/general/componentes/G6-componentes.png) y [despliegue](docs/general/despliegue/G8-despliegue.png) |
| [docs/despliegue.md](docs/despliegue.md) | Cómo está desplegada la app (Neon, Render, Vercel) y cómo crear el despliegue paso a paso |



Los criterios de validación de cada historia están en su tarjeta de Trello.

## Forma de trabajo

- Una rama por historia: `feature/HU-0X-descripcion`, desde `main`, y Pull Request a `main`.
- Commits: `feat: ...`, `fix: ...`, `chore: ...`, `docs: ...`.
- Detalles en la sección 6 de [CLAUDE.md](CLAUDE.md).
