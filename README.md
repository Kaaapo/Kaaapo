<div align="center">

<picture>
  <source media="(max-width: 600px)" srcset="./assets/portada-movil.svg" />
  <img src="./assets/portada.svg" width="100%" alt="Juan Camilo Barranco Tejada, Desarrollador Backend Java. Construyo backends en Java rápidos, seguros y bien probados." />
</picture>

<br>

<a href="https://juancamilo-portfolio.vercel.app"><img src="./assets/portafolio.svg" height="42" alt="Portafolio" /></a>&nbsp;
<a href="https://www.linkedin.com/in/juancamilobarrancotejada"><img src="./assets/linkedin.svg" height="42" alt="LinkedIn" /></a>&nbsp;
<a href="mailto:juancamilobarrancotejada@gmail.com"><img src="./assets/correo.svg" height="42" alt="Correo" /></a>

</div>

<br>

<img src="./assets/ruta-about.svg" height="22" alt="" />

## Hola, soy Juan Camilo 👋

Soy desarrollador backend Java de **Neiva, Colombia**. Llevo más de 3 años construyendo microservicios multi-tenant con **Spring Boot**, servicios reactivos con **Spring WebFlux** y comunicación orientada a eventos con **RabbitMQ**.

Me importa que el código se pueda mantener y que aguante. Por eso separo el dominio de la infraestructura, aseguro las APIs con **Spring Security (JWT y RBAC)** y respaldo lo que construyo con pruebas automatizadas. Cuando hace falta, también hago el frontend con **React**.

- 🌎 Abierto a trabajo **remoto o híbrido**
- 🎓 Terminando **Ingeniería de Software** en la Universidad Surcolombiana
- 💬 Español nativo, inglés B1

<br>

<img src="./assets/ruta-experience.svg" height="22" alt="" />

## Experiencia

### Desarrollador de Software Freelance
**Independiente** · `Feb 2026 – Actualidad`<br>
*Software a la medida para consultorios y pequeñas empresas: gestión de clientes, cuentas y citas.*

- Entregué un **sistema de escritorio para un consultorio odontológico** con Java 21, JavaFX y SQLite: pacientes, citas y controles, reglas de agenda y recordatorios por WhatsApp con plantillas por procedimiento.
- Incluí **reportes en Excel y PDF** e importación de pacientes desde Excel (Apache POI, OpenPDF), copias de seguridad diarias automáticas e instalador para Windows con jpackage.

### Desarrollador Backend Java
**Avantech** · Híbrido · `Feb 2024 – Feb 2026`<br>
*Plataforma multi-tenant de gestión de proyectos para equipos de software.*

- Construí el backend principal con **microservicios y APIs REST en Spring Boot**, aplicando arquitectura hexagonal y comunicación orientada a eventos con **RabbitMQ**.
- Desarrollé servicios reactivos no bloqueantes con **Spring WebFlux y Project Reactor** para endpoints de alta demanda.
- Mejoré los tiempos de respuesta de la API con caché en **Redis y Spring Cache** para las consultas recurrentes.
- Construí pipelines **CI/CD en Azure DevOps** que automatizaron la compilación, las pruebas y el despliegue continuo.
- Creé **mocks dinámicos de la API** para que el equipo de frontend pudiera integrarse en paralelo.
- Aseguré la plataforma con **Spring Security y JWT**, hashing con BCrypt, cifrado AES y **RBAC a nivel de endpoint** que aísla la información entre empresas y usuarios.

Yo hacía el backend y otro equipo hacía el frontend. Así viajaba una consulta entre los dos:

<picture>
  <source media="(max-width: 600px)" srcset="./assets/flujo-avantech-movil.svg" />
  <img src="./assets/flujo-avantech.svg" width="100%" alt="Consultar los proyectos, paso a paso: el frontend envía la petición con JWT; Spring Security valida el token y el rol; el microservicio busca primero en Redis; si no está, consulta la base de datos y lo guarda; el frontend recibe el JSON." />
</picture>

<sub>Ejemplo simplificado: las rutas, el código y los datos no son los reales.</sub>

### Desarrollador Full Stack y QA
**SIGMA** · Híbrido · `Ene 2023 – Ene 2024`<br>
*Software de gestión de maquinaria y nómina para trabajadores rurales y de campo.*

- Diseñé la arquitectura principal en **Java y Spring Boot**, aplicando **Clean Architecture** en los módulos de mantenimiento, telemetría y pagos.
- Automaticé el cálculo de nómina y horas trabajadas con **Spring Batch**, reemplazando el proceso manual.
- Ejecuté procesos bajo demanda en funciones serverless con **AWS Lambda**, reduciendo costos de infraestructura.
- Escribí **pruebas unitarias y de integración** con JUnit 5, Mockito y Testcontainers que cubren toda la capa de dominio.
- Protegí la información de pagos y empleados con **Spring Security y JWT**, y configuré pipelines **CI/CD con Docker** hasta Dokploy.
- Construí el frontend con **React y Vite** organizado por dominios de negocio, con una librería propia de componentes en Tailwind CSS y vistas basadas en roles.

Aquí hice los dos lados. Así se calculaba la nómina sin que nadie la pidiera:

<picture>
  <source media="(max-width: 600px)" srcset="./assets/flujo-sigma-movil.svg" />
  <img src="./assets/flujo-sigma.svg" width="100%" alt="Calcular la nómina, paso a paso: Spring Batch arranca a la hora programada; lee las horas por bloques; calcula con las reglas del dominio; guarda el resultado; el frontend consulta la nómina y aparece lista." />
</picture>

<sub>Ejemplo simplificado: las rutas, el código y los datos no son los reales.</sub>

<br>

<img src="./assets/ruta-projects.svg" height="22" alt="" />

## Proyecto destacado

<picture>
  <source media="(max-width: 600px)" srcset="./assets/taskflow-movil.svg" />
  <img src="./assets/taskflow.svg" width="100%" alt="TaskFlow: gestor de proyectos ágiles open source, al estilo de Jira o Plane." />
</picture>

Lo construí de punta a punta:

- **API REST** con Java 21, Spring Boot 4, Spring Security, JPA/Hibernate, PostgreSQL y Flyway: Kanban, sprints, retrospectivas, historias de usuario y roles personalizados con permisos granulares.
- **Seguridad y tiempo real**: refresh tokens JWT rotativos con detección de reuso, rate limiting con Bucket4j, Server-Sent Events, archivos en Cloudflare R2 con URLs firmadas e integración con una GitHub App.
- **SPA** en React 19 + Vite (TanStack Query, Tailwind CSS, shadcn/ui), con pruebas en Vitest e importación desde Jira, Trello, Linear y Asana. Desplegada con Docker en Dokploy.

<br>

<img src="./assets/ruta-skills.svg" height="22" alt="" />

## Con qué trabajo

<div align="center">

<img src="https://skillicons.dev/icons?i=java,spring,hibernate,rabbitmq,postgres,mongodb,sqlite,redis,docker,aws,cloudflare,azure,maven,gradle,git,react,vite,tailwind,vitest,github&perline=10&theme=dark" alt="Java, Spring, Hibernate, RabbitMQ, PostgreSQL, MongoDB, SQLite, Redis, Docker, AWS, Cloudflare, Azure, Maven, Gradle, Git, React, Vite, Tailwind CSS, Vitest y GitHub" />

<br><br>

</div>

| Área | Tecnologías |
|:--|:--|
| **Backend** | Java 21, Spring Boot, Spring WebFlux, Project Reactor, Spring Security, Spring Batch, JPA/Hibernate, Flyway, MapStruct, APIs REST, microservicios, OpenAPI/Swagger |
| **Arquitectura y mensajería** | Arquitectura hexagonal, Clean Architecture, orientada a eventos, RabbitMQ, Server-Sent Events |
| **Seguridad** | JWT, RBAC, BCrypt, AES, rate limiting (Bucket4j) |
| **Datos y caché** | SQL, PostgreSQL, MongoDB, SQLite, Redis, Spring Cache |
| **Cloud y DevOps** | AWS Lambda, Cloudflare R2, Docker, CI/CD (Azure DevOps), Dokploy, Railway, Git, Maven/Gradle |
| **Pruebas** | JUnit 5, Mockito, Testcontainers, Vitest |
| **Frontend y escritorio** | React, Vite, Tailwind CSS, TanStack Query, shadcn/ui, JavaFX |
| **Metodologías** | Agile/Scrum |

<br>

<img src="./assets/ruta-education.svg" height="22" alt="" />

## Educación

- **Ingeniería de Software** (pregrado), Universidad Surcolombiana, Neiva · `Grado: ene 2027`
- **Diplomado en Desarrollo de Software**, MinTIC · `Jun 2022 – Oct 2022`

<br>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Kaaapo/Kaaapo/output/github-snake-dark.svg" />
  <img src="https://raw.githubusercontent.com/Kaaapo/Kaaapo/output/github-snake.svg" width="100%" alt="Serpiente recorriendo mis contribuciones en GitHub" />
</picture>

<br><br>

<picture>
  <source media="(max-width: 600px)" srcset="./assets/cierre-movil.svg" />
  <img src="./assets/cierre.svg" width="100%" alt="sudo contratar juan-camilo: Permiso concedido. ¿Cuándo empezamos?" />
</picture>
