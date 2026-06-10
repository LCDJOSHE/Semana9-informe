# Semana9-informe

# Informe de Práctica: Despliegue Full-Stack Contenerizado con Docker Compose

**Título:** Despliegue Full-Stack Contenerizado: Backend Spring Boot (Kotlin), Base de Datos PostgreSQL, Panel pgAdmin y Frontend React con Nginx usando Docker Compose y Multi-Stage Builds

---

## 1. Duración

120 minutos

---

## 2. Introducción y Fundamentos

En esta práctica se amplió la infraestructura backend desarrollada en la semana anterior, incorporando un contenedor de frontend construido con React y Vite. El objetivo central fue aprender a contenerizar una aplicación frontend mediante Docker con la técnica de Multi-Stage Build, y configurar Nginx como proxy inverso para facilitar la comunicación entre el frontend y el backend sin generar conflictos de CORS.

Docker permite crear contenedores que se comportan de manera idéntica en cualquier entorno, ya sea desarrollo o producción. Esto elimina el problema clásico de "en mi máquina funciona", garantizando consistencia en todos los despliegues.

Para gestionar los cuatro servicios de forma simultánea se utilizó Docker Compose, que permite definir toda la infraestructura en un único archivo YAML y levantarla con un solo comando (Docker Inc., 2024b). Los servicios implementados fueron:

- **PostgreSQL:** motor de base de datos relacional donde se almacena la información de los usuarios.
- **pgAdmin:** interfaz web para administrar PostgreSQL visualmente desde el navegador.
- **Spring Boot Backend:** aplicación en Kotlin que expone una API REST con los datos de usuarios.
- **Frontend React:** interfaz de usuario que consume la API y presenta la información en una tabla.

Adicionalmente, se aplicó la técnica de Multi-Stage Builds (Docker Inc., 2024a): en el frontend, la primera etapa usa Node.js para compilar el proyecto con Vite, y la segunda usa Nginx para servir los archivos estáticos resultantes. Esto hace que la imagen final sea considerablemente más liviana, ya que no incluye Node.js ni npm en producción.

El concepto más relevante de esta práctica fue el **proxy inverso con Nginx**. Al configurarlo para redirigir las peticiones con prefijo `/api/` hacia el contenedor del backend, el frontend puede hacer llamadas a rutas relativas como `/api/users` en lugar de necesitar una dirección hardcodeada como `http://localhost:8081`. Esto es posible porque los contenedores dentro de la misma red Docker se comunican usando el nombre del servicio como hostname.

Otros conceptos aplicados:

- Redes privadas Docker (`backend_network`) para la comunicación interna entre contenedores.
- Volúmenes persistentes para que los datos de PostgreSQL y pgAdmin no se pierdan al reiniciar.
- Archivo `.env` para centralizar credenciales de manera segura.
- `healthcheck` en PostgreSQL para que el backend espere a que la base de datos esté lista antes de intentar conectarse.
- `depends_on` en Docker Compose para controlar el orden de arranque de los servicios.
- Flyway para ejecutar migraciones automáticas de la base de datos al iniciar el backend.

---

## 3. Conocimientos Previos

Para llevar a cabo esta práctica fue necesario contar con conocimientos en las siguientes áreas:

- Comandos básicos de terminal (PowerShell).
- Docker: imágenes, contenedores, volúmenes y redes.
- Docker Compose para orquestar múltiples servicios.
- Variables de entorno y archivos `.env`.
- Base de datos PostgreSQL y SQL básico.
- Spring Boot con Kotlin y JPA.
- React 18 y Vite.
- JavaScript (Fetch API, hooks de React).
- Nginx: configuración básica de servidor y proxy inverso.
- Conceptos de redes: puertos y DNS interno de Docker.
- Migraciones de base de datos con Flyway.

---

## 4. Objetivos

### Objetivo General

Implementar una infraestructura full-stack completa con Docker Compose, integrando PostgreSQL, pgAdmin, Spring Boot y React, aplicando Multi-Stage Build para optimizar las imágenes y Nginx como proxy inverso.

### Objetivos Específicos

- Crear un proyecto React con Vite que consuma la API REST del backend.
- Escribir un Dockerfile con Multi-Stage Build para el frontend.
- Configurar Nginx como servidor de archivos estáticos y proxy inverso.
- Integrar el contenedor frontend al `docker-compose.yml` existente.
- Verificar la comunicación entre todos los contenedores a través de la red interna.
- Confirmar que la tabla de usuarios se muestra correctamente en el navegador.
- Confirmar que pgAdmin puede administrar la base de datos.

---

## 5. Equipo y Herramientas

- Computador con Windows 11.
- Docker Desktop instalado y en ejecución.
- Git.
- Visual Studio Code.
- Node.js 20 (para desarrollo local).
- Navegador web (Microsoft Edge).
- Terminal (PowerShell).
- Conexión a internet para descargar imágenes Docker.

---

## 6. Material de Apoyo

- [Documentación oficial Docker](https://docs.docker.com/)
- [Documentación Docker Compose](https://docs.docker.com/compose/)
- [Repositorio base del proyecto](https://github.com/maguaman2/tendencias-mar22-security.git)
- [Documentación PostgreSQL 16](https://www.postgresql.org/docs/16/)
- [Spring Boot Documentation](https://spring.io/projects/spring-boot)
- [pgAdmin 4 Docs](https://www.pgadmin.org/docs/pgadmin4/latest/)
- [React Documentation](https://react.dev/)
- [Vite Documentation](https://vitejs.dev/)
- [Nginx Documentation](https://nginx.org/en/docs/)

---

## 7. Procedimiento

### Paso 1: Configurar el archivo `.env`

El archivo `.env` centraliza todas las variables de configuración para evitar colocar datos sensibles directamente en el código:

```env
# Base de Datos PostgreSQL
POSTGRES_DB=security_db
POSTGRES_USER=admin_user
POSTGRES_PASSWORD=741951
POSTGRES_PORT=5432

# pgAdmin
PGADMIN_DEFAULT_EMAIL=admin@security.com
PGADMIN_DEFAULT_PASSWORD=admin_password_123
PGADMIN_PORT=8090

# Backend Spring Boot
DB_SERVER=postgres_db
DB_PORT=5432
DB_NAME=security_db
DB_USER=admin_user
DB_PASSWORD=741951
SPRING_PROFILES_ACTIVE=prod
```

| Variable | Descripción |
|---|---|
| `POSTGRES_DB` | Nombre de la base de datos |
| `POSTGRES_USER` | Usuario de PostgreSQL |
| `POSTGRES_PASSWORD` | Contraseña de PostgreSQL |
| `PGADMIN_DEFAULT_EMAIL` | Email de acceso a pgAdmin |
| `PGADMIN_DEFAULT_PASSWORD` | Contraseña de pgAdmin |
| `DB_SERVER` | Nombre del contenedor BD (DNS interno Docker) |
| `SPRING_PROFILES_ACTIVE` | Perfil activo de Spring Boot |

---

### Paso 2: Entidad Usuario (`User.kt`)

Se definió la entidad `User` mapeada a la tabla `users` de PostgreSQL mediante JPA. Sus campos son: `id`, `username`, `email`, `passwordHash`, `isActive` y `createdAt`.

---

### Paso 3: Controlador REST (`UserController.kt`)

El `UserController` expone el endpoint `GET /users` con la anotación `@CrossOrigin` y retorna todos los usuarios en formato JSON con código HTTP 200.

---

### Paso 4: Dockerfile del Backend con Multi-Stage Build

```dockerfile
# ETAPA 1: Compilación con Maven
FROM maven:3.9.6-eclipse-temurin-21-alpine AS builder
WORKDIR /app
COPY pom.xml .
RUN mvn dependency:go-offline -B
COPY src ./src
RUN mvn clean package -DskipTests

# ETAPA 2: Ejecución con JRE liviano
FROM eclipse-temurin:21-jre-alpine
WORKDIR /app
COPY --from=builder /app/target/*.jar app.jar
EXPOSE 8081
ENTRYPOINT ["java", "-jar", "app.jar"]
```

La imagen final contiene únicamente el JRE y el archivo `.jar`, sin incluir Maven ni el JDK completo.

---

### Paso 5: Componente React (`App.jsx`)

El componente principal realiza un `fetch` a `/api/users` al montarse y muestra los datos en una tabla HTML. La ruta es relativa porque Nginx intercepta el prefijo `/api/` y redirige la petición al backend internamente.

---

### Paso 6: Dockerfile del Frontend con Multi-Stage Build

```dockerfile
# ETAPA 1: Compilar con Node
FROM node:20-alpine AS builder
WORKDIR /app
COPY package*.json ./
RUN npm install
COPY . .
RUN npm run build

# ETAPA 2: Servir con Nginx
FROM nginx:alpine
COPY --from=builder /app/dist /usr/share/nginx/html
COPY nginx.conf /etc/nginx/conf.d/default.conf
EXPOSE 80
```

---

### Paso 7: Configuración de Nginx como Proxy Inverso (`nginx.conf`)

```nginx
server {
    listen 80;

    location / {
        root /usr/share/nginx/html;
        try_files $uri $uri/ /index.html;
    }

    location /api/ {
        proxy_pass http://backend_app:8081/;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
}
```

El bloque `location /api/` redirige las peticiones hacia el contenedor `backend_app` usando su nombre de servicio como hostname. Esto funciona porque ambos contenedores comparten la red `backend_network`.

---

### Paso 8: `docker-compose.yml` con los 4 servicios

```yaml
version: '3.8'
services:
  postgres_db:
    image: postgres:16-alpine
    container_name: postgres_db
    restart: always
    environment:
      POSTGRES_DB: ${POSTGRES_DB}
      POSTGRES_USER: ${POSTGRES_USER}
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
    ports:
      - "${POSTGRES_PORT}:5432"
    volumes:
      - postgres_data:/var/lib/postgresql/data
    networks:
      - backend_network
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U ${POSTGRES_USER} -d ${POSTGRES_DB}"]
      interval: 10s
      timeout: 5s
      retries: 5

  pgadmin:
    image: dpage/pgadmin4:8.4
    container_name: pgadmin
    restart: always
    environment:
      PGADMIN_DEFAULT_EMAIL: ${PGADMIN_DEFAULT_EMAIL}
      PGADMIN_DEFAULT_PASSWORD: ${PGADMIN_DEFAULT_PASSWORD}
    ports:
      - "${PGADMIN_PORT}:80"
    volumes:
      - pgadmin_data:/var/lib/pgadmin
    networks:
      - backend_network
    depends_on:
      - postgres_db

  backend_app:
    build:
      context: .
      dockerfile: Dockerfile
    container_name: backend_app
    restart: on-failure
    environment:
      DB_SERVER: postgres_db
      DB_PORT: 5432
      DB_NAME: ${POSTGRES_DB}
      DB_USER: ${POSTGRES_USER}
      DB_PASSWORD: ${POSTGRES_PASSWORD}
      SPRING_PROFILES_ACTIVE: ${SPRING_PROFILES_ACTIVE}
    ports:
      - "8081:8081"
    networks:
      - backend_network
    depends_on:
      postgres_db:
        condition: service_healthy

  frontend_app:
    build:
      context: ../frontend-users
      dockerfile: Dockerfile
    container_name: frontend_app
    restart: always
    ports:
      - "3000:80"
    networks:
      - backend_network
    depends_on:
      - backend_app

volumes:
  postgres_data:
  pgadmin_data:

networks:
  backend_network:
    driver: bridge
```

---

### Paso 9: Levantar todos los contenedores

```bash
docker compose up --build -d
```

---

## 8. Diagrama de la Solución

```
┌──────────────────────────────────────────────────────────────┐
│                     Navegador / Host                         │
└────────┬──────────────────────────┬──────────────────────────┘
         │ Puerto 3000              │ Puerto 8090
         ▼                          ▼
┌──────────────────┐    ┌────────────────────────┐
│  frontend_app    │    │        pgadmin          │
│  nginx:alpine    │    │  dpage/pgadmin4:8.4     │
│  React (Vite)    │    │  Administrador visual   │
└────────┬─────────┘    └───────────┬─────────────┘
         │ /api/ → proxy_pass        │
         ▼                           ▼
┌────────────────────────── backend_network ──────────────────┐
│                                                              │
│  ┌───────────────────────────────────────────────────────┐  │
│  │                    backend_app                        │  │
│  │               Spring Boot / Kotlin                    │  │
│  │                  Puerto 8081                          │  │
│  └──────────────────────┬────────────────────────────────┘  │
│                         │ JPA / JDBC                         │
│  ┌──────────────────────▼────────────────────────────────┐  │
│  │                    postgres_db                        │  │
│  │               PostgreSQL 16-alpine                    │  │
│  │                  Puerto 5432                          │  │
│  └──────────────────────┬────────────────────────────────┘  │
│                         │                                    │
│                  Volumen: postgres_data                       │
└──────────────────────────────────────────────────────────────┘
```

---

## 9. Resultados Obtenidos

Se verificaron los siguientes resultados al finalizar el despliegue:

- **`User.kt`** — Entidad JPA correctamente definida en Visual Studio Code.
- **`UserController.kt`** — Endpoint `GET /users` funcional con respuesta JSON.
- **Dockerfile backend** — Multi-Stage Build compilando y empaquetando el `.jar`.
- **`App.jsx`** — Componente React realizando fetch y mostrando la tabla de usuarios.
- **Dockerfile frontend** — Primera etapa con Node, segunda con Nginx.
- **`nginx.conf`** — Proxy inverso redirigiendo `/api/` hacia `backend_app:8081`.
- **`docker-compose.yml`** — Los cuatro servicios orquestados en un solo archivo.
- **`docker ps`** — Cuatro contenedores activos: `frontend_app` en el puerto 3000, `backend_app` en el 8081, `pgadmin` en el 8090 y `postgres_db` en el 5432 con estado `healthy`.
- **API REST** — El endpoint `GET /users` devuelve correctamente el array JSON con los usuarios de PostgreSQL.
- **Frontend** — La aplicación React muestra la tabla de usuarios en `localhost:3000` consumiendo la API a través del proxy Nginx.

<img width="995" height="531" alt="image" src="https://github.com/user-attachments/assets/64eaab97-816e-443d-9eb6-c2b969ab1d44" />


<img width="940" height="664" alt="image" src="https://github.com/user-attachments/assets/7c308fba-72ec-45e3-bfd2-42994821531d" />

<img width="885" height="170" alt="image" src="https://github.com/user-attachments/assets/81a31451-fedf-46c0-95d6-d0bfbb537f75" />

<img width="1159" height="179" alt="image" src="https://github.com/user-attachments/assets/99c06744-dea9-47e4-b213-425903e3a07f" />

<img width="672" height="568" alt="image" src="https://github.com/user-attachments/assets/47ce2ac0-db79-4917-9c82-2395185d59ce" />


## 10. Conclusiones

Docker Compose permitió automatizar el despliegue de los cuatro servicios con un único comando, simplificando considerablemente el proceso y reduciendo los errores de configuración manual.

La técnica de Multi-Stage Build resultó efectiva para reducir el tamaño de las imágenes. En el caso del frontend, la imagen final con Nginx pesa significativamente menos que si se hubiera conservado Node.js completo, dado que solo se copian los archivos estáticos compilados.

La configuración de Nginx como proxy inverso fue el aspecto más importante de la práctica. Esta configuración permite que el frontend realice peticiones a rutas relativas como `/api/users` sin necesidad de conocer el puerto o la dirección IP del backend, aprovechando el sistema DNS interno de Docker que resuelve los nombres de servicio como hostnames.

El uso de un archivo `.env` es una buena práctica de seguridad, ya que evita exponer credenciales directamente en el código fuente o en el archivo de configuración de Docker Compose.

Finalmente, la combinación de `depends_on` con `healthcheck` fue clave para garantizar el orden correcto de arranque: primero PostgreSQL, luego el backend (solo cuando la BD está lista), y finalmente el frontend.

Esta práctica proporcionó una comprensión sólida de cómo funciona una arquitectura full-stack contenerizada y cómo aplicar buenas prácticas de DevOps en un proyecto real.

---

## 11. Bibliografía

Docker Inc. (2024a). *Multi-stage builds*. Docker Documentation. https://docs.docker.com/build/building/multi-stage/

Docker Inc. (2024b). *Docker Compose overview*. Docker Documentation. https://docs.docker.com/compose/

Flywaydb. (2024). *Flyway by Redgate: Database migrations made easy*. https://flywaydb.org/documentation/

Meta. (2024). *React — The library for web and native user interfaces*. https://react.dev/

Nginx Inc. (2024). *nginx reverse proxy*. https://nginx.org/en/docs/http/ngx_http_proxy_module.html

Pivotal Software. (2024). *Spring Boot reference documentation*. https://docs.spring.io/spring-boot/docs/current/reference/html/

PostgreSQL Global Development Group. (2024). *PostgreSQL 16 documentation*. https://www.postgresql.org/docs/16/

You, E. (2024). *Why Vite*. Vite Documentation. https://vitejs.dev/guide/why.html

pgAdmin Development Team. (2024). *pgAdmin 4 documentation*. https://www.pgadmin.org/docs/pgadmin4/latest/
