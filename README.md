<div align="center">

<img src="./assets/banner.svg" alt="Cristián Zúñiga — full stack · microservices · AI / RAG" width="100%"/>

<br/>

### DESARROLLADOR FULL STACK · MICROSERVICIOS · IA / RAG

**Construyo productos de punta a punta: del requisito al despliegue, con código que otros pueden mantener.**

<br/>

<!-- TODO: reemplazar la URL de LinkedIn por tu perfil -->
<a href="https://github.com/Ragnarsss"><img src="./assets/y2k/buttons/github.svg" alt="GitHub: Ragnarsss" height="44"/></a><a href="https://www.linkedin.com/"><img src="./assets/y2k/buttons/linkedin.svg" alt="LinkedIn" height="44"/></a><a href="https://barber-royce.vercel.app"><img src="./assets/y2k/buttons/barberia-royce.svg" alt="Barbería Royce, en producción" height="44"/></a><a href="https://deotroplaneta.cl"><img src="./assets/y2k/buttons/deotroplaneta.svg" alt="deotroplaneta.cl, en producción" height="44"/></a>

</div>

<img src="./assets/y2k/spectrum.svg" alt="" width="100%"/>

<img src="./assets/y2k/headers/01-sobre-mi.svg" alt="01 / Sobre mí" width="100%"/>

<img src="./assets/y2k/player-card.svg" alt="Ficha de jugador de Cristián Zúñiga: clase full stack, build NestJS, React, C# y .NET y RAG, 869 contribuciones en el último año y sus logros" width="100%"/>

Me gusta trabajar en todo el camino de un producto: **entender qué necesita el usuario, decidir la arquitectura, construirlo y dejarlo en producción**. He hecho proyectos para clientes reales, en prácticas profesionales y en equipos de varias personas, en web, móvil y backend.

<br/>

<img src="./assets/y2k/headers/02-stack.svg" alt="02 / Stack" width="100%"/>

<img src="./assets/y2k/stack.svg" alt="Stack, lenguajes y frameworks. Lenguajes: TypeScript, JavaScript, C#, Python, Rust. Front y móvil: React, Next.js, Vite, Tailwind CSS, React Native, Expo. Backend: Node.js, NestJS, ASP.NET Core, FastAPI, TypeORM." width="100%"/>

<img src="./assets/y2k/tools.svg" alt="Tecnologías y herramientas. Datos y colas: PostgreSQL, MongoDB, Redis, RabbitMQ. IA y RAG: Qdrant, Ollama, API de Claude, Gemini. Infra y cloud: Docker, AWS, Vercel, GitHub Actions. Calidad y observabilidad: Vitest, Jest, Playwright, Prometheus, Grafana." width="100%"/>

<br/>

<img src="./assets/y2k/headers/03-proyectos.svg" alt="03 / Proyectos" width="100%"/>

<img src="./assets/y2k/now-playing.svg" alt="Reproductor con la lista de proyectos: Barbería Royce, Atlas, Segunda Opinión Build, Historias del Vikingo, Ahora Sports, Sacyr, FundingDocAI y alienskilez" width="100%"/>

<a href="https://github.com/Ragnarsss/Barberia-Royce"><img src="./assets/y2k/titles/barberia-royce.svg" alt="Barbería Royce, en producción" width="100%"/></a>

Sitio de captación para una barbería con dos sucursales: servicios, equipo, productos y reservas derivadas a AgendaPro. En vivo: [barber-royce.vercel.app](https://barber-royce.vercel.app).

<img src="./assets/arch/barberia-royce.svg" alt="Arquitectura de Barbería Royce: Google Sheets editado por el dueño, build en Vercel que prerenderiza un HTML por ruta, y SPA en React que deriva las reservas a AgendaPro" width="100%"/>

<img src="./assets/roadmap/barberia-royce.svg" alt="Roadmap de Barbería Royce en seis etapas: método, diseño, construcción, calidad, despliegue y operación, con las herramientas de cada una" width="100%"/>

---

<img src="./assets/y2k/titles/atlas.svg" alt="Atlas, asistente de conocimiento con RAG, en desarrollo" width="100%"/>

Asistente que responde preguntas sobre procedimientos, normas y leyes de una organización, **siempre con la fuente citada**, y verifica su cumplimiento con checklists.

<img src="./assets/arch/atlas.svg" alt="Arquitectura de Atlas: frontend React en Vercel, Caddy, backend hexagonal en ASP.NET Core con PostgreSQL, Redis, Qdrant, Ollama y Squid sobre Docker Compose, y el flujo RAG de una pregunta" width="100%"/>

- **Búsqueda híbrida** en Qdrant: embeddings densos + BM25, con filtros por organización y proyecto dentro de la consulta.
- Ingesta asíncrona con **revisión humana antes de indexar**; PostgreSQL es la fuente de verdad y el índice se reconstruye desde ahí.
- Arquitectura hexagonal por módulos, con pruebas que verifican la dirección de las dependencias (xUnit + Testcontainers).

---

<img src="./assets/y2k/titles/sob.svg" alt="Segunda Opinión Build, RAG agéntico para League of Legends, proyecto propio en desarrollo" width="100%"/>

Una segunda opinión sobre la itemización de una partida: el jugador consulta y un agente responde apoyado en fuentes. Lo llevo como Product Owner y desarrollador fullstack.

<img src="./assets/arch/sob.svg" alt="Arquitectura de Segunda Opinión Build: frontend React 19 con Vite 8 y TanStack Query, backend NestJS 11 hexagonal con JWT y roles, cola BullMQ en Redis y un bucle agéntico con herramientas, recuperación desde Qdrant, checkpoint por ronda y guardrail contra alucinaciones; PostgreSQL 17, Anthropic y Gemini detrás de un puerto LLM, Voyage para embeddings, y Prometheus, Grafana y alertas a Discord" width="100%"/>

- **RAG agéntico con tool use**: los proveedores (Anthropic, Gemini, Voyage) quedan detrás de puertos y se pueden cambiar sin tocar el dominio.
- Trabajo largo y resistente: **checkpoint por cada ronda del LLM**, recuperación de jobs atascados y apagado ordenado.
- **Observabilidad como código**: métricas en Prometheus, paneles en Grafana y alertas a Discord; CI en GitHub Actions con Testcontainers.

---

<img src="./assets/y2k/titles/historias-vikingo.svg" alt="Historias del Vikingo, SaaS self-hosted de videos de YouTube automatizados, en desarrollo" width="100%"/>

Del tema al video publicado: guion, voz, edición, miniatura y subida a YouTube, con las claves de cada usuario.

<img src="./assets/arch/historias-vikingo.svg" alt="Arquitectura de Historias del Vikingo: frontend React 19.2 con MUI 9, backend monolito modular NestJS 11 con JWT, claves BYOK y tokens OAuth cifrados, PostgreSQL 16 y Redis con BullMQ, y un pipeline de seis etapas: idea desde Reddit, guion con Claude, voz con ElevenLabs, video con ffmpeg y clips de Pexels, miniatura y publicación en YouTube" width="100%"/>

- **Pipeline de seis etapas**, cada una con su máquina de estados y guardas de concurrencia (`409` si ya está en curso); el `POST` responde `202` y un worker BullMQ hace el trabajo.
- **BYOK**: cada usuario trae sus claves (Claude, ElevenLabs, Pexels) y sus canales de YouTube; todo se guarda cifrado y no hay claves de respaldo.
- Monolito modular con **12 ADRs**, imagen Docker multi-stage sin root y aceleración NVENC opcional.

---

<img src="./assets/y2k/titles/ahora-sports.svg" alt="Ahora Sports, plataforma de encuentros deportivos, 2024 a 2025" width="100%"/>

Plataforma para organizar equipos, jugadores y partidos, con web y app móvil.

<img src="./assets/arch/ahora-sports.svg" alt="Arquitectura de Ahora Sports: v1 con Next.js, gateway NestJS, RabbitMQ y cuatro microservicios con MongoDB; v2 con app Expo y backend monolítico NestJS con PostgreSQL" width="100%"/>

- **v1:** cuatro microservicios NestJS (users, teams, matches, players) comunicados por **RabbitMQ** detrás de un API gateway con JWT y Swagger.
- **v2:** evolución a un **backend monolítico** con PostgreSQL para simplificar la operación, y una app móvil con Expo.

---

<img src="./assets/y2k/titles/sacyr.svg" alt="Sacyr, gestión de obras viales, práctica profesional" width="100%"/>

Sistema web y móvil para planificar tareas y recursos de obras viales.

<img src="./assets/arch/sacyr.svg" alt="Arquitectura del proyecto Sacyr: web Next.js y app Expo hacia un API gateway NestJS, RabbitMQ y cuatro microservicios con una base PostgreSQL cada uno, sobre Docker Compose" width="100%"/>

- Cuatro microservicios (usuarios, planificaciones, tareas y recursos) detrás de un API gateway, comunicados por **RabbitMQ**.
- **Una base PostgreSQL por servicio**, todo orquestado con Docker Compose, más un proyecto de seeding de datos.

---

<img src="./assets/y2k/titles/fundingdocai.svg" alt="FundingDocAI, capstone con Austranet" width="100%"/>

Recolección y análisis de bases legales de fondos públicos (CORFO) con un LLM local.

<img src="./assets/arch/austranet.svg" alt="Arquitectura de FundingDocAI: scraper en Python con FastAPI que descubre convocatorias de CORFO, API .NET con PostgreSQL, colas en Redis, worker de descarga y una línea que extrae texto, lo normaliza, pide un JSON a Ollama y lo valida con reintentos, hasta marcar cada documento como procesado, en revisión o fallido; ml-service de matching como prueba de concepto" width="100%"/>

- Un **scraper en Python** (FastAPI + scheduler) descubre convocatorias y documentos; la API en .NET los encola y los **workers** descargan, deduplican por hash y procesan.
- El LLM local (Ollama) extrae requisitos y bases en un JSON validado; si la confianza es baja, el documento pasa a **revisión humana**.

---

<a href="https://github.com/Ragnarsss/alienskilez-web"><img src="./assets/y2k/titles/alienskilez.svg" alt="alienskilez, sitio para un productor musical, en producción" width="100%"/></a>

Sitio de marketing para un productor musical: trayectoria y portafolio, conectado a **YouTube y Spotify**. En vivo: [deotroplaneta.cl](https://deotroplaneta.cl).

<img src="./assets/arch/alienskilez.svg" alt="Arquitectura de alienskilez-web: SPA en React con three.js que consume dos Lambdas de solo lectura en AWS, que leen YouTube y Spotify con claves en Secrets Manager" width="100%"/>

- Los catálogos de YouTube y Spotify pasan por **funciones Lambda de solo lectura**: las API keys viven en Secrets Manager y nunca llegan al bundle.

<details>
<summary><b>Más proyectos</b></summary>

<br/>

| Proyecto | Qué es | Stack |
|---|---|---|
| [auction-ms](https://github.com/Ragnarsss/auction-ms) | Microservicio de subastas con gRPC | Rust · tonic · SeaORM · PostgreSQL |
| [payment-microservice](https://github.com/Ragnarsss/payment-microservice) | Pagos con Transbank | NestJS · RabbitMQ · MongoDB |
| [api-gateway](https://github.com/Ragnarsss/api-gateway) + [courses-ms](https://github.com/Ragnarsss/courses-ms) | Gateway y microservicio de cursos | NestJS · RabbitMQ · MongoDB |
| [Videoteca de enfermería](https://github.com/pr-plataformas/backend) | Videoteca para una carrera de enfermería: web, móvil y backend | NestJS 11 · PostgreSQL · S3 · Firebase · Expo |

**auction-ms · Rust**

```mermaid
flowchart LR
  client(["Cliente gRPC"]) -->|auction.proto| server["Servidor gRPC<br/>tonic · tokio"]
  server --> orm["SeaORM<br/>migraciones: auction, bid"]
  orm --> pg[("PostgreSQL")]

  classDef c fill:#2a0a10,stroke:#dc143c,color:#fff
  classDef db fill:#1a0508,stroke:#ff4d6d,color:#fff
  class server,orm c
  class pg db
```

**Microservicios de cursos y pagos · NestJS**

```mermaid
flowchart LR
  client(["Cliente"]) -->|REST| gw["api-gateway<br/>NestJS"]
  gw -->|RabbitMQ| courses["courses-ms"]
  gw -->|RabbitMQ| pay["payment-microservice"]
  courses --> m1[("MongoDB")]
  pay --> m2[("MongoDB")]
  pay --> tbk["Transbank"]

  classDef c fill:#2a0a10,stroke:#dc143c,color:#fff
  classDef db fill:#1a0508,stroke:#ff4d6d,color:#fff
  classDef ext fill:#141414,stroke:#888,color:#ddd,stroke-dasharray:4 3
  class gw,courses,pay c
  class m1,m2 db
  class tbk ext
```

**Videoteca de enfermería**

```mermaid
flowchart LR
  web["Web<br/>React 19 · Vite"] -->|REST| api["Backend<br/>NestJS 11 · JWT"]
  mobile["App móvil<br/>Expo · React Native"] -->|REST| api
  api --> pg[("PostgreSQL<br/>TypeORM")]
  api -->|videos| s3[("AWS S3")]
  api --> fb["Firebase Admin"]

  classDef c fill:#2a0a10,stroke:#dc143c,color:#fff
  classDef db fill:#1a0508,stroke:#ff4d6d,color:#fff
  classDef ext fill:#141414,stroke:#888,color:#ddd,stroke-dasharray:4 3
  class web,mobile,api c
  class pg,s3 db
  class fb ext
```

</details>

<br/>

<img src="./assets/y2k/headers/04-trayectoria.svg" alt="04 / Trayectoria" width="100%"/>

<!-- TODO: confirmar fechas y roles; están estimadas a partir de la actividad en los repos -->

```text
2026        ▸  Atlas: asistente con RAG (C# / ASP.NET Core + React)
2026        ▸  Barbería Royce: cliente real, en producción
2026        ▸  Capstone con Austranet: scraper de financiamiento con LLM
2025        ▸  Videoteca de enfermería: web, móvil y backend
2024 – 2025 ▸  Práctica profesional en Sacyr: gestión de obras con microservicios
2024 – 2025 ▸  Ahora Sports: microservicios a monolito y app móvil
```

<br/>

<img src="./assets/y2k/headers/05-como-trabajo.svg" alt="05 / Cómo trabajo" width="100%"/>

```text
01  Entender     →  historias de usuario y criterios de aceptación antes del código
02  Decidir      →  las decisiones de arquitectura quedan escritas (ADRs)
03  Construir    →  una rama por ticket, commits convencionales, tipado estricto
04  Verificar    →  tests, lint, Lighthouse y revisión en el preview real
05  Entregar     →  Definition of Done cumplida, no "funciona en mi máquina"
```

También uso **agentes de IA en el flujo de desarrollo**, con skills y auditorías propias (accesibilidad, rendimiento, datos y deuda técnica) que revisan cada entrega.

<br/>

<img src="./assets/y2k/spectrum.svg" alt="" width="100%"/>

<img src="./assets/y2k/headers/06-actividad.svg" alt="06 / Actividad" width="100%"/>

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Ragnarsss/Ragnarsss/output/snake-dark.svg"/>
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Ragnarsss/Ragnarsss/output/snake.svg"/>
  <img alt="Contribuciones de Ragnarsss" src="https://raw.githubusercontent.com/Ragnarsss/Ragnarsss/output/snake-dark.svg"/>
</picture>

</div>

<br/>

<div align="center"><a href="https://github.com/Ragnarsss"><img src="./assets/y2k/taskbar/start.svg" alt="Inicio" height="30"/></a><a href="https://github.com/Ragnarsss"><img src="./assets/y2k/taskbar/github.svg" alt="github.com/Ragnarsss" height="30"/></a><!-- TODO: URL de LinkedIn --><a href="https://www.linkedin.com/"><img src="./assets/y2k/taskbar/linkedin.svg" alt="LinkedIn" height="30"/></a><a href="https://barber-royce.vercel.app"><img src="./assets/y2k/taskbar/barberia-royce.svg" alt="barber-royce.vercel.app" height="30"/></a><a href="https://deotroplaneta.cl"><img src="./assets/y2k/taskbar/deotroplaneta.svg" alt="deotroplaneta.cl" height="30"/></a><img src="./assets/y2k/taskbar/tray.svg" alt="UTC-3" height="30"/></div>
