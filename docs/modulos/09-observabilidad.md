# LP9 · Observabilidad: instrumentar y diagnosticar apps de IA

Notas preparadas el 01/12/2026 a partir de Microsoft Learn y contrastadas después con la presentación del instructor.

> Contrastado el 01/12/2026 con la presentación del instructor [`AI-200T00A-09`](../AI-200T00A-09_Observe%20and%20troubleshoot%20apps%20on%20Azure.pdf) (29 págs.): mismos 2 módulos y mismo orden que la ruta de Learn (`learn.wwl.observe-troubleshoot-apps`, actualizada el 28/10/2026) y la guía de estudio del examen. Las preguntas de repaso de abajo son **propias**.

Fuentes (verificadas hoy):
- Ruta: https://learn.microsoft.com/en-us/training/paths/observe-troubleshoot-apps/
- Módulo 1: https://learn.microsoft.com/en-us/training/modules/instrument-app-opentelemetry/ (9 unidades, ~79 min)
- Módulo 2: https://learn.microsoft.com/en-us/training/modules/analyze-telemetry-logs-metrics/ (9 unidades, ~82 min)
- Guía de estudio AI-200: https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/ai-200

## Peso en el examen
Dominio **«Secure, monitor, and troubleshoot Azure solutions» (20–25 %)**, subapartado *Monitor and troubleshoot*. Los dos únicos puntos del examen para LP9, literales de la guía de estudio:
1. *Trace distributed systems by using OpenTelemetry SDKs.*
2. *Write KQL queries to analyze logs and metrics.*

(El otro subapartado del dominio, secretos con Key Vault y App Configuration, es LP8.) El LP3 (AKS) ya citaba «monitor and troubleshoot … inspecting logs, events, and end-to-end connectivity»; aquí se sube un nivel: telemetría desde el **código**.

## Idea del bloque
En K8s observas desde fuera: métricas del kubelet/cAdvisor, logs de stdout, probes. Una app de IA tiene fallos que **no se ven desde fuera**: una etapa (enriquecer, llamar al modelo, buscar en el índice) tarda 3 s en 2 de cada 5 documentos y el pod está «Running» y con CPU normal. Hay que **instrumentar el código** (trazas con spans y atributos de negocio) y luego **consultarlo** (KQL) y **actuar** (alertas).

## Agenda (2 módulos, 1 lab cada uno, ~30 min por lab según el PDF)
| Módulo | Tema | Notas | Lab |
|---|---|---|---|
| 1 | Instrumentar una app con OpenTelemetry (Azure Monitor OpenTelemetry Distro, spans, exportar a Application Insights, depurar flujos con trazas) | [09-1-opentelemetry.md](09-1-opentelemetry.md) | [LP9-01 · OpenTelemetry](../../labs/lp9-01-opentelemetry/README.md) |
| 2 | Analizar telemetría con logs y métricas (KQL, errores y rendimiento, dashboards, workbooks, alertas) | [09-2-kql-logs-alertas.md](09-2-kql-logs-alertas.md) | [LP9-02 · KQL y alertas](../../labs/lp9-02-kql-logs/README.md) |

El PDF solo enlaza 2 ejercicios («Instrument an app with OpenTelemetry» y «Query logs with KQL», 30 min cada uno): coinciden con los de arriba. El índice de la guía oficial (https://microsoftlearning.github.io/mslearn-azure-ai/) lista **solo estos 2 ejercicios** en «Observabilidad (instrument-observe)»: no hay ejercicio opcional extra.

## Mapa mental SysOps/K8s → Azure Monitor
| Lo que ya conoces | Equivalente en este LP |
|---|---|
| Prometheus + exporters (pull, métricas) | OpenTelemetry SDK (**push** de trazas, métricas y logs) |
| Sidecar/DaemonSet del agente de logs, OTel Collector | El **Distro** en el propio proceso: no hay Collector en el lab |
| Jaeger / Tempo | Application Insights: *Search* y vista de transacción de extremo a extremo |
| Loki + LogQL / PromQL | Log Analytics + **KQL** |
| Grafana (dashboards) | Dashboards de Azure y **Workbooks** |
| PrometheusRule + Alertmanager (receiver) | **Scheduled query rule** + **action group** |
| `traceparent` en cabeceras (W3C) | `operation_Id` = trace id; `operation_ParentId` = span padre |
| Label `app=…` / `job=…` | `service.name` → `cloud_RoleName` |
| Etiquetas de métricas | `customDimensions` (atributos del span) |

## Autenticación (conecta con LP8 y con todo el curso)
La telemetría se publica **sin clave de instrumentación**: `DefaultAzureCredential` + rol **Monitoring Metrics Publisher** sobre el recurso de Application Insights. Misma idea de siempre: RBAC de datos en lugar de un `Secret` con cadena de conexión. La cadena de conexión solo dice *adónde* enviar; con Entra activo no autoriza por sí sola (verificar en Learn si Application Insights acepta o rechaza telemetría sin token cuando se fuerza «Entra only»; el lab no lo fuerza).

## Coste (resumen; detalle en cada lab)
Application Insights moderno es **workspace-based**: la telemetría se guarda en un **Log Analytics workspace** y se factura por **GB ingeridos** (más retención por encima del periodo incluido). El lab genera KB, no GB: coste esperado de céntimos; **importe y GB gratuitos no verificados hoy**, ver https://azure.microsoft.com/pricing/details/monitor/. Una regla de alerta de búsqueda de logs tiene su propio cargo mensual por regla (no verificado).

## Qué trae la presentación (resumen por módulo)
**Módulo 1 · OpenTelemetry**
- OpenTelemetry: framework neutral, mantenido por la CNCF (Microsoft es miembro Platinum); instrumentas una vez y exportas a cualquier backend compatible.
- Tres pilares: trazas (recorrido completo), métricas (agregados numéricos), logs (eventos con marca de tiempo). Componentes: APIs (interfaces), SDKs (proceso y exportación), librerías de instrumentación, exportadores.
- Autoinstrumentación (por configuración, sin tocar código, poco personalizable) frente a SDK manual (control total de spans, atributos y muestreo). El Distro empaqueta SDK + exportador + autoinstrumentación.
- Cadena de conexión: **variable de entorno** = enfoque recomendado en producción. Identidad del servicio con `Resource` (`service.name`, `service.namespace`, `service.instance.id`) para el Application Map.
- Un *tracer* por servicio; `SpanKind` decide la tabla (SERVER a `requests`, CLIENT a `dependencies`); spans anidados = jerarquía sin referencias explícitas; el SDK registra excepciones y marca error si no se controlan.
- Exportación directa al endpoint de Application Insights; almacenamiento offline hasta **48 h** si se pierde conectividad. Muestreo: porcentaje fijo o limitado por tasa (por defecto en el Distro de Python); **las métricas nunca se muestrean**, solo las trazas.
- Depurar: Application Map, vista de transacción (cascada), `customDimensions` (tokens, modelo); KQL uniendo `requests` y `dependencies` por `operation_Id`. Vigilar: timeouts de embeddings, arranques en frío de búsqueda, límites de tasa del LLM.

**Módulo 2 · KQL, dashboards y alertas**
- KQL: modelo de tuberías (tabla y operadores con `|`). Tablas: `requests`, `dependencies`, `exceptions`, `traces`. Operadores: `where`, `project`, `take` frente a `top`, `has` (indexado, rápido) frente a `contains` (subcadena, lento), `summarize` con `count()`/`avg()`/`percentile()`, `bin()`, `render` (se conserva al fijar el gráfico).
- Con muestreo activo se usa `sum(itemCount)` en lugar de `count()` para totales exactos; unir tablas por `operation_Id` renombrando columnas en las subconsultas.
- Latencia de dependencias: los percentiles destapan los valores atípicos que la media oculta. Códigos: 429 = limitación de tasa (ajustar rendimiento o reintentos); 500 = fallo del lado servidor de la dependencia; timeout sin código = red o servicio saturado.
- Dashboards: se pueden fijar métricas (tiempo de respuesta, solicitudes con error, fallos de dependencias, tasa de solicitudes), abarcan varias suscripciones y grupos de recursos; el tipo de agregación importa (avg = comportamiento típico, sum = total, max = peor caso). Dashboards = vistazo rápido; workbooks = investigación interactiva con parámetros.
- Alertas: ámbito + condición, grupo de acciones + severidad (0–4). Tipos: de métrica y de búsqueda de logs (KQL). Un grupo de acciones es reutilizable (hasta **5 por regla**): correo, SMS, push, voz; Function, Logic App, webhook, runbook de Automation, Event Hub. Smart detection: anomalías de fallos (frente a la línea base) y de rendimiento (degradación gradual); mejor junto a reglas manuales.
- Nota: la presentación no tiene diapositiva propia de workbooks (solo los menciona en objetivos, introducción y resumen).

## Preguntas de repaso (propias; respuestas a confirmar con el profesor)
| # | Pregunta | Respuesta propuesta |
|---|---|---|
| 1 | Quieres saber qué etapa de un pipeline de documentos causa la latencia. ¿Qué añades al código? | Spans hijos por etapa con atributos (`document.id`, `enrichment.slow`) bajo un span padre del lote |
| 2 | La app corre en local con `az login`. ¿Qué credencial pasas al distro y por qué excluyes la managed identity? | `DefaultAzureCredential(exclude_managed_identity_credential=True)`: evita llamadas fallidas a IMDS en cada exportación (ruido en el Application Map) |
| 3 | ¿Qué rol necesita el principal para publicar telemetría sin clave? | Monitoring Metrics Publisher sobre Application Insights |
| 4 | ¿Dónde aparecen en KQL los spans propios (internos)? | Respuesta: tras la clase (enlaza con el knowledge check, pregunta 2 del módulo 1) |
| 5 | ¿Por qué p95 y no solo la media? | Respuesta: tras la clase (enlaza con el knowledge check, pregunta 2 del módulo 2) |
| 6 | ¿Qué dos recursos hacen falta para que una alerta envíe un correo? | Action group (a quién) + regla de alerta (cuándo); en el lab `pipeline-alerts-ag` y `high-failure-rate-alert` |
| 7 | La consulta no devuelve nada recién ejecutada la app. ¿Qué compruebas? | Esperar 2–5 min (batching), ampliar `ago(…)`, cadena de conexión, rol |

## Preguntas de debate (las del PDF, diapositiva «Group discussion»)
1. Tu equipo despliega un pipeline de IA y decide depender solo de dashboards de Azure para monitorizar. ¿Qué carencias esperas en el primer incidente de producción y cómo diseñarías una estrategia que cubra la vigilancia diaria **y** la investigación de incidentes?
2. Al instrumentar una app distribuida hay que decidir qué trazar y medir y qué dejar fuera. ¿Cómo equilibras el valor de la telemetría detallada frente al coste del volumen de datos, la sobrecarga de rendimiento y el ruido de las alertas?

Extra, propias (no vienen en el PDF):
1. ¿Qué atributos de negocio merece la pena poner en un span de IA (modelo, tokens, documento) y cuáles pueden filtrar datos sensibles?
2. ¿Qué haría una alerta basada en recuento frente a una basada en percentil de latencia en una app con ráfagas?
3. Traza completa de cada petición frente a muestreo: ¿cuándo compensa pagar la ingesta?

## Knowledge check de LP9 (del instructor, a contestar al final de la clase)
Fuente: [`LP9 - Knowledge check.pdf`](../LP9%20-%20Knowledge%20check.pdf). **Sin respuestas a propósito**: las contesta el alumno tras la clase.

**Módulo 1**
1. ¿Qué estándar usa OpenTelemetry para propagar el contexto de traza entre servicios? A. cabeceras B3 de OpenTracing · B. W3C TraceContext con cabeceras `traceparent` · C. propagación binaria de OpenCensus.
2. Una app Python crea un span con `kind=SpanKind.CLIENT`. ¿En qué tabla de Application Insights aparece? A. `requests` · B. `traces` · C. `dependencies`.

**Módulo 2**
3. Tu app de IA usa Application Insights con muestreo activo y necesitas un recuento exacto de excepciones en 24 h. ¿Qué agregación KQL da resultados exactos? A. `sum(itemCount)` · B. `count()` · C. `dcount(type)`.
4. Un desarrollador ve tiempos medios aceptables, pero los usuarios notan respuestas lentas ocasionales. ¿Qué función KQL muestra el tiempo de respuesta del 5 % de peticiones más lentas? A. `avg()` · B. `percentile(duration, 95)` · C. `max(duration)`.

Respuestas: tras la clase.
