# LP9 · Módulo 1 · Instrumentar una app con OpenTelemetry

Volver al [índice de LP9](09-observabilidad.md). Lab: [LP9-01 · OpenTelemetry](../../labs/lp9-01-opentelemetry/README.md).

> **Preparado el 01/12/2026 sin el PDF del instructor**: contrastar con `AI-200T00A-09_…` cuando llegue. Estructura según Microsoft Learn, módulo *Instrument an app with OpenTelemetry* (https://learn.microsoft.com/en-us/training/modules/instrument-app-opentelemetry/).

## Objetivos del módulo (Learn)
- Explicar cómo OpenTelemetry da observabilidad **neutral respecto al proveedor** a apps de IA distribuidas.
- Añadir y configurar el **Azure Monitor OpenTelemetry Distro**.
- Crear y gestionar **spans** y trazas personalizados.
- Exportar la telemetría a **Application Insights**.
- Usar los datos de traza para identificar y depurar problemas de rendimiento.

Unidades de Learn: Explore OpenTelemetry · Add the OpenTelemetry SDK · Configure spans and traces · Export telemetry to Azure Monitor · Debug distributed flows with trace data · Exercise · Assessment.

## Conceptos clave (con analogía K8s)
| Concepto | Qué es | Analogía |
|---|---|---|
| **Traza** (*trace*) | Recorrido completo de una petición; un `trace_id` | Seguir un request por varios pods con `traceparent` |
| **Span** | Una operación con inicio, duración, estado y atributos; tiene `parent` | Una línea de un access log con duración, pero anidable |
| **Span padre / hijo** | El hijo se crea dentro del contexto activo del padre | Pipeline: `process-documents` contiene `validate` → `enrich` → `store` |
| **Atributos** | Pares clave/valor de negocio (`document.id`, `enrichment.slow`) | Labels de Prometheus, pero **por evento** y sin riesgo de cardinalidad en el TSDB |
| **Resource** (`service.name`) | Quién emite | Label `job`/`app`; en Azure → `cloud_RoleName` en el Application Map |
| **Exporter** | Envía la telemetría a un backend | Remote-write / exporter |
| **Distro** | Paquete que ya trae SDK + exporter de Azure Monitor + autoinstrumentación (Flask, requests…) | Un Helm chart con valores sensatos en vez de montar los manifiestos a mano |
| Autoinstrumentación | Spans de peticiones HTTP sin escribir código | Un service mesh que da métricas sin tocar la app |
| Instrumentación manual | `tracer.start_as_current_span(...)` | Lo que añades tú para ver **tu** lógica |

## Código esencial (el del lab)
```python
from azure.monitor.opentelemetry import configure_azure_monitor
from azure.identity import DefaultAzureCredential

credential = DefaultAzureCredential(exclude_managed_identity_credential=True)
configure_azure_monitor(connection_string=connection_string, credential=credential)
```
- `configure_azure_monitor()` **una sola llamada**: configura el SDK, el exporter de Azure Monitor y la autoinstrumentación de Flask.
- Debe llamarse **antes de importar Flask** (el distro sustituye `flask.Flask` por una subclase instrumentada): por eso `app.py` hace `configure_telemetry()` y luego `from flask import Flask`. Error típico: importar Flask arriba y no ver las peticiones `POST /…` como `requests`.
- `OTEL_SERVICE_NAME` (variable de entorno, en `.env`) fija `cloud.role.name`.

```python
tracer = trace.get_tracer("document-pipeline")
with tracer.start_as_current_span("process-documents") as parent:
    parent.set_attribute("document.count", n)
    ...
    with tracer.start_as_current_span("enrich-document") as span:   # hijo automático
        span.set_attribute("enrichment.slow", True)
        span.set_status(StatusCode.OK)
```

## Autenticación
- Sin clave de instrumentación: `credential=` activa **Entra ID**; el principal necesita **Monitoring Metrics Publisher** en el recurso Application Insights.
- Local: `DefaultAzureCredential` usa la sesión de `az login`. En Azure (AKS con Workload Identity, Container Apps, Functions) usarías la identidad administrada: entonces **no** excluyas esa credencial.
- Por qué excluir `ManagedIdentityCredential` en local (guía del lab): sin ello, en cada exportación la cadena intenta alcanzar IMDS; esas llamadas HTTP fallidas aparecen como ruido en el Application Map.

## Dónde acaba cada cosa en Application Insights
| Origen OpenTelemetry | Tabla (Logs) | Se ve en |
|---|---|---|
| Span **SERVER** (petición entrante, `POST /process-documents`) | `requests` | Search, Performance, Failures |
| Span **INTERNAL / CLIENT / PRODUCER** (los spans del lab, llamadas salientes) | `dependencies` | Vista de transacción, Application Map |
| Excepciones registradas en el span | `exceptions` | Failures |
| Logs (`logging`) | `traces` | Logs |
| Métricas | `customMetrics` / `performanceCounters` | Metrics |
| Atributos del span | columna **`customDimensions`** | filtros y KQL |
| `trace_id` | `operation_Id` | unir tablas |

> Mapeo de span kinds a tablas según el modelo de datos de Application Insights; contrastar con https://learn.microsoft.com/en-us/azure/azure-monitor/app/data-model-complete si cae en el examen.

## Depurar con trazas (el caso del lab)
1. *Search* → abrir `POST /process-documents` → **vista de transacción de extremo a extremo**: raíz HTTP → `process-documents` → `validate/enrich/store`.
2. Los `enrich-document` ≥ 1,5 s señalan el cuello de botella (DOC-0003 y DOC-0005).
3. Confirmar con KQL agrupando por el atributo: `enrichment.slow=True` ≈ 1500 ms o más, `False` < 200 ms.

## Errores comunes
| Síntoma | Causa |
|---|---|
| `ValueError: APPLICATIONINSIGHTS_CONNECTION_STRING environment variable must be set` | No se hizo `source .env` en **esta** terminal |
| Estado de telemetría «no configurada» | Cadena de conexión ausente, o `ProxyTracerProvider` (no se llamó a `configure_telemetry()`) |
| No llegan datos | Batching: esperar 2–5 min; rol sin propagar; proxy bloqueando la ingesta |
| Consulta KQL vacía | Ventana `ago(1h)` corta o app no ejecutada; probar `ago(4h)` |
| Spans sin jerarquía | Se crearon fuera del `with` del padre |
| `IndentationError` | Tabs en lugar de espacios al pegar entre los marcadores BEGIN/END |

## Preguntas de repaso
Ver las del [índice](09-observabilidad.md#preguntas-de-repaso-propias-respuestas-a-confirmar-con-el-profesor) (1–4 y 7 son de este módulo). Extra:
1. ¿Por qué `configure_azure_monitor()` va antes de `import flask`? El distro parchea Flask al importarlo; si ya se importó sin parchear, no hay autoinstrumentación.
2. ¿Diferencia entre autoinstrumentación e instrumentación manual? La primera cubre frameworks/clientes conocidos; la segunda, tu lógica de negocio.
3. ¿Qué es un atributo y por qué es más útil que un mensaje de log? Es filtrable/agregable por KQL y viaja con el span.
