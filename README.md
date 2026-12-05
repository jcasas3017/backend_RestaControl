# RestaControl - Backend
Sistema web de gestión para restaurantes que permite administrar reservas, mesas, pedidos, cocina, cobros y reportes con acceso por roles.
Proyecto desarrollado para el curso **Herramientas de Desarrollo – UTP, 2026-II**.

## Tecnologías utilizadas
- Java 17
- Spring Boot
- PostgreSQL 16
- Maven
- Docker
- Docker Compose
- Git y GitHub

## Requisitos
Para ejecutar el proyecto se necesita:
- Docker Desktop (opción recomendada).
- Java 17.
- PostgreSQL 16.
- Maven Wrapper incluido en el repositorio (`mvnw`).

## Instalación
Clonar los repositorios del proyecto:
```bash
git clone https://github.com/jcasas3017/backend_RestaControl.git
git clone https://github.com/jcasas3017/frontend_RestaControl.git
```
Ingresar a la carpeta del backend:

```bash
cd backend_RestaControl
```

## Ejecución con Docker
Para iniciar los servicios del sistema, ejecutar:
```bash
docker compose up --build
```
Servicios disponibles:

- **Frontend:** http://localhost:5500
- **API Backend:** http://localhost:8080
- **Estado de salud de la API:** http://localhost:8080/actuator/health

## Ejecución sin Docker

Para ejecutar el backend localmente:

1. Crear la base de datos `restaurante` en PostgreSQL.
2. Ejecutar los scripts SQL en el siguiente orden:
   - `01_schema.sql`
   - `02_seed.sql`
   - `03_demo_data.sql`
3. Configurar las siguientes variables de entorno:

   - `SPRING_DATASOURCE_URL`
   - `SPRING_DATASOURCE_USERNAME`
   - `SPRING_DATASOURCE_PASSWORD`

4. Iniciar la aplicación:

```bash
./mvnw spring-boot:run
```

## Estructura del proyecto

- `src/main/java/`: código fuente del backend, controladores, servicios, repositorios, modelos y DTO.
- `base de datos/`: scripts SQL para la creación y configuración de la base de datos.
- `docs/`: documentación técnica del proyecto.
- `.github/`: configuración de GitHub y automatización de procesos.
- `Dockerfile`: configuración para construir la imagen del backend.
- `docker-compose.yml`: configuración para ejecutar los servicios del sistema.

## Funcionalidades del sistema

- Gestión de reservas.
- Administración de mesas.
- Gestión de pedidos.
- Control de cocina.
- Gestión de cobros.
- Generación de reportes.
- Control de acceso mediante roles.

## Integrantes del equipo

- Casas Montenegro, Javier.
- Cuaresma Huamani, Eder Jesús.
- Flores Perez, Paul Alexis.
- Osorio Chacon, Diego Jairo.
- Pareja Matías, Juan Carlos.

## Enlaces del proyecto

- **Aplicación web:** https://juancmduel.github.io/frontend_RestaControl/
- **API Backend:** https://restacontrol-backend.onrender.com
- **Repositorio Backend:** https://github.com/jcasas3017/backend_RestaControl
- **Repositorio Frontend:** https://github.com/jcasas3017/frontend_RestaControl
- **Tablero Kanban:** https://github.com/jcasas3017/backend_RestaControl/projects

## Versión

**Versión final: v2.0.0**

Proyecto académico desarrollado colaborativamente por el equipo de RestaControl.
