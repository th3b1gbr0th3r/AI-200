# LP9 · Observabilidad: instrumentar y diagnosticar apps de IA

Notas preparadas el 01/12/2026 **sin la presentación del instructor** (el PDF `AI-200T00A-09_…` no estaba en el repo: lo tiene el alumno en Drive).

> **AVISO — contrastar con el PDF.** La estructura de módulos de abajo sale de la ruta de Microsoft Learn *Observe and troubleshoot apps on Azure* (`learn.wwl.observe-troubleshoot-apps`, 2 módulos, actualizada en Learn el 28/10/2026) y de la guía de estudio del examen. Cuando llegue el PDF hay que comprobar: nº de módulos, orden, preguntas de debate y test de la presentación, y si el docente añade algo (p. ej. trazado de agentes en Foundry). Hasta entonces, las preguntas de repaso son **propias** y las respuestas son **a confirmar con el profesor**.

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

## Agenda (2 módulos, 1 lab cada uno)
| Módulo | Tema | Notas | Lab |
|---|---|---|---|
| 1 | Instrumentar una app con OpenTelemetry (Azure Monitor OpenTelemetry Distro, spans, exportar a Application Insights, depurar flujos con trazas) | [09-1-opentelemetry.md](09-1-opentelemetry.md) | [LP9-01 · OpenTelemetry](../../labs/lp9-01-opentelemetry/README.md) |
| 2 | Analizar telemetría con logs y métricas (KQL, errores y rendimiento, dashboards, workbooks, alertas) | [09-2-kql-logs-alertas.md](09-2-kql-logs-alertas.md) | [LP9-02 · KQL y alertas](../../labs/lp9-02-kql-logs/README.md) |

El índice de la guía oficial (https://microsoftlearning.github.io/mslearn-azure-ai/) lista **solo estos 2 ejercicios** en «Observabilidad (instrument-observe)»: no hay ejercicio opcional extra.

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

## Preguntas de repaso (propias; respuestas a confirmar con el profesor)
| # | Pregunta | Respuesta propuesta |
|---|---|---|
| 1 | Quieres saber qué etapa de un pipeline de documentos causa la latencia. ¿Qué añades al código? | Spans hijos por etapa con atributos (`document.id`, `enrichment.slow`) bajo un span padre del lote |
| 2 | La app corre en local con `az login`. ¿Qué credencial pasas al distro y por qué excluyes la managed identity? | `DefaultAzureCredential(exclude_managed_identity_credential=True)`: evita llamadas fallidas a IMDS en cada exportación (ruido en el Application Map) |
| 3 | ¿Qué rol necesita el principal para publicar telemetría sin clave? | Monitoring Metrics Publisher sobre Application Insights |
| 4 | ¿Dónde aparecen en KQL los spans propios (internos)? | En `dependencies` (los de tipo SERVER, en `requests`); los atributos en `customDimensions` |
| 5 | ¿Por qué p95 y no solo la media? | La media oculta la cola: pocas peticiones lentas (latencia de cola) |
| 6 | ¿Qué dos recursos hacen falta para que una alerta envíe un correo? | Action group (a quién) + regla de alerta (cuándo); en el lab `pipeline-alerts-ag` y `high-failure-rate-alert` |
| 7 | La consulta no devuelve nada recién ejecutada la app. ¿Qué compruebas? | Esperar 2–5 min (batching), ampliar `ago(…)`, cadena de conexión, rol |

## Preguntas de debate (propuestas, a sustituir por las del PDF)
1. ¿Qué atributos de negocio merece la pena poner en un span de IA (modelo, tokens, documento) y cuáles pueden filtrar datos sensibles?
2. ¿Qué haría una alerta basada en recuento frente a una basada en percentil de latencia en una app con ráfagas?
3. Traza completa de cada petición frente a muestreo: ¿cuándo compensa pagar la ingesta?
