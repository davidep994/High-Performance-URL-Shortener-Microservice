# 🚀 High-Performance URL Shortener (Microservice)

![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=for-the-badge&logo=spring-boot&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-316192?style=for-the-badge&logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-F46800?style=for-the-badge&logo=grafana&logoColor=white)

## 📖 Descripción
Este proyecto es un microservicio robusto para el acortamiento de URLs, diseñado bajo principios de **alta disponibilidad** y **observabilidad**. Utiliza una estrategia de caché con Redis para minimizar la latencia en las redirecciones y una arquitectura de monitoreo completa con Prometheus y Grafana.



## 🛠️ Stack Tecnológico
* **Backend:** Java 21 / Spring Boot 3.x
* **Persistencia:** PostgreSQL (Almacenamiento de mapeos URL)
* **Caché:** Redis (Estrategia Cache-Aside para redirecciones rápidas)
* **Métricas:** Micrometer + Prometheus
* **Visualización:** Grafana (Dashboards de salud de la JVM y tráfico HTTP)
* **Contenerización:** Docker & Docker Compose

## 🏗️ Arquitectura del Sistema
El flujo de una petición `GET` sigue este orden:
1.  El cliente solicita una URL acortada.
2.  **Capa de Caché (Redis):** Se verifica si el enlace existe en memoria. (Latencia < 2ms).
3.  **Capa de Datos (PostgreSQL):** Si no está en caché, se busca en la DB y se actualiza el caché.
4.  **Monitoreo:** Cada petición es registrada por Prometheus de forma asíncrona.

## 🚀 Instalación y Despliegue

### Requisitos previos
* Docker y Docker Compose instalados.
* Java 21 (para ejecutar el JAR localmente).

### Paso 1: Levantar la Infraestructura
```bash
docker-compose up -d
```

Esto encenderá los contenedores de Postgres, Redis, Prometheus y Grafana.

### Paso 2: Configurar la Aplicación

Asegúrate de que tu src/main/resources/application.yml tenga los perfiles correctos de conexión a los puertos expuestos por Docker.

### Paso 3: Ejecutar la App

```Bash
./mvnw spring-boot:run
```

---

### 📊 Panel de Control y Monitorización

| Servicio | URL | Descripción |
| :--- | :--- | :--- |
| **🚀 Aplicación (API)** | `http://localhost:9999` | Puerto principal de la API REST del acortador. |
| **🔥 Prometheus** | `http://localhost:9090` | Motor de base de datos de series temporales y consultas **PromQL**. |
| **📈 Grafana** | `http://localhost:3000` | Visualización avanzada (User: `admin` / Pass: `admin`). |
| **🔌 Actuator Metrics** | `http://localhost:9999/actuator/prometheus` | Exportador de métricas en formato compatible con Prometheus. |
| **🩺 Health Check** | `http://localhost:9999/actuator/health` | Estado de salud de la app y conexiones (DB, Redis). |

Tip: Para ver datos en el dashboard de Grafana, importa el dashboard ID 19004 y asegúrate de seleccionar el Datasource Prometheus.

---

### 🛣️ API Endpoints

- POST /api/v1/shorten: Recibe una URL larga y devuelve un código corto.
- GET /api/v1/{shortCode}: Redirige a la URL original (con soporte de caché).

---

Desarrollado con ❤️ para demostrar habilidades en Arquitectura Backend y DevOps.