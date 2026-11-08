# Architecture.md — LastMile

Documento vivo de la arquitectura del sistema operativo logístico LastMile.
Recoge el análisis de la Actividad 1, las decisiones estructurales de la
Actividad 2, el diseño de dominio de la Actividad 3 y la construcción y
validación de la Actividad 4.

## 1. Contexto

LastMile centraliza pedidos multicanal, consolida inventario distribuido y
automatiza la entrega de última milla. El problema central es la falta de una
fuente única de verdad, que causa ventas sin stock real, entregas fallidas y
sobrecarga de soporte.

## 2. Decisiones estructurales

- **ADR-001:** monolito modular con seis módulos (Pedidos, Inventario,
  Entregas, Incidencias, Notificaciones, Integraciones). Ver
  `docs/actividad-2/05-adr-001-estructura-del-sistema.md`.
- **ADR-002:** diseño del dominio del módulo Entregas con `Delivery` como
  aggregate root. Ver `docs/actividad-3/08-adr-002-dominio-entregas.md`.
- **ADR-003:** persistencia con EF Core + PostgreSQL y adaptadores externos
  con modo demo. Ver
  `docs/actividad-4/06-adr-003-persistencia-y-adaptadores.md`.

## 3. Estructura de capas por módulo

Cada módulo del monolito sigue Clean Architecture:

| Capa | Contenido | Depende de |
|---|---|---|
| **Domain** | Entidades, objetos de valor, invariantes | Nada externo |
| **Application** | Casos de uso, DTOs, puertos | Domain |
| **Infrastructure** | Repositorios, adaptadores externos | Application + Domain |
| **Api** | Controllers, DTOs de entrada, middleware | Application + Infrastructure |

Regla: las dependencias apuntan siempre hacia el dominio.

## 4. Flujo modelado en la Actividad 3

**Asignar una entrega a un repartidor** (`AssignCourierUseCase`).

- **Aggregate root:** `Delivery`.
- **Puertos:** `IDeliveryRepository`, `ICourierAvailabilityPort`,
  `IRouteCapacityPort`, `IStockReservationPort`, `IEventPublisher`.
- **Invariantes:** INV-01 a INV-07 (ver `docs/actividad-3/04-invariantes-y-escenarios.md`).
- **Escenarios de aceptación:** QS-ASG-01 a QS-ASG-07.

Documentación completa en `docs/actividad-3/06-casos-de-uso/`.

## 5. Vertical slice implementado en la Actividad 4

El flujo completo está implementado end-to-end:

```text
POST /deliveries/{id}/assign-courier
  → DeliveriesController (entrada HTTP)
  → AssignCourierUseCase (aplicación)
  → Delivery (dominio)
  → EfDeliveryRepository (persistencia PostgreSQL)
  → InMemoryEventPublisher (evento DeliveryAssigned)
```

### Piezas principales

| Capa | Pieza | Archivo |
|---|---|---|
| Entrada | Controller | `src/Api/Controllers/DeliveriesController.cs` |
| Entrada | DTO | `src/Api/Dtos/AssignCourierRequest.cs` |
| Entrada | Middleware | `src/Api/Middleware/ExceptionHandlingMiddleware.cs` |
| Aplicación | Caso de uso | `src/Application/Entregas/AssignCourierUseCase.cs` |
| Aplicación | Contratos | `AssignCourierCommand.cs`, `AssignCourierResult.cs`, `DeliveryAssigned.cs` |
| Dominio | Entidad | `src/Domain/Entregas/Delivery.cs` |
| Dominio | VOs | `DeliveryAddress.cs`, `DeliveryWindow.cs`, `DeliveryStatus.cs` |
| Infraestructura | Persistencia | `EfDeliveryRepository.cs`, `LastMileDbContext.cs`, `DeliveryConfiguration.cs` |
| Infraestructura | Adaptadores | `HttpCourierAvailabilityAdapter.cs`, `HttpRouteCapacityAdapter.cs`, `HttpStockReservationAdapter.cs` |
| Infraestructura | Eventos | `InMemoryEventPublisher.cs`, `DeliveryAssignedHandler.cs` |

### Decisiones de implementación

- **Persistencia:** EF Core + PostgreSQL con `OwnsOne` para objetos de valor.
- **Migraciones:** generadas con `dotnet ef` y versionadas en el repo.
- **Adaptadores externos:** HTTP con `IHttpClientFactory`; en ausencia de
  `ExternalApis` configurado, la API usa dobles (modo demo).
- **Eventos:** publicador en memoria (`InMemoryEventPublisher`); se anota como
  riesgo residual RR-01 y se reemplazará por RabbitMQ.
- **Fitness function:** `LayerDependencyTests` verifica con NetArchTest que el
  dominio no dependa de infraestructura.

## 6. Estructura del repositorio

```text
/docs
  /actividad-1    Análisis del problema
  /actividad-2    Catálogo, escenarios, comparación, ADR-001, criterios
  /actividad-3    Flujo, lenguaje, modelo, invariantes, contextos, casos de uso, C4, ADR-002
  /actividad-4    Plan, riesgos, observabilidad, resultados, riesgos residuales, ADR-003
/src
  /Domain
    /Entregas     Delivery, IDs, VOs, DomainException
  /Application
    /Entregas     AssignCourierUseCase, Command, Result, Evento, /Ports
  /Infrastructure
    /Persistence  LastMileDbContext, EfDeliveryRepository, Configurations, Migrations
    /External     HttpCourierAvailabilityAdapter, HttpRouteCapacityAdapter, HttpStockReservationAdapter
    /Events       InMemoryEventPublisher, DeliveryAssignedHandler
  /Api
    /Controllers  DeliveriesController
    /Dtos         AssignCourierRequest
    /Middleware   ExceptionHandlingMiddleware
/tests
  /Domain.Test          DeliveryTests, DeliveryAddressTests, DeliveryWindowTests
  /Application.Tests    AssignCourierUseCaseTests + Fakes
  /Integration.Tests    AssignCourierEndpointTests + Fixtures
  /Architecture.Tests   LayerDependencyTests
```

## 7. Diagramas C4

Los diagramas C4 (niveles 1, 2 y 3) están en
`docs/actividad-3/07-c4-actualizado.md`.

## 8. Bounded contexts

Los contextos delimitados y el Context Map están en
`docs/actividad-3/05-bounded-contexts.md`.

## 9. Requisitos y verificación

- Catálogo de requisitos: `docs/actividad-2/01-catalogo-de-requisitos.md`.
- Escenarios de calidad: `docs/actividad-2/03-escenarios-de-calidad.md`.
- Criterios de verificación de la decisión:
  `docs/actividad-2/06-criterios-de-verificacion.md`.
- Escenarios de aceptación del dominio:
  `docs/actividad-3/04-invariantes-y-escenarios.md`.
- Resultados de pruebas de la Actividad 4:
  `docs/actividad-4/04-resultados-pruebas.md`.

## 10. Pruebas y verificación

| Suite | Tests | Propósito |
|---|---|---|
| `Domain.Tests` | 23 | Invariantes y transiciones de `Delivery` |
| `Application.Tests` | 7 | Caso de uso con dobles de los puertos |
| `Architecture.Tests` | 4 | Dirección de dependencias (dominio aislado) |
| `Integration.Tests` | 4 | Endpoint end-to-end con `WebApplicationFactory` |
| **Total** | **38** | ✅ |

Comando:

```bash
dotnet test
```

### Casos de error cubiertos

| Caso | Código HTTP |
|---|---|
| Entrega inexistente | 404 |
| `RequestedBy` vacío | 400 |
| Doble asignación | 409 |

## 11. Riesgos y observabilidad

- Riesgos y mitigaciones: `docs/actividad-4/02-riesgos-y-mitigaciones.md`.
- Observabilidad: `docs/actividad-4/03-observabilidad.md`.
- Riesgos residuales y próximos pasos:
  `docs/actividad-4/05-riesgos-residuales-y-proximos-pasos.md`.

Riesgos residuales principales:

| # | Riesgo | Próximo paso |
|---|---|---|
| RR-01 | Publicador de eventos en memoria | Reemplazar por RabbitMQ |
| RR-02 | Adaptadores HTTP sin reintentos | Agregar Polly |
| RR-03 | Sin autenticación | Agregar JWT y roles |
| RR-04 | Sin rate limiting | Rate limiter nativo de .NET 8 |
| RR-05 | Sin pruebas de carga | k6 o JMeter |
| RR-06 | Sin HTTPS en local | TLS en producción |
| RR-07 | PostgreSQL sin cifrado en reposo | TDE o cifrado de disco |

## 12. Estado y próximos pasos

- **Actividad 1:** completada.
- **Actividad 2:** completada.
- **Actividad 3:** completada (diseño de dominio + tests + documentación).
- **Actividad 4:** completada (vertical slice + persistencia + integración +
  pruebas + riesgos + defensa).

Próximos pasos priorizados:

1. Agregar JWT y roles (RR-03).
2. Reemplazar `InMemoryEventPublisher` por RabbitMQ (RR-01).
3. Agregar Polly a los adaptadores HTTP (RR-02).
4. Configurar HTTPS (RR-06).
5. Agregar rate limiting (RR-04).
6. Correr pruebas de carga con k6 (RR-05).
7. Implementar `StartDeliveryUseCase`, `ConfirmDeliveryUseCase`,
   `ReportIncidentUseCase`.
8. Configurar cifrado en reposo de PostgreSQL (RR-07).

## 13. Restricciones vigentes

- Cobranza delegada a pasarelas de pago (RES-01).
- Facturación contable delegada al ERP (RES-02).
- No se optimiza flota de larga distancia (RES-03).
- El ERP y el catálogo/e-commerce ya existen (RES-04).
- Los repartidores usan dispositivos móviles con datos y GPS (RES-05).
- Integración mediante REST/webhooks/eventos (RES-06).
- Inventario centralizado con sincronización periódica (RES-07).
- Normativa de protección de datos por confirmar (RES-08).