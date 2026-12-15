<a href="https://7dewsdyt7i.execute-api.us-east-1.amazonaws.com/kafka-ui/">
  <img src="docs/assets/eventomax-report-banner.svg" alt="EventoMax — Analítica y KPIs" width="100%" />
</a>

> **Caso de Estudio 8:** Plataforma B2B de Producción y Montaje de Eventos &nbsp;|&nbsp; **Asignatura:** Desarrollo Cloud Native (`DSY1107`) &nbsp;|&nbsp; **Equipo:** Ignacio Valeria, Benjamín Flores, Benjamín Espinoza

## Propósito del Repositorio

`ms-eventomax-report` implementa el modelo de lectura analítico (**CQRS Read Model**) de **EventoMax**. Consume en streaming los eventos de dominio publicados por `ms-eventomax-productions` en **Apache Kafka** (`productions.events`) y mantiene proyecciones SQL optimizadas para el dashboard operativo y los reportes ejecutivos:

- **Ingesta Idempotente y Tolerante a Fallos:** `ProductionEventListener` (`group-id: report-group`) valida cada sobre con `ProductionEventMapper` y delega en `ProductionEventIngestionService`, deduplicando eventos por `eventId` en `processed_event` y derivando mensajes irrecuperables hacia `productions.events.report.DLT`.
- **Proyecciones Analíticas Agregadas:** Calcula totales de producciones, tasa de cancelación, tiempo promedio de montaje/confirmación, conteo diario de eventos y ranking de servicios más contratados (`top-services`) por ventana temporal (`range`).
- **Cobertura Transparente (`partialCoverage`):** Si una consulta corresponde a una ventana sin eventos proyectados todavía, informa explícitamente el estado parcial en la respuesta sin inventar métricas.

## Novedades del Examen Final Transversal (EFT)

- **EFT-02 / Concurrencia de Report:** REPORT_KAFKA_CONCURRENCY=3 por defecto; tres consumidores internos del mismo report-group dentro de un contenedor, configurables según recursos y particiones disponibles.
- **Distribución de carga:** los consumidores de un grupo se reparten las particiones asignadas. Report y Audit utilizan grupos distintos, por lo que cada grupo puede procesar el mismo flujo productions.events de forma independiente.
- **Evidencia:** testConcurrentListenerDistributes3PartitionsAcross3DistinctThreads verifica la distribución en el entorno de pruebas. La configuración RF=3 y asignación efectiva en AWS requieren evidencia en vivo.

## Accesos relacionados previstos (Demo AWS)

| Recurso | Enlace HTTPS | Acceso |
| :--- | :--- | :--- |
| **Apache Kafka UI** | [Abrir Kafka UI](https://7dewsdyt7i.execute-api.us-east-1.amazonaws.com/kafka-ui/) | LOGIN_FORM; acceso autorizado por red privada o túnel (tópico, report-group y DLT) |
| **Swagger UI (Tag `Reportes`)** | [Abrir Swagger UI](https://7dewsdyt7i.execute-api.us-east-1.amazonaws.com/swagger-ui/index.html) | Lectura pública · `Bearer <JWT>` rol `Admin` |

## Endpoints Expuestos (`expose 8080`)

| Método | Ruta | Rol Autorizado (vía BFF) | Descripción |
| :--- | :--- | :--- | :--- |
| `GET` | `/api/report/kpis?range=last24h` | `Admin` | KPIs agregados de estados, cancelaciones, tiempo promedio de montaje y conteo diario |
| `GET` | `/api/report/top-services?range=last7d` | `Admin` | Ranking ordenado de servicios técnicos contratados dentro de la ventana temporal |
| `GET` | `/actuator/health`, `/actuator/info` | Interno | Sondeo de salud del contenedor |

## Base de Datos y Migraciones Flyway (`V1..V2`)

| Versión | Script | Tablas Proyectadas |
| :--- | :--- | :--- |
| `V1` | `V1__create_report_read_model.sql` | `processed_event` (idempotencia) y `report_production_fact` |
| `V2` | `V2__create_report_service_hire_fact.sql` | `report_production_cancellation` y `report_service_hire_fact` |

## Stack Tecnológico

<table>
  <tr>
    <td align="center" width="20%">
      <img src="docs/assets/tech/spring-boot.svg" width="36" height="36" alt="Spring Boot" /><br />
      <strong>Java 25 · Boot 4.1.1</strong>
    </td>
    <td align="center" width="20%">
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="docs/assets/tech/apache-kafka-dark.svg" />
        <img src="docs/assets/tech/apache-kafka.svg" width="36" height="36" alt="Apache Kafka" />
      </picture><br />
      <strong>Spring Kafka + DLT</strong>
    </td>
    <td align="center" width="20%">
      <img src="docs/assets/tech/postgresql.svg" width="36" height="36" alt="PostgreSQL" /><br />
      <strong>PostgreSQL · Flyway</strong>
    </td>
    <td align="center" width="20%">
      <img src="docs/assets/tech/microsoft.svg" width="36" height="36" alt="Microsoft Entra ID" /><br />
      <strong>Entra ID OAuth2</strong>
    </td>
    <td align="center" width="20%">
      <img src="docs/assets/tech/docker.svg" width="36" height="36" alt="Docker" /><br />
      <strong>Docker (512m)</strong>
    </td>
  </tr>
</table>

## Arquitectura del Módulo

```mermaid
flowchart TB
    KFK[["Apache Kafka<br/>productions.events (report-group)"]] --> LISTEN
    DLT[["productions.events.report.DLT"]]

    subgraph REP["ms-eventomax-report (:8080)"]
        direction LR
        LISTEN["ProductionEventListener<br/>+ ProductionEventMapper · concurrencia 3"] --> INGEST["ProductionEventIngestionService<br/>(Idempotencia processed_event)"]
        INGEST --> PG[("PostgreSQL (V1..V2)<br/>report_production_fact<br/>report_service_hire_fact")]
        CTRL["ReportController"] --> PG
    end

    LISTEN -.->|"Error no recuperable"| DLT
    BFF["ms-eventomax-bff"] -->|"GET /api/report/kpis · /top-services"| CTRL
```

## Variables de Entorno y Verificación

| Variable | Ejemplo | Descripción |
| :--- | :--- | :--- |
| `DB_URL` / `DB_USER` / `DB_PASSWORD` | `jdbc:postgresql://<HOST>:5432/eventomax?currentSchema=report` | Conexión PostgreSQL y esquema `report` |
| `KAFKA_BOOTSTRAP_SERVERS` | `ec2-kafka:9092` | Brokers del clúster Apache Kafka |
| `KAFKA_CONSUMER_GROUP` | `report-group` | Consumer group del Read Model |
| `KAFKA_CONSUMER_AUTO_STARTUP` | `true` (en entorno Kafka activo) / `false` (solo lectura DB) | Controla auto-inicio del listener Kafka |
| `REPORT_KAFKA_CONCURRENCY` | `3` | Hilos consumidores internos en la factory (`>= 1`, por defecto 3 para las 3 particiones de `productions.events`) |
| `KAFKA_TOPIC_PRODUCTION_EVENTS` / `REPORT_DLT` | `productions.events` / `productions.events.report.DLT` | Tópicos fuente y Dead Letter |
| `ENTRA_ISSUER_URI` / `ENTRA_AUDIENCE` | `https://login.microsoftonline.com/<TENANT>/v2.0` | Validación JWT Entra ID |

### Concurrencia Kafka vs. réplicas Docker y pool PostgreSQL

* **Concurrencia interna ≠ réplicas Docker:** `REPORT_KAFKA_CONCURRENCY=3` crea 3 hilos consumidores (`KafkaMessageListenerContainer`) dentro de **un único contenedor** de `ms-eventomax-report`, todos pertenecientes al mismo `report-group`. Con tres particiones y tres consumidores activos del grupo, se espera una partición por consumidor; se conserva el orden por partición en el flujo normal (clave del agregado). La asignación efectiva depende del rebalanceo.
* **Límite de particiones:** si la suma de hilos consumidores del mismo `report-group` (ya sea por `REPORT_KAFKA_CONCURRENCY > 3` o por levantar varias réplicas Docker en paralelo) supera las 3 particiones del tópico, los consumidores sobrantes quedarán ociosos sin partición asignada.
* **Impacto en idempotencia y PostgreSQL:** `ProductionEventIngestionService` deduplica por `eventId` dentro de `@Transactional` (`INSERT ... ON CONFLICT DO NOTHING` en `processed_event`). Con `REPORT_KAFKA_CONCURRENCY=3`, hasta 3 hilos pueden usar conexiones simultáneas del pool HikariCP (default 10), dejando margen para consultas HTTP (`/kpis`, `/top-services`) dentro de `mem_limit: 512m`.

```bash
# Ejecutar suite completa con Testcontainers PostgreSQL y Kafka
./mvnw -B -ntp verify

# Despliegue Docker (mem_limit: 512m)
docker compose --env-file .env.prod -f docker-compose.prod.yml up -d --build
```

## Evidencias de validación EFT

| Evidencia | Resultado |
| :--- | :--- |
| Integración | [PR #8](https://github.com/Nachovn12/ms-eventomax-report/pull/8) |
| CI de referencia | [GitHub Actions 49471361126](https://github.com/Nachovn12/ms-eventomax-report/actions/runs/49471361126) |
| Commit de código validado | [`87389e2`](https://github.com/Nachovn12/ms-eventomax-report/commit/87389e2a29e31df20391c7c267401718cc34c819) |
| Pruebas y build | 66/66 pruebas aprobadas, Docker Build y reportes Surefire publicados. Prueba de concurrencia con tres particiones y tres hilos consumidores. |

**Estado:** código integrado y probado en CI; despliegue definitivo y validación integral AWS pendientes. Las URLs de demo son referencias del entorno previsto, no disponibilidad confirmada.

[Runbook EFT de despliegue y rollback](https://github.com/Nachovn12/infra-eventomax/blob/7f8bb34ae5818439d9b4866bed1c334a799dd365/docs/RUNBOOK_COMPOSE_DESPLIEGUE.md) · [Infraestructura](https://github.com/Nachovn12/infra-eventomax)
