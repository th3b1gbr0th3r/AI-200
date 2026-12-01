# Lab LP9-02 · Query logs with KQL (plataforma: lab de LP9M02)

- **Guía oficial:** https://microsoftlearning.github.io/mslearn-azure-ai/instructions/instrument-observe/02-query-logs-kql.html (fuente Markdown: `instructions/instrument-observe/02-query-logs-kql.md`; las consultas y comandos de este README están copiados literales de ahí).
- **Estado: PREPARADO, sin ejecutar (01/12/2026).** Salidas «(pendiente de ejecutar; salida esperada según la guía)».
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
Salida: *(pendiente de ejecutar)*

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

## Paso 4 · Crear Application Insights, rol y `.env` (`azdeploy.py` 1 → 2 → 3 → 4)
```bash
python3 azdeploy.py      # 1 → 2 → 3 → 4 → 5 (salir)
source .env
[ -n "${APPLICATIONINSIGHTS_CONNECTION_STRING:-}" ] && echo "cadena definida"
echo "$RESOURCE_GROUP"; echo "$APPINSIGHTS_NAME"
```
Salida: *(pendiente de ejecutar; salida esperada: igual que en el lab 01 con `appi-exercise-<hash>`)*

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
Salida esperada según el script (por ejecución): *(pendiente de ejecutar)*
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
`where` filtra, `summarize … by` agrupa, `order by` ordena. Esperado: filas de `api-gateway`, `doc-processor` y `auth-service` con códigos `500` y `429`. Salida: *(pendiente)*

### 7.2 Volumen y rendimiento por hora
```kusto
requests
| summarize requestCount = count(),
    avgDuration = avg(duration),
    p95Duration = percentile(duration, 95)
    by bin(timestamp, 1h), cloud_RoleName
| order by timestamp desc
```
`bin(timestamp, 1h)` = cubos horarios; p95 = lo que tardan el 95 % de las peticiones. **Qué mirar:** hueco grande entre `avgDuration` y `p95Duration` = cola lenta. Salida: *(pendiente)*

### 7.3 Excepciones unidas a requests
```kusto
exceptions
| join kind=inner (requests | project requestName = name, operation_Id, cloud_RoleName) on operation_Id
| summarize exceptionCount = count()
    by requestName, exceptionType = type, cloud_RoleName
| order by exceptionCount desc
| take 15
```
`join` por `operation_Id` (= `trace_id`); el `project` renombra `name` para evitar la colisión. Esperado: combinación request/tipo de excepción/servicio. Salida: *(pendiente)*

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
**Qué mirar:** mucha distancia entre `p50` y `p95` = rendimiento inconsistente. Salida: *(pendiente)*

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

## Incidencias
| Paso | Incidencia | Causa | Solución |
|---|---|---|---|
| — | *(se rellenará al ejecutar)* | — | — |

## Nota de saneado antes de subir
- Quitar suscripción, tenant, object id, hash real del recurso y **todo correo/usuario** (`ALERT_EMAIL`, salida de `az account show`, `emailReceivers`).
- **No subir `.env` / `.env.ps1` de este lab**: contienen la cadena de conexión (con `InstrumentationKey`) **y `ALERT_EMAIL` (el correo del usuario)**. Excepción a la regla general de «los `.env` de `labs/` sí se suben»: revisar `.gitignore`.
