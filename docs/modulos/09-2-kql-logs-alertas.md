# LP9 · Módulo 2 · Analizar telemetría con logs y métricas (KQL, dashboards, workbooks, alertas)

Volver al [índice de LP9](09-observabilidad.md). Lab: [LP9-02 · KQL y alertas](../../labs/lp9-02-kql-logs/README.md).

> Contrastado el 01/12/2026 con [`AI-200T00A-09`](../AI-200T00A-09_Observe%20and%20troubleshoot%20apps%20on%20Azure.pdf) (módulo 2, diapositivas 16–29). Estructura según Microsoft Learn, módulo *Analyze app telemetry with logs and metrics* (https://learn.microsoft.com/en-us/training/modules/analyze-telemetry-logs-metrics/).

## Objetivos del módulo (Learn)
- Escribir consultas **KQL** sobre los logs de Application Insights.
- Explorar errores, cuellos de botella y tendencias.
- Construir **dashboards** de Azure con métricas y resultados de consultas.
- Crear **Workbooks** interactivos y con parámetros.
- Configurar **reglas de alerta** para fallos, degradación y anomalías.

Temas de la presentación (en este orden): Write basic KQL queries (2 diapositivas) · Explore logs for errors and performance (2) · Build dashboards for app telemetry · Set alerts for app failures and anomalies (2) · Exercise (30 min) · Knowledge check · Summary. Workbooks aparecen en objetivos, introducción y resumen, pero **no tienen diapositiva propia**.

## Dónde viven los datos
Application Insights (workspace-based) → **Log Analytics workspace** → tablas. Logs (KQL) se abre desde el propio recurso; en el modo KQL del editor. Las tablas que usa el lab:

| Tabla | Contenido | Columnas útiles |
|---|---|---|
| `requests` | Peticiones entrantes | `name`, `resultCode`, `success`, `duration` (ms), `cloud_RoleName`, `operation_Id` |
| `dependencies` | Llamadas salientes y spans internos | `name`, `target`, `type`, `duration`, `success`, `customDimensions` |
| `exceptions` | Excepciones | `type`, `outerMessage`, `operation_Id` |
| `traces` | Logs de texto | `message`, `severityLevel` |
| `customMetrics` | Métricas | `name`, `value` |

## Puntos clave añadidos por la presentación
- **Muestreo y exactitud**: con muestreo activo, los totales exactos salen de `sum(itemCount)`, no de `count()` (ejemplo del instructor: `exceptions | summarize exceptionCount = sum(itemCount) by bin(timestamp, 1h), type | render timechart`).
- `take` devuelve N filas arbitrarias; `top` N ordenadas por columna. `has` usa indexación por término (rápido); `contains` busca subcadena (lento). `render` se conserva al fijar la consulta en un dashboard.
- **Códigos de resultado en `dependencies`**: 429 = limitación de tasa (ajustar rendimiento o reintentos); 500 = fallo del lado servidor de la dependencia; timeout sin código = red o servicio saturado. Agrupar fallos por destino, código y servicio localiza el cuello de botella.
- **Dashboards**: tiles de varios recursos, actualización automática, pueden abarcar varias suscripciones y grupos de recursos. Se fijan gráficos desde el panel Metrics (tiempo de respuesta del servidor, solicitudes con error, fallos de dependencias, tasa de solicitudes); el agregado importa: avg = típico, sum = total, max = peor caso.
- **Dashboards frente a workbooks** (resumen del instructor): dashboards para salud de un vistazo, workbooks para investigación interactiva durante incidentes.
- **Alertas**: ámbito y condición, grupo de acciones y severidad 0–4. Tipos: de métrica (evalúa métricas a intervalos) y de búsqueda de logs (KQL, lógica compleja). Ejemplo del instructor: `requests | where success == false | summarize failedCount = count() by cloud_RoleName | where failedCount > 10`.
- **Grupos de acciones**: reutilizables, hasta **5 por regla**. Notificaciones: correo, SMS, push de la app móvil de Azure, voz. Acciones: Azure Function, Logic App, webhook, runbook de Automation, Event Hub.
- **Smart detection**: aprendizaje automático sin umbrales manuales; anomalías de fallos (tasa actual frente a línea base histórica) y de rendimiento (degradación gradual). Mejor junto a reglas manuales; el resumen recomienda reglas de búsqueda de logs para umbrales de SLA conocidos y smart detection para lo inesperado.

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

(El lab oficial **no** construye dashboards ni workbooks; la presentación tampoco trae demo ni diapositiva de workbooks: son teoría.)

## Alertas: action group + regla
| Pieza | Qué hace | Analogía |
|---|---|---|
| **Action group** | Quién recibe la notificación y cómo (email, SMS, webhook, Functions…) | `receiver` de Alertmanager |
| **Regla de búsqueda de logs** (*scheduled query rule*) | Ejecuta una consulta KQL cada *frecuencia* sobre una *ventana* y compara con un umbral | `PrometheusRule` con `expr` y `for` |
| Severidad | 0 crítico … 4 detallado (el lab usa 1) | `severity` label |

Lab: `pipeline-alerts-ag` (email) y `high-failure-rate-alert`: consulta `requests | where success == false`, cuenta > 10, cada 5 min con ventana 5 min, severidad 1. Comandos: `az monitor action-group create` y `az monitor scheduled-query create` (extensión `scheduled-query`).

Otros tipos de alerta (confirmados en el PDF): de métricas (umbral sobre una métrica) y detección de anomalías (smart detection, ver arriba).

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
Índice: preguntas 5 y 6, y el [knowledge check del módulo 2](09-observabilidad.md#knowledge-check-de-lp9-del-instructor-a-contestar-al-final-de-la-clase) (respuestas: tras la clase). Extra:
1. ¿Cómo uno `exceptions` con `requests`? Por `operation_Id`.
2. ¿Por qué p95/p99 junto a la media? Respuesta: tras la clase (enlaza con el knowledge check).
3. ¿Qué diferencia hay entre `summarize count()` y `count`? `summarize` con `by` agrupa; el operador `count` devuelve una sola fila con el total.
