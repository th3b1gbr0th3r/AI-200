# LP9 · Módulo 2 · Analizar telemetría con logs y métricas (KQL, dashboards, workbooks, alertas)

Volver al [índice de LP9](09-observabilidad.md). Lab: [LP9-02 · KQL y alertas](../../labs/lp9-02-kql-logs/README.md).

> **Preparado el 01/12/2026 sin el PDF del instructor**: contrastar con `AI-200T00A-09_…`. Estructura según Microsoft Learn, módulo *Analyze app telemetry with logs and metrics* (https://learn.microsoft.com/en-us/training/modules/analyze-telemetry-logs-metrics/).

## Objetivos del módulo (Learn)
- Escribir consultas **KQL** sobre los logs de Application Insights.
- Explorar errores, cuellos de botella y tendencias.
- Construir **dashboards** de Azure con métricas y resultados de consultas.
- Crear **Workbooks** interactivos y con parámetros.
- Configurar **reglas de alerta** para fallos, degradación y anomalías.

Unidades de Learn: Write basic KQL queries · Explore logs for errors and performance · Build dashboards · Create workbooks · Set alerts · Exercise · Assessment.

## Dónde viven los datos
Application Insights (workspace-based) → **Log Analytics workspace** → tablas. Logs (KQL) se abre desde el propio recurso; en el modo KQL del editor. Las tablas que usa el lab:

| Tabla | Contenido | Columnas útiles |
|---|---|---|
| `requests` | Peticiones entrantes | `name`, `resultCode`, `success`, `duration` (ms), `cloud_RoleName`, `operation_Id` |
| `dependencies` | Llamadas salientes y spans internos | `name`, `target`, `type`, `duration`, `success`, `customDimensions` |
| `exceptions` | Excepciones | `type`, `outerMessage`, `operation_Id` |
| `traces` | Logs de texto | `message`, `severityLevel` |
| `customMetrics` | Métricas | `name`, `value` |

## Chuleta KQL para un perfil SysOps
KQL es un **pipeline** de operadores con `|`: igual que `cat | grep | awk | sort | uniq -c | head`, pero tipado y sobre tablas. Cada línea transforma la tabla de la anterior.

| Quiero… | Shell / PromQL | KQL |
|---|---|---|
| Filtrar (grep) | `grep ERROR` | `where success == false` |
| Texto contiene | `grep -i foo` | `where message has "foo"` (`has` por término, rápido; `contains` por subcadena, más lento) |
| Últimas N | `tail -n 20` | `take 20` (aleatorias) · `top 20 by timestamp desc` (ordenadas) |
| Ventana de tiempo | `--since 1h` | `where timestamp > ago(1h)` · `between (ago(4h) .. ago(1h))` |
| Elegir columnas (cut) | `cut -f1,3` | `project timestamp, name, duration` |
| Columna calculada | `awk '{print $2*1000}'` | `extend seconds = duration / 1000` |
| Contar por clave | `sort \| uniq -c` | `summarize count() by resultCode` |
| Contar con condición | — | `summarize fallos = countif(success == false) by cloud_RoleName` |
| Distintos | `sort -u` | `distinct cloud_RoleName` · `dcount(user_Id)` |
| Percentil (latencia de cola) | `histogram_quantile(0.95, …)` | `percentile(duration, 95)` |
| Serie temporal (`rate()[5m]`) | `rate(x[5m])` | `summarize count() by bin(timestamp, 5m)` |
| Gráfico | Grafana | `\| render timechart` |
| Ordenar | `sort -rn` | `order by failedCount desc` |
| Unir dos orígenes | — | `join kind=inner (…) on operation_Id` |
| Variable / subconsulta | variable de shell | `let ventana = 1h;` |
| Fila más reciente por grupo | — | `summarize arg_max(timestamp, *) by name` |
| Condicional | `if` | `iff(duration > 1000, "lento", "ok")` · `case(…)` |
| Leer un atributo del span | label | `tostring(customDimensions["document.id"])` |
| Dos tablas apiladas | `cat a b` | `union requests, dependencies` |

Reglas que fallan en examen y en vivo:
- Los atributos de `customDimensions` son **dinámicos**: castear (`tostring(...)`, `toint(...)`) antes de agrupar o comparar.
- `duration` en App Insights está en **milisegundos**.
- `join` por defecto es `innerunique` (deduplica la clave izquierda); el lab usa `kind=inner`. Si ambas tablas tienen `name`, **renombra** con `project requestName = name` antes (si no, colisión de columna).
- `summarize … by bin(timestamp, 1h)` agrupa por cubos horarios.
- Los operadores van **encadenados con `|`**, y la tabla va primero (no hay `SELECT`).

### Las 4 consultas del lab, explicadas
```kusto
requests
| where success == false
| summarize failedCount = count() by cloud_RoleName, resultCode
| order by failedCount desc
```
Fallos por servicio y código (≈ `kubectl get events | grep Warning | sort | uniq -c`).

```kusto
requests
| summarize requestCount = count(), avgDuration = avg(duration), p95Duration = percentile(duration, 95)
    by bin(timestamp, 1h), cloud_RoleName
| order by timestamp desc
```
Volumen y latencia. Un hueco grande entre media y p95 = pocas peticiones muy lentas.

```kusto
exceptions
| join kind=inner (requests | project requestName = name, operation_Id, cloud_RoleName) on operation_Id
| summarize exceptionCount = count() by requestName, exceptionType = type, cloud_RoleName
| order by exceptionCount desc
| take 15
```
Qué operación genera qué excepción (se une por el `trace_id`).

```kusto
dependencies
| summarize callCount = count(), avgDuration = avg(duration),
    p50 = percentile(duration, 50), p95 = percentile(duration, 95), p99 = percentile(duration, 99)
    by target, type
| order by p95 desc
```
Latencia por dependencia (DB, API, modelo).

## Dashboards y workbooks
| | Dashboard de Azure | Workbook |
|---|---|---|
| Qué es | Cuadrícula de «tiles» que se fijan desde Logs/Metrics | Informe interactivo con texto, parámetros y varias consultas |
| Parámetros | Limitados | Sí (rango de tiempo, servicio…) |
| Analogía | Dashboard fijo de Grafana | Grafana con variables (`$service`) + notas |
| Uso | Pantalla de operaciones | Investigación guiada / post-mortem |

(El lab oficial **no** construye dashboards ni workbooks; son teoría de Learn: contrastar con el PDF si hay demo.)

## Alertas: action group + regla
| Pieza | Qué hace | Analogía |
|---|---|---|
| **Action group** | Quién recibe la notificación y cómo (email, SMS, webhook, Functions…) | `receiver` de Alertmanager |
| **Regla de búsqueda de logs** (*scheduled query rule*) | Ejecuta una consulta KQL cada *frecuencia* sobre una *ventana* y compara con un umbral | `PrometheusRule` con `expr` y `for` |
| Severidad | 0 crítico … 4 detallado (el lab usa 1) | `severity` label |

Lab: `pipeline-alerts-ag` (email) y `high-failure-rate-alert`: consulta `requests | where success == false`, cuenta > 10, cada 5 min con ventana 5 min, severidad 1. Comandos: `az monitor action-group create` y `az monitor scheduled-query create` (extensión `scheduled-query`).

Otros tipos de alerta (contrastar con el PDF): de métricas (umbral sobre una métrica) y de detección de anomalías (smart detection, dinámicos).

## Errores comunes
| Síntoma | Causa |
|---|---|
| Resultados vacíos | Esperar 2–5 min; ampliar el selector de tiempo; **modo KQL** (no «Simple») |
| `Failed to parse query` | Falta el `\|` entre operadores o se usó SQL |
| Columna ambigua al unir | `name` en ambas tablas → `project` con alias |
| `az monitor scheduled-query` no existe | Falta `az extension add --name scheduled-query` |
| El comando pide extensión preview | `az config set extension.dynamic_install_allow_preview=true` (guía del lab) |
| La alerta no se dispara | Umbral > 10 en la ventana de 5 min: con 3 ejecuciones del generador hay ~12 fallos, pero según cuándo caigan en la ventana puede no superar el umbral (el correo es opcional para el lab) |

## Preguntas de repaso
Índice: preguntas 5 y 6. Extra:
1. ¿Cómo uno `exceptions` con `requests`? Por `operation_Id`.
2. ¿Por qué p95/p99 junto a la media? Para ver la latencia de cola.
3. ¿Qué diferencia hay entre `summarize count()` y `count`? `summarize` con `by` agrupa; el operador `count` devuelve una sola fila con el total.
