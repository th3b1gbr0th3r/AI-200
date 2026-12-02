# Lab LP9-02 · Query logs with KQL (plataforma: lab de LP9M02)

- **Guía oficial:** https://microsoftlearning.github.io/mslearn-azure-ai/instructions/instrument-observe/02-query-logs-kql.html (fuente Markdown: `instructions/instrument-observe/02-query-logs-kql.md`; las consultas y comandos de este README están copiados literales de ahí).
- **Estado: HECHO en parte (01/12/2026)**, en clase (lab 24 de la plataforma). Hechos y verificados: pasos 1-8 (telemetría, las 4 consultas KQL desde consola y el action group). **Paso 9 (regla de alerta) NO ejecutado.** Cleanup: borrado lanzado; verificación final incompleta porque la plataforma retiró los permisos (ver Cleanup).
- **Notas teóricas:** [09-2-kql-logs-alertas.md](../../docs/modulos/09-2-kql-logs-alertas.md) (incluye la **chuleta KQL**). Índice: [09-observabilidad.md](../../docs/modulos/09-observabilidad.md).
- **Duración:** la guía dice ~20 min; **prever 35–45 min** (espera de telemetría y alerta). **Origen MIT** de `azdeploy.py` y `client/`: ver [`../NOTICE.md`](../NOTICE.md). Zip original: `analyze-logs-python.zip` (de `https://github.com/MicrosoftLearning/mslearn-azure-ai/raw/main/downloads/python/analyze-logs-python.zip`; ya descomprimido aquí; no se ha ejecutado nada de su contenido).
- **Diferencia con el lab 01:** aquí **no pegas código**: `client/app.py` es un generador de telemetría ya escrito (15 requests, 12 dependencies, 5 exceptions por ejecución). El trabajo es escribir y entender consultas KQL y crear una **alerta**.

Cada paso: **por qué → comando → salida → qué mirar → comprobación**.

## Qué se construye
```
azdeploy.py 1 → RG + Application Insights appi-exercise-<hash>
azdeploy.py 2 → rol Monitoring Metrics Publisher
azdeploy.py 3 → comprobar
azdeploy.py 4 → .env con APPLICATIONINSIGHTS_CONNECTION_STRING, RESOURCE_GROUP, APPINSIGHTS_NAME, APPINSIGHTS_RESOURCE_ID, ALERT_EMAIL
client/app.py ×3 → telemetría sintética (servicios api-gateway, doc-processor, auth-service; códigos 200/429/500)
Portal → Logs: 4 consultas KQL
az monitor action-group create → pipeline-alerts-ag (email)
az monitor scheduled-query create → high-failure-rate-alert (>10 fallos en 5 min, severidad 1)
```
Dependencias del cliente: `azure-identity==1.25.2`, `azure-monitor-opentelemetry==1.8.6`, `opentelemetry-api==1.39.0`, `opentelemetry-sdk==1.39.0`.

### Recursos con coste
| Recurso | Coste | Nota |
|---|---|---|
| Application Insights `appi-exercise-<hash>` | Ingesta por GB en su workspace | Telemetría de KB: céntimos. **No verificado** (tarifa y GB gratuitos: https://azure.microsoft.com/pricing/details/monitor/) |
| Log Analytics workspace | Ingesta/retención | Mismo aviso que en el lab 01: **puede crearse fuera del RG del lab** (por defecto, si la extensión no recibe `--workspace`). Comprobar en paso 4 y Cleanup. *No verificado* |
| Action group `pipeline-alerts-ag` | Los correos tienen cuota gratuita (no verificada) | Dentro del RG |
| **Regla de alerta de logs** `high-failure-rate-alert` | **Cargo por regla y mes, según frecuencia (cada 5 min)**; no verificado el importe | Dentro del RG; **borrar el RG al terminar para que deje de evaluarse** |

## Antes de empezar (confirmar con el alumno)
| Qué | Valor | Nota |
|---|---|---|
| Suscripción | La del lab | `az account show` |
| Resource group | `rg-ai200-lp9-kql` (o el de la plataforma) | Se borra entero al final |
| Región | `eastus` (la impone la guía de la plataforma de LP9) | |
| Python / CLI / VS Code | 3.12.3 / 2.92.0 / 1.145.0 (verificado) | OK |
| Extensiones CLI | `application-insights` y `scheduled-query`: **por instalar** | Paso 2 |
| Correo | `ALERT_EMAIL` = el usuario de `az account show` | Si es un usuario temporal del lab, **puede no tener buzón**: la alerta se crea igual, el correo quizá no llegue. No es objetivo del lab recibirlo |
| Salida a Internet | HTTPS a `*.applicationinsights.azure.com` | Ver paso 5 |

---

## Paso 0 · Terminal
```bash
cd ~/claude/AI-200-Developing/labs/lp9-02-kql-logs
deactivate 2>/dev/null
export REQUESTS_CA_BUNDLE=/etc/ssl/certs/ca-certificates.crt
```
✅ **Comprobación:** `ls` muestra `azdeploy.py` y `client`.

## Paso 1 · `az login`
```bash
az logout
az login
az account show --query "{sub:name, user:user.name}" -o table
```
Salida real (01/12/2026, saneada):
```text
[1] *  XLabs-<n>   <sub-id>   Lab Directory
Sub        User
XLabs-<n>  XLab-<id>@xtremelabs.us
```
**La plataforma da un entorno nuevo por lab** (suscripción y usuario distintos de los del lab 23): hay que repetir `az login` y **volver a cargar el `.env`** de este lab (ver la incidencia del paso 6). La suscripción llega vacía.

✅ **Comprobación:** suscripción del lab, no la de empresa.

## Paso 2 · Proveedores y extensiones
**Por qué:** proveedores para crear el recurso; `application-insights` para `azdeploy.py`; `scheduled-query` para crear la regla de alerta (paso 9).
```bash
az provider register --namespace Microsoft.Insights
az provider register --namespace Microsoft.OperationalInsights
az extension add --name application-insights
az extension add --name scheduled-query
```
✅ **Comprobación (solo lectura):**
```bash
az provider show -n Microsoft.Insights --query registrationState -o tsv
az provider show -n Microsoft.OperationalInsights --query registrationState -o tsv
az extension list --query "[?name=='application-insights'||name=='scheduled-query'].name" -o tsv
```
Esperado: `Registered` ×2 y las dos extensiones. Si falta alguna, repite `az extension add`.

## Paso 3 · Región y grupo en `azdeploy.py`
```bash
sed -i 's/<your-resource-group-name>/rg-ai200-lp9-kql/; s/<your-azure-region>/eastus/' azdeploy.py
grep -nE '^(rg|location) =' azdeploy.py
```
✅ **Comprobación:** ambos valores sin `<your-…>`. Usa los de la plataforma si los impone.

Salida real (01/12/2026):
```text
$ az extension add --name scheduled-query
No stable version of 'scheduled-query' to install. Preview versions allowed.
The installed extension 'scheduled-query' is in preview.
5:rg = "rg-ai200-lp9-kql"  # Resource Group name
6:location = "eastus"   # Azure region for the resources
```
Extensiones: `application-insights 1.2.3` y `scheduled-query 1.0.0b2` (preview). Proveedores ya `Registered` en la suscripción nueva.

## Paso 4 · Crear Application Insights, rol y `.env` (`azdeploy.py` 1 → 2 → 3 → 4)
```bash
python3 azdeploy.py      # 1 → 2 → 3 → 4 → 5 (salir)
source .env
[ -n "${APPLICATIONINSIGHTS_CONNECTION_STRING:-}" ] && echo "cadena definida"
echo "$RESOURCE_GROUP"; echo "$APPINSIGHTS_NAME"
```
Salida real (01/12/2026, **entorno de lab nuevo**: suscripción `XLabs-<n>` distinta de la del lab 23, usuario `XLab-<id>`; cadena recortada):
```text
Application Insights Connection Information
Connection string: InstrumentationKey=<…>
Authentication: Microsoft Entra ID (DefaultAzureCredential)
Environment variables saved to .env and .env.ps1
```
Comprobación con `az`: `appi-exercise-170d02b8` en `rg-ai200-lp9-kql` y, como en el lab 23, el workspace en un RG gestionado `ai_appi-exercise-170d02b8_<guid>_managed`. Rol: `Monitoring Metrics Publisher`, `principalType: User`, ámbito = el Application Insights.

**El rol, explicado** (definición real con `az role definition list --name "Monitoring Metrics Publisher"`):
```text
dataActions: Microsoft.Insights/Metrics/Write, Microsoft.Insights/Telemetry/Write
actions:     Microsoft.Insights/Register/Action, Microsoft.Support/*, Microsoft.Resources/subscriptions/resourceGroups/read
```
- Solo **escribe** telemetría (plano de datos); no lee ni gestiona. Mínimo privilegio para quien produce datos.
- **Rol ≠ asignación.** El rol es una lista de permisos sin dueño (≈ `ClusterRole`). La opción 2 crea una **asignación** = principal (tu *object ID* de Entra, `az ad signed-in-user show --query id`) + rol + ámbito (≈ `RoleBinding`).
- Para **ver** los logs (portal, KQL) sirve otro rol: el usuario del lab ya trae **Contributor** en la suscripción. Contributor tiene `actions: *` pero **ningún `dataAction`**: por eso no basta para *enviar* telemetría.
- `ALERT_EMAIL` = `az account show --query user.name` → el **usuario del lab**, no un correo personal.

**Qué mirar:** el script imprime el inicio de la cadena de conexión: no la copies. **`ALERT_EMAIL` es tu correo**: no lo muestres en salidas que se suban. Para comprobar que existe sin verlo: `[ -n "${ALERT_EMAIL:-}" ] && echo "email definido"`.

✅ **Comprobación (solo lectura):**
```bash
az monitor app-insights component show -g $RESOURCE_GROUP --app $APPINSIGHTS_NAME --query "{estado:provisioningState, workspace:workspaceResourceId}" -o json
az role assignment list --scope $APPINSIGHTS_RESOURCE_ID --query "[].roleDefinitionName" -o tsv
```
Esperado: `Succeeded`, workspace (anota **en qué RG está**) y `Monitoring Metrics Publisher`. Rol vacío → relanza la opción 2 y espera propagación.

## Paso 5 · Comprobar la salida a la ingesta (proxy)
```bash
ING=$(printf '%s' "$APPLICATIONINSIGHTS_CONNECTION_STRING" | tr ';' '\n' | sed -n 's/^IngestionEndpoint=//p')
curl -m 20 -s -o /dev/null -w "%{http_code}\n" "$ING"
```
Esperado: un código HTTP cualquiera (404/200). `000` o error de certificado → ver el paso 5 del [lab 01](../lp9-01-opentelemetry/README.md#paso-5--comprobar-la-salida-a-la-ingesta-anticipar-el-proxy).

## Paso 6 · Generar telemetría (3 ejecuciones)
**Por qué:** el generador crea spans que caen en `requests`, `dependencies` y `exceptions`, con fallos (500, 429) y latencias altas para que haya algo que analizar.
```bash
cd client
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python app.py
python app.py
python app.py
```
Salida real (01/12/2026), igual en cada ejecución:
```text
Generating telemetry data for Application Insights...

Generating request telemetry...
  Created 15 request spans (11 succeeded, 4 failed)
Generating dependency telemetry...
  Created 12 dependency spans (3 with high latency)
Generating exception telemetry...
  Created 5 exception spans

Telemetry generation complete.
Wait 2-3 minutes for the data to appear in Application Insights before running queries.
```

> ⚠️ **Incidencia real (01/12/2026): «la app funciona pero no llega telemetría».** Tras 8 ejecuciones y más de 7 minutos, `union requests, dependencies, exceptions | count` seguía en **0**.
> - **Causa:** la terminal era la del lab 23 y tenía cargado **su** `.env`. `azdeploy.py` escribe el `.env` en disco pero **no lo carga** en la terminal; el `source .env` de este lab no se había ejecutado. La app enviaba a `appi-exercise-865802c3`, ya borrado y de otra suscripción.
> - **Por qué no hubo error:** el generador solo comprueba que la variable **exista**; el exportador envía en segundo plano y no avisa en pantalla.
> - **Diagnóstico** (sin mostrar la cadena):
>   ```bash
>   echo "APPINSIGHTS_NAME=${APPINSIGHTS_NAME:-NO DEFINIDA}"     # el .env del lab 23 no define esta variable
>   . <(sed -n 's/^export APPLICATIONINSIGHTS_CONNECTION_STRING=/LAB24=/p' ../.env)
>   [ "$APPLICATIONINSIGHTS_CONNECTION_STRING" = "$LAB24" ] && echo "OK: apunta al lab 24" || echo "MAL: apunta a otro recurso (lab 23)"
>   ```
>   Salida: `APPINSIGHTS_NAME=NO DEFINIDA` y `MAL: apunta a otro recurso (lab 23)`.
> - **Solución:** `source ../.env` y volver a generar.
> - **Lección:** con varios labs seguidos, **terminal nueva por lab** o `source .env` justo antes de ejecutar. Analogía K8s: un `kubectl` con el `KUBECONFIG` de otro clúster: el comando «funciona», pero contra el sitio equivocado.
```text
Generating telemetry data for Application Insights...
Generating request telemetry...
  Created 15 request spans (11 succeeded, 4 failed)
Generating dependency telemetry...
  Created 12 dependency spans (N with high latency)
Generating exception telemetry...
  Created 5 exception spans
Telemetry generation complete.
Wait 2-3 minutes for the data to appear in Application Insights before running queries.
```
(Fallos: los índices 3, 7, 11 y 13 de cada tanda → 4 por ejecución: **12 en total tras 3 ejecuciones**. Se deduce del código de `analyze_logs_functions.py`; confirmar con la salida real.)

**Qué mirar:** sin errores de exportación. **Esperar 2–3 minutos** antes de consultar.

✅ **Comprobación con `az` (sin portal), en terminal con `REQUESTS_CA_BUNDLE` exportado:**
```bash
az monitor app-insights query -g $RESOURCE_GROUP --app $APPINSIGHTS_NAME --offset 1h \
  --analytics-query "union requests, dependencies, exceptions | summarize n=count() by itemType" -o table
```
Esperado (tras 3 ejecuciones): `request` ≈ 45, `dependency` ≈ 36, `exception` ≈ 15. Menos = aún llegando: espera 2–3 min y repite. Cero tras 5 min → paso 5 (ingesta) y rol del paso 4. (Las cifras son 3× lo que anuncia la guía; pueden variar si el exportador agrupa o muestrea.)

## Paso 7 · Consultas KQL (portal → Application Insights → Monitoring → Logs, modo **KQL**)
Cierra la ventana de plantillas. Cada consulta: **qué hace → resultado esperado**. Todas se pueden lanzar también con `az` (ver comprobación).

### 7.1 Requests fallidas
```kusto
requests
| where success == false
| summarize failedCount = count() by cloud_RoleName, resultCode
| order by failedCount desc
```
`where` filtra, `summarize … by` agrupa, `order by` ordena. Esperado según la guía: filas de `api-gateway`, `doc-processor` y `auth-service` con códigos `500` y `429`.

Salida real (01/12/2026, con `kql` desde la consola; los números crecían mientras llegaban lotes):
```text
cloud_RoleName         resultCode  failedCount
---------------------  ----------  -----------
document-pipeline-app  500         23
document-pipeline-app  429         10
```
**Diferencia con la guía:** todo sale como `document-pipeline-app`. El generador pone `cloud.role.name` como **atributo del span**, pero Application Insights rellena `cloud_RoleName` con el `service.name` del **recurso** de OpenTelemetry (`OTEL_SERVICE_NAME`). Para separar por servicio hay que agrupar por el atributo: `customDimensions["cloud.role.name"]`.
**Qué significa:** 500 = fallo de la app (se arregla en el código); 429 = *throttling* (reintentos con backoff o más capacidad).

### 7.2 Volumen y rendimiento por hora
```kusto
requests
| summarize requestCount = count(),
    avgDuration = avg(duration),
    p95Duration = percentile(duration, 95)
    by bin(timestamp, 1h), cloud_RoleName
| order by timestamp desc
```
`bin(timestamp, 1h)` = cubos horarios; p95 = lo que tardan el 95 % de las peticiones. **Qué mirar:** hueco grande entre `avgDuration` y `p95Duration` = cola lenta.

Salida real (01/12/2026):
```text
timestamp             cloud_RoleName         requestCount  avgDuration  p95Duration
2026-12-01T19:00:00Z  document-pipeline-app  89            412.8        1745
```
La media (413 ms) parece sana, pero el p95 es **4 veces mayor**: la media esconde la cola. Analogía: `histogram_quantile(0.95, …)` en Prometheus frente a `avg`.

### 7.3 Excepciones unidas a requests
```kusto
exceptions
| join kind=inner (requests | project requestName = name, operation_Id, cloud_RoleName) on operation_Id
| summarize exceptionCount = count()
    by requestName, exceptionType = type, cloud_RoleName
| order by exceptionCount desc
| take 15
```
`join` por `operation_Id` (= `trace_id`); el `project` renombra `name` para evitar la colisión. Esperado: combinación request/tipo de excepción/servicio.

Salida real (01/12/2026):
```text
requestName               exceptionType                             cloud_RoleName         exceptionCount
POST /api/documents       analyze_logs_functions.TimeoutError       document-pipeline-app  4
POST /api/process         analyze_logs_functions.ValueError         document-pipeline-app  3
POST /api/process         analyze_logs_functions.ConnectionError    document-pipeline-app  3
POST /api/auth/token      analyze_logs_functions.PermissionError    document-pipeline-app  2
POST /api/documents/{id}  analyze_logs_functions.FileNotFoundError  document-pipeline-app  1
```
El `join` hace en automático lo que a mano sería buscar el mismo `request_id` en los logs de dos sitios.

### 7.4 Latencia de dependencias
```kusto
dependencies
| summarize callCount = count(),
    avgDuration = avg(duration),
    p50 = percentile(duration, 50),
    p95 = percentile(duration, 95),
    p99 = percentile(duration, 99)
    by target, type
| order by p95 desc
```
**Qué mirar:** mucha distancia entre `p50` y `p95` = rendimiento inconsistente.

Salida real (01/12/2026):
```text
target                               type              callCount  avgDuration  p50   p95   p99
redis-cache.redis.cache.windows.net  InProc            17         1577.6       1886  2933  2933
cosmos-db.documents.azure.com        Azure DocumentDB  21         103.3        110   172   198
blob-storage.blob.core.windows.net   Azure blob        23         89.4         81    170   193
```
**Diagnóstico:** la lenta es la **caché de Redis** (p50 ≈ 1,9 s): una caché más lenta que la base de datos a la que protege. Cosmos DB y Blob van bien (p95 < 200 ms).

✅ **Desde la consola, sin portal:** función `kql` (en `tmp/kql.sh`, fuera del repo versionado; es `az monitor app-insights query` con la salida en tabla):
```bash
kql(){ az monitor app-insights query -g "$RESOURCE_GROUP" --app "$APPINSIGHTS_NAME" --offset 4h --analytics-query "$1" -o json \
  | python3 -c 'import json,sys; t=json.load(sys.stdin)["tables"][0]; print([c["name"] for c in t["columns"]]); [print(r) for r in t["rows"]]'; }
kql 'union requests, dependencies, exceptions | summarize n = count() by itemType'
```

✅ **Comprobación de la 7.1 con `az`:**
```bash
az monitor app-insights query -g $RESOURCE_GROUP --app $APPINSIGHTS_NAME --offset 4h \
  --analytics-query "requests | where success == false | summarize failedCount = count() by cloud_RoleName, resultCode | order by failedCount desc" -o table
```
Esperado: las mismas filas que en el portal. Vacío → espera o amplía `--offset`.

**Ejercicio extra (chuleta, opcional):** `requests | summarize fallos = countif(success == false), total = count() by cloud_RoleName | extend tasa = round(100.0 * fallos / total, 1)` y añade `| render columnchart` en el portal.

## Paso 8 · Action group (correo)
**Por qué:** el *a quién avisar* de la alerta (≈ `receiver` de Alertmanager).
```bash
ACTION_GROUP_ID=$(az monitor action-group create \
    --resource-group $RESOURCE_GROUP \
    --name pipeline-alerts-ag \
    --short-name PipeAlert \
    --action email oncall-email $ALERT_EMAIL \
    --query id \
    --output tsv)
```
(`ALERT_EMAIL` lo rellenó el paso 4 con tu cuenta.)

✅ **Comprobación (solo lectura):**
```bash
az monitor action-group show -g $RESOURCE_GROUP -n pipeline-alerts-ag --query "{nombre:name, corto:groupShortName, habilitado:enabled, emails:length(emailReceivers)}" -o table
```
Salida real (01/12/2026):
```text
/subscriptions/<sub-id>/resourceGroups/rg-ai200-lp9-kql/providers/microsoft.insights/actionGroups/pipeline-alerts-ag
Nombre              Corto      Habilitado    Emails    Receptor      Estado
pipeline-alerts-ag  PipeAlert  True          1         oncall-email  Enabled
```
Esperado: `pipeline-alerts-ag`, `PipeAlert`, `True`, 1. Si falla, comprueba que `$ALERT_EMAIL` no está vacío (`[ -n "${ALERT_EMAIL:-}" ] && echo definido`) y que `$RESOURCE_GROUP` está cargado (`source ../.env` si cambiaste de terminal). *(Todo lo que se pase a `--action email` queda visible en el recurso: no es un secreto, pero no lo subas.)*

## Paso 9 · Regla de alerta de búsqueda de logs
**Por qué:** ejecuta la consulta cada 5 min sobre una ventana de 5 min; si hay > 10 requests fallidas, dispara el action group (≈ `PrometheusRule`). Severidad 1 = error.
```bash
az monitor scheduled-query create \
    --resource-group $RESOURCE_GROUP \
    --name high-failure-rate-alert \
    --scopes $APPINSIGHTS_RESOURCE_ID \
    --action-groups $ACTION_GROUP_ID \
    --condition "count 'FailedRequests' > 10" \
    --condition-query FailedRequests="requests | where success == false" \
    --evaluation-frequency 5m \
    --window-size 5m \
    --severity 1 \
    --description "Alert when more than 10 requests fail in a 5-minute window"
```
✅ **Comprobación (solo lectura, comandos de la guía):**
```bash
az monitor scheduled-query show \
    --resource-group $RESOURCE_GROUP \
    --name high-failure-rate-alert \
    --query "{Name:name, Severity:severity, Enabled:enabled, Window:windowSize, Frequency:evaluationFrequency, Threshold:condition.failingPeriods}" \
    --output table
az monitor scheduled-query list --resource-group $RESOURCE_GROUP --output table
```
Esperado: `Enabled = True`, severidad 1, ventana y frecuencia `5m` (formato ISO, p. ej. `PT5M`), y una única regla `high-failure-rate-alert`. Si el comando se queja de extensión preview: `az config set extension.dynamic_install_allow_preview=true` y repite. Si `scheduled-query` no existe: `az extension add --name scheduled-query`.

> **No ejecutado (01/12/2026):** al comprobar antes del cleanup, `az monitor scheduled-query show` devolvió `ResourceNotFound`: la regla no se llegó a crear. Queda **pendiente** para repetir el lab (y conviene, porque es lo que pregunta el examen: regla de búsqueda de logs + action group).

**Cómo se lee la regla** (equivalencias con Prometheus):

| Parámetro | Qué hace | Prometheus |
|---|---|---|
| `--condition-query FailedRequests="…"` | Consulta KQL con alias | `expr:` |
| `--condition "count 'FailedRequests' > 10"` | Dispara si devuelve > 10 filas | umbral en `expr` |
| `--window-size 5m` | Solo cuenta los últimos 5 min | rango `[5m]` |
| `--evaluation-frequency 5m` | Se evalúa cada 5 min | `evaluation_interval` |
| `--severity 1` | Error (0 crítico … 4 informativo) | `labels: severity` |
| `--action-groups` | A quién avisar | `route` → `receiver` |

**Qué mirar:** la alerta se dispara solo si los fallos **dentro de la ventana de 5 min** superan 10. Los datos viejos (de hace > 5 min) no cuentan; no es un fallo del lab que no llegue correo (y el usuario temporal puede no tener buzón). Si quieres forzarlo, ejecuta `python app.py` 3 veces seguidas y espera ≤ 10 min (comportamiento no verificado).

## Cleanup (obligatorio, antes de documentar)
```bash
export REQUESTS_CA_BUNDLE=/etc/ssl/certs/ca-certificates.crt
az group delete --name rg-ai200-lp9-kql --no-wait --yes
az group exists --name rg-ai200-lp9-kql          # repetir hasta que devuelva false
```
✅ **Comprobación:** `false`. `true` = en curso; repite cada 1–2 min. Si pasan ~10 min: `az group show -n rg-ai200-lp9-kql --query properties.provisioningState -o tsv`.

La regla de alerta y el action group van dentro del RG: al borrarlo dejan de evaluarse (comprobar con `az monitor scheduled-query list -g rg-ai200-lp9-kql` → `ResourceGroupNotFound`).

**Workspace fuera del RG (revisar, igual que en el lab 01):**
```bash
az group list --query "[?starts_with(name,'DefaultResourceGroup')].name" -o tsv
az monitor log-analytics workspace list --query "[].{ws:name, rg:resourceGroup}" -o table
```
Si hay un workspace de este lab fuera del RG: `az monitor log-analytics workspace delete -g <rg> -n <ws> --force true --yes` y comprobar que el `list` ya no lo muestra. Inventario final: `az group list -o table` sin `rg-ai200-*`.

**Salida real (01/12/2026, borrado lanzado por Claude a petición del alumno):**
```text
$ az resource list -o table        # antes de borrar: solo lo de este lab
appi-exercise-170d02b8                      rg-ai200-lp9-kql
managed-appi-exercise-170d02b8-ws           ai_appi-exercise-170d02b8_<guid>_managed
Application Insights Smart Detection        rg-ai200-lp9-kql
Failure Anomalies - appi-exercise-170d02b8  rg-ai200-lp9-kql
pipeline-alerts-ag                          rg-ai200-lp9-kql       (sin regla de alerta: el paso 9 no se ejecutó)

$ az group delete --name rg-ai200-lp9-kql --no-wait --yes
borrado lanzado
20:35:59 rg-kql exists=true  grupos=2
ERROR: (AuthorizationFailed) The client 'XLab-<id>@xtremelabs.us' ... does not have authorization to perform action
       'Microsoft.Resources/subscriptions/resourcegroups/read' over scope '/subscriptions/<sub-id>'
20:37:05 grupos=1      <- lecturas intermitentes que aún funcionaban
20:42:30 grupos=0
20:42:52 grupos=0
(a partir de ahí, solo AuthorizationFailed / Forbidden)
```
**Estado: borrado lanzado y aceptado; verificación final incompleta.** Segundos después del `delete`, la plataforma retiró los permisos del usuario temporal (lab cerrado en la plataforma). Dos lecturas sueltas devolvieron **0 grupos** (ni el del lab ni el gestionado), pero no se pudo repetir la comprobación: queda como **«no verificado del todo»** (regla del repo para credenciales caducadas). Riesgo bajo: la suscripción es temporal y la destruye la plataforma.

**Lección:** lanzar el cleanup **antes** de cerrar el lab en la plataforma y esperar a `exists=false`; al cerrar el lab se pierden los permisos al momento.

## Incidencias
| Paso | Incidencia | Causa | Solución |
|---|---|---|---|
| — | *(se rellenará al ejecutar)* | — | — |

## Nota de saneado antes de subir
- Quitar suscripción, tenant, object id, hash real del recurso y **todo correo/usuario** (`ALERT_EMAIL`, salida de `az account show`, `emailReceivers`).
- **No subir `.env` / `.env.ps1` de este lab**: contienen la cadena de conexión (con `InstrumentationKey`) **y `ALERT_EMAIL` (el correo del usuario)**. Excepción a la regla general de «los `.env` de `labs/` sí se suben»: revisar `.gitignore`.
