# Lab LP9-01 · Instrument an app with the OpenTelemetry SDK (plataforma: lab de LP9M01)

- **Guía oficial:** https://microsoftlearning.github.io/mslearn-azure-ai/instructions/instrument-observe/01-instrument-app-opentelemetry.html (fuente Markdown: `instructions/instrument-observe/01-instrument-app-opentelemetry.md`; el código de este README está copiado literal de ahí).
- **Estado: PREPARADO, sin ejecutar (01/12/2026).** Todas las salidas marcadas «(pendiente de ejecutar; salida esperada según la guía)» se sustituirán por las reales al hacer el lab.
- **Notas teóricas:** [09-1-opentelemetry.md](../../docs/modulos/09-1-opentelemetry.md). Índice: [09-observabilidad.md](../../docs/modulos/09-observabilidad.md).
- **Duración:** la guía dice ~25 min; contando `pip install`, propagación del rol y la espera de telemetría, **prever 40–50 min**. **Origen MIT** de `azdeploy.py` y `client/`: ver [`../NOTICE.md`](../NOTICE.md). Zip original: `instrument-app-python.zip` (de `https://github.com/MicrosoftLearning/mslearn-azure-ai/raw/main/downloads/python/instrument-app-python.zip`; ya descomprimido aquí; no se ha ejecutado nada de su contenido).

Cada paso: **por qué → comando → salida → qué mirar → comprobación**. Los IDs se sustituirán por `<sub-id>` al sanear.

## Qué se construye
Una app Flask que simula un pipeline de documentos (`validate` → `enrich` → `store`), la instrumenta con OpenTelemetry y manda las trazas a Application Insights. Dos documentos (DOC-0003 y DOC-0005) tardan 1,5–3 s en `enrich`: hay que encontrar ese cuello de botella con las trazas.

```
azdeploy.py 1 → RG + Application Insights appi-exercise-<hash>
azdeploy.py 2 → rol "Monitoring Metrics Publisher" para tu usuario sobre el recurso
azdeploy.py 3 → comprobar estado y rol
azdeploy.py 4 → .env / .env.ps1 con APPLICATIONINSIGHTS_CONNECTION_STRING y OTEL_SERVICE_NAME
client/telemetry_functions.py → 3 bloques que pegas tú (configure, process_documents, etapas)
client/app.py → Flask en http://localhost:5000 (POST /process-documents)
Portal: Search (vista de transacción) y Logs (KQL)
```
- Autenticación **sin clave de instrumentación**: `DefaultAzureCredential` (en local, `az login`) + rol RBAC. Analogía K8s: `ServiceAccount` + `RoleBinding`, no un `Secret`.
- Dependencias (`client/requirements.txt`): `azure-identity==1.25.2`, `azure-monitor-opentelemetry==1.8.6`, `flask==3.1.2`, `opentelemetry-api==1.39.0`.

### Recursos con coste
| Recurso | Coste | Nota |
|---|---|---|
| Application Insights `appi-exercise-<hash>` | Por GB ingerido en su workspace | La telemetría del lab son KB: céntimos. **No verificado**: tarifa y GB gratuitos en https://azure.microsoft.com/pricing/details/monitor/ |
| Log Analytics workspace asociado | Ingesta/retención | **Posible recurso fuera del RG del lab**: el script crea el App Insights con `az monitor app-insights component create` **sin** `--workspace`; si la extensión crea uno por defecto (típico `DefaultWorkspace-<sub>-<región>` en `DefaultResourceGroup-<región>`), `az group delete` del RG del lab **no lo borra**. Se comprueba en el paso 5 y en el Cleanup. *No verificado: depende de la versión de la extensión.* |
| Rol (asignación) | Gratis | Se elimina con el RG |

## Antes de empezar (confirmar con el alumno)
| Qué | Valor | Nota |
|---|---|---|
| Suscripción | La del lab (usuario temporal) | `az account show` (paso 1) |
| Resource group | `rg-ai200-lp9-otel` (o el que imponga la plataforma) | Se borra entero al final |
| Región | La de la plataforma; si no, `westeurope` | Si falla por política/cuota, cambiar y repetir |
| Python | 3.12+ (el equipo tiene 3.12.3, verificado) | |
| Azure CLI | 2.92.0 instalada (verificado) | La guía pide la última |
| VS Code | 1.145.0 (verificado) | Opcional: extensión Ruff |
| Extensión CLI `application-insights` | **Por instalar** (paso 2) | Prerrequisito de `azdeploy.py` |
| Salida a Internet | HTTPS a `*.applicationinsights.azure.com` y `portal.azure.com` | Proxy de empresa: ver paso 5 |

---

## Paso 0 · Preparar la terminal
```bash
cd ~/claude/AI-200-Developing/labs/lp9-01-opentelemetry
deactivate 2>/dev/null
export REQUESTS_CA_BUNDLE=/etc/ssl/certs/ca-certificates.crt
```
**Por qué:** `REQUESTS_CA_BUNDLE` hace que `az` y las librerías Python (el exportador de Azure Monitor usa `azure-core`) confíen en el certificado del proxy. Hay que exportarlo en **cada** terminal nueva.

✅ **Comprobación:** `pwd` termina en `labs/lp9-01-opentelemetry` y `ls` muestra `azdeploy.py` y `client`.

## Paso 1 · `az login` con el usuario del lab
```bash
az logout
az login
az account show --query "{sub:name, user:user.name}" -o table
```
Salida: *(pendiente de ejecutar; salida esperada según la guía: tabla con la suscripción del lab)*

**Qué mirar:** suscripción del lab, no la de empresa.

✅ **Comprobación:** si sale la cuenta de empresa, repite `az logout` y `az login`.

## Paso 2 · Proveedores y extensión de CLI
**Por qué:** sin `Microsoft.Insights` y `Microsoft.OperationalInsights` registrados falla la creación; `azdeploy.py` usa `az monitor app-insights …`, que vive en la extensión `application-insights`.
```bash
az provider register --namespace Microsoft.Insights
az provider register --namespace Microsoft.OperationalInsights
az extension add --name application-insights
```
Salida: *(pendiente de ejecutar; salida esperada: sin salida en los `register`; la extensión puede avisar de que es experimental/preview)*

✅ **Comprobación (solo lectura):**
```bash
az provider show -n Microsoft.Insights --query registrationState -o tsv
az provider show -n Microsoft.OperationalInsights --query registrationState -o tsv
az extension list --query "[?name=='application-insights'].version" -o tsv
```
Esperado: `Registered`, `Registered` y una versión. `Registering` → repite en un minuto. Sin versión → repite `az extension add`.

## Paso 3 · Poner región y grupo en `azdeploy.py`
```bash
sed -i 's/<your-resource-group-name>/rg-ai200-lp9-otel/; s/<your-azure-region>/westeurope/' azdeploy.py
grep -nE '^(rg|location) =' azdeploy.py
```
Salida: *(pendiente; esperada: `5:rg = "rg-ai200-lp9-otel"  # Resource Group name` y `6:location = "westeurope"   # Azure region for the resources`)*

✅ **Comprobación:** si queda `<your-…>`, el `sed` no lo encontró: edítalo a mano. Usa los valores de la plataforma si los impone.

## Paso 4 · Crear Application Insights y el rol (`azdeploy.py` 1 → 2 → 3 → 4)
**Por qué:** el script crea el RG y el recurso (`az monitor app-insights component create`), asigna **Monitoring Metrics Publisher** a tu usuario (`az role assignment`) y escribe `.env` con la cadena de conexión y `OTEL_SERVICE_NAME=document-pipeline-app`.
```bash
python3 azdeploy.py      # menú → 1 → 2 → 3 → 4 → 5 (salir)
source .env
[ -n "${APPLICATIONINSIGHTS_CONNECTION_STRING:-}" ] && echo "cadena definida"
echo "$OTEL_SERVICE_NAME"
```
Salida: *(pendiente de ejecutar; salida esperada según el script)*
```text
Application Insights created: appi-exercise-<hash>
Assigning Monitoring Metrics Publisher role...  (rol asignado)
... estado Succeeded y rol asignado
Connection string: InstrumentationKey=<…>...      <- el script muestra los 60 primeros caracteres
Environment variables saved to .env and .env.ps1
```
**Qué mirar:** el script imprime el principio de la cadena de conexión: **no la copies a ningún sitio**. El `.env` contiene esa cadena (lleva `InstrumentationKey` y endpoints; con Entra activo no autoriza por sí sola, pero **no se versiona**: ver la nota de saneado al final).

✅ **Comprobación (solo lectura, con `az`):**
```bash
RG=rg-ai200-lp9-otel
APPI=$(az monitor app-insights component show -g $RG --query "[0].name" -o tsv); echo $APPI
az monitor app-insights component show -g $RG --app $APPI --query "{estado:provisioningState, workspace:workspaceResourceId}" -o json
az role assignment list --scope $(az monitor app-insights component show -g $RG --app $APPI --query id -o tsv) --query "[].roleDefinitionName" -o tsv
```
Esperado: `Succeeded`; `workspaceResourceId` con un workspace (anota **en qué RG está**, ver Cleanup); `Monitoring Metrics Publisher`. Si el rol sale vacío, relanza la opción 2; puede tardar unos minutos en propagarse. Si el recurso sigue `Creating`, espera y repite.

## Paso 5 · Comprobar la salida a la ingesta (anticipar el proxy)
**Por qué:** el exportador envía por HTTPS al endpoint de ingesta de la cadena de conexión. Si el proxy de empresa lo bloquea o intercepta el TLS, la app arranca pero **no llegan datos y no hay error visible**. Mejor comprobarlo antes de pegar código. Se extrae solo el endpoint, sin mostrar la clave.
```bash
ING=$(printf '%s' "$APPLICATIONINSIGHTS_CONNECTION_STRING" | tr ';' '\n' | sed -n 's/^IngestionEndpoint=//p')
echo "$ING"
curl -m 20 -s -o /dev/null -w "%{http_code}\n" "$ING"
```
Salida: *(pendiente de ejecutar; salida esperada: un endpoint tipo `https://<región>-<n>.in.applicationinsights.azure.com/` y un código HTTP, p. ej. `404` o `200`: lo que importa es que haya respuesta HTTP)*

**Qué mirar:** cualquier código HTTP = hay conectividad. `000` o error de certificado = bloqueo/proxy.

✅ **Comprobación:** con `000`/`SSL certificate problem`: repite con `curl --cacert /etc/ssl/certs/ca-certificates.crt …`; si funciona, el `REQUESTS_CA_BUNDLE` del paso 0 debería bastar para Python. Si tampoco, ejecutar la app desde la máquina de la plataforma del lab. *(Que `azure-monitor-opentelemetry` respete `REQUESTS_CA_BUNDLE` no está verificado en este equipo.)*

## Paso 6 · Pegar el código en `client/telemetry_functions.py`
**Por qué:** el starter trae `get_tracer()` y `check_telemetry_status()`; los tres bloques entre `BEGIN/END` los escribes tú, **con espacios** (no tabs). Abrir con `code client/telemetry_functions.py`. Código literal de la guía.

### 6.1 Configurar la telemetría (`# BEGIN CONFIGURE TELEMETRY FUNCTION`)
**Por qué:** lee la cadena de conexión, crea la credencial **sin** managed identity (en local evita llamadas a IMDS que ensucian el Application Map) y hace la llamada única `configure_azure_monitor()`.
```python
def configure_telemetry():
    """Configure the Azure Monitor OpenTelemetry Distro."""
    connection_string = os.environ.get("APPLICATIONINSIGHTS_CONNECTION_STRING")

    if not connection_string:
        raise ValueError(
            "APPLICATIONINSIGHTS_CONNECTION_STRING environment variable must be set"
        )

    from azure.monitor.opentelemetry import configure_azure_monitor

    credential = DefaultAzureCredential(
        exclude_managed_identity_credential=True
    )

    configure_azure_monitor(
        connection_string=connection_string,
        credential=credential,
    )
```

### 6.2 Span padre del lote (`# BEGIN PROCESS DOCUMENTS FUNCTION`)
**Por qué:** `start_as_current_span("process-documents")` abre el padre; los hijos de cada etapa se enganchan solos al contexto activo.
```python
def process_documents(doc_count):
    """Process a batch of documents through the pipeline with tracing."""
    tracer = get_tracer()
    results = []

    with tracer.start_as_current_span("process-documents") as parent_span:
        parent_span.set_attribute("document.count", doc_count)
        parent_span.set_attribute("pipeline.name", "document-processing")

        for i in range(1, doc_count + 1):
            doc_id = f"DOC-{i:04d}"

            validate_result = validate_document(doc_id)
            enrich_result = enrich_document(doc_id)
            store_result = store_document(doc_id)

            results.append({
                "doc_id": doc_id,
                "validate": validate_result,
                "enrich": enrich_result,
                "store": store_result
            })

        parent_span.set_attribute("document.processed", len(results))

    return results
```

### 6.3 Spans hijos por etapa (`# BEGIN PIPELINE STAGE FUNCTIONS`)
**Por qué:** un span por etapa con atributos de negocio y estado; `enrich_document` simula el cuello de botella (DOC-0003 y DOC-0005, 1,5–3 s) y lo marca con `enrichment.slow`.
```python
def validate_document(doc_id):
    """Validate a document and record a traced span."""
    tracer = get_tracer()

    with tracer.start_as_current_span("validate-document") as span:
        span.set_attribute("document.id", doc_id)
        span.set_attribute("document.stage", "validate")

        # Simulate validation work
        time.sleep(random.uniform(0.05, 0.15))
        is_valid = True

        span.set_attribute("document.valid", is_valid)
        span.set_status(StatusCode.OK)

    return {"status": "valid", "duration_ms": round(random.uniform(50, 150))}


def enrich_document(doc_id):
    """Enrich a document with metadata and record a traced span."""
    tracer = get_tracer()

    with tracer.start_as_current_span("enrich-document") as span:
        span.set_attribute("document.id", doc_id)
        span.set_attribute("document.stage", "enrich")

        # Simulated latency issue: documents DOC-0003 and DOC-0005
        # experience high latency during enrichment, representing
        # a bottleneck for the student to diagnose in Application Insights
        if doc_id in ("DOC-0003", "DOC-0005"):
            delay = random.uniform(1.5, 3.0)
            span.set_attribute("enrichment.slow", True)
        else:
            delay = random.uniform(0.05, 0.2)
            span.set_attribute("enrichment.slow", False)

        time.sleep(delay)
        span.set_attribute("enrichment.duration_s", round(delay, 3))
        span.set_status(StatusCode.OK)

    return {
        "status": "enriched",
        "duration_ms": round(delay * 1000),
        "slow": doc_id in ("DOC-0003", "DOC-0005")
    }


def store_document(doc_id):
    """Store a document and record a traced span."""
    tracer = get_tracer()

    with tracer.start_as_current_span("store-document") as span:
        span.set_attribute("document.id", doc_id)
        span.set_attribute("document.stage", "store")
        span.set_attribute("storage.type", "blob")

        # Simulate storage write
        time.sleep(random.uniform(0.05, 0.2))

        span.set_status(StatusCode.OK)

    return {"status": "stored", "duration_ms": round(random.uniform(50, 200))}
```
**Qué mirar:** analogía K8s: los atributos son como labels, pero por evento; `enrichment.slow` te deja filtrar sin parsear logs. En `app.py` `configure_telemetry()` se llama **antes** de `from flask import Flask` (el distro parchea Flask al importarlo).

✅ **Comprobación (solo lectura):** sin ejecutar nada, comprueba que el fichero compila y que no quedan marcadores vacíos:
```bash
python3 -I -m py_compile client/telemetry_functions.py && echo "sintaxis OK"
grep -c "def " client/telemetry_functions.py
```
Esperado: `sintaxis OK` y 7 funciones (`get_tracer`, `configure_telemetry`, `process_documents`, `validate_document`, `enrich_document`, `store_document`, `check_telemetry_status`). `IndentationError`: tabs en lugar de espacios o bloque sin sangrar.

## Paso 7 · Entorno Python
**Por qué:** dependencias aisladas en un venv.
```bash
cd client
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```
Salida: *(pendiente de ejecutar; salida esperada: `Successfully installed … azure-monitor-opentelemetry-1.8.6 … flask-3.1.2 …`)*

✅ **Comprobación:** `pip list | grep -Ei "azure-monitor-opentelemetry|flask|opentelemetry-api"`. Esperado: las 3 con la versión del `requirements.txt`. Si `pip` falla por certificado, confirma el `REQUESTS_CA_BUNDLE` y prueba `pip install --cert /etc/ssl/certs/ca-certificates.crt -r requirements.txt`.

> El `source .env` del paso 4 era en la carpeta del lab y en **esa** terminal. Si abres otra, repite `export REQUESTS_CA_BUNDLE=…` y `source ../.env`.

## Paso 8 · Ejecutar la app y generar telemetría
**Por qué:** cada clic en *Process Documents* crea una traza completa (HTTP → padre → 5 × 3 hijos).
```bash
python app.py
```
Abrir `http://localhost:5000`:
1. **Check Telemetry Status**: debe salir `active` y `service.name = document-pipeline-app`.
2. **Process Documents**: tabla con 5 documentos; DOC-0003 y DOC-0005 con etiqueta **SLOW**.
3. Pulsar **Process Documents** dos veces más (3 en total).
4. **Esperar 2–3 minutos** (la telemetría se envía por lotes).

Salida: *(pendiente de ejecutar; salida esperada: log de Flask `* Running on http://127.0.0.1:5000`, peticiones `POST /process-documents 200`; sin errores de exportación)*

**Qué mirar:** la terminal no debe mostrar errores de exportación. Si el estado es «no configurada», falta `source .env`.

✅ **Comprobación con `az` (sin portal), en otra terminal con `REQUESTS_CA_BUNDLE` exportado y `az login` vigente:**
```bash
az monitor app-insights query -g rg-ai200-lp9-otel --app "$APPI" --offset 1h \
  --analytics-query "requests | where name has 'process-documents' | summarize n=count() by resultCode" -o table
```
Esperado: una fila `200` con n ≥ 3 (el nombre puede aparecer como `POST /process-documents`). Si sale vacío: espera hasta 5 min y repite; si persiste, mira el paso 5 (ingesta) y el rol del paso 4. (`$APPI` viene del paso 4; si es otra terminal, vuelve a obtenerlo.)

## Paso 9 · Vista de transacción de extremo a extremo (portal)
**Por qué:** es donde se ve la jerarquía de spans y el cuello de botella.
1. Portal → tu Application Insights → **Investigate → Search**.
2. Abrir una entrada **POST /process-documents**.
3. En la línea de tiempo: raíz HTTP → `process-documents` → `validate-document`/`enrich-document`/`store-document`.
4. Seleccionar un `enrich-document` de ≥ 1,5 s: atributos `document.id`, `document.stage`, `enrichment.slow = True`.

Salida: *(pendiente de ejecutar; capturar y describir la vista de transacción, sin IDs)*

**Qué mirar:** los dos spans largos son DOC-0003 y DOC-0005; el resto de etapas son de ~50–200 ms.

✅ **Comprobación:** si *Search* no lista nada, amplía el rango de tiempo (selector superior) y refresca.

## Paso 10 · KQL en Logs (portal o `az`)
**Por qué:** confirmar con datos qué etapa es el cuello de botella. Portal → **Monitoring → Logs** → cerrar plantillas → modo **KQL**.

Consulta 1 (spans propios y sus atributos):
```kusto
dependencies
| where timestamp > ago(1h)
| project timestamp, name, duration,
    documentId = customDimensions["document.id"],
    stage = customDimensions["document.stage"],
    slow = customDimensions["enrichment.slow"]
| order by timestamp desc
```
Consulta 2 (rápidos frente a lentos):
```kusto
dependencies
| where timestamp > ago(1h) and name == "enrich-document"
| extend slow = tostring(customDimensions["enrichment.slow"])
| summarize avgDuration = round(avg(duration), 0) by slow
```
Salida: *(pendiente de ejecutar; salida esperada: consulta 1 con filas de validate/enrich/store y `slow = True` para DOC-0003/DOC-0005; consulta 2 con `True` ≥ 1500 ms y `False` < 200 ms)*

**Por qué `dependencies`:** los spans internos (no SERVER) caen en `dependencies`; los atributos en `customDimensions`.

✅ **Comprobación con `az` (misma consulta 2):**
```bash
az monitor app-insights query -g rg-ai200-lp9-otel --app "$APPI" --offset 1h \
  --analytics-query 'dependencies | where name == "enrich-document" | extend slow = tostring(customDimensions["enrichment.slow"]) | summarize avgDuration = round(avg(duration), 0) by slow' -o table
```
Esperado: dos filas (`True` ≥ 1500, `False` < 200). Sin filas: amplía `--offset 4h` y espera.

## Cleanup (obligatorio, antes de documentar)
Las credenciales del lab caducan: borra y verifica **ya**.
```bash
export REQUESTS_CA_BUNDLE=/etc/ssl/certs/ca-certificates.crt
az group delete --name rg-ai200-lp9-otel --no-wait --yes
az group exists --name rg-ai200-lp9-otel          # repetir hasta que devuelva false
```
✅ **Comprobación:** `false`. Mientras sea `true`, el borrado sigue en curso (repite en 1–2 min). Si no baja a `false` en ~10 min: `az group show -n rg-ai200-lp9-otel --query properties.provisioningState -o tsv`; si dice `Deleting` espera; si hay error, `az monitor activity-log list -g rg-ai200-lp9-otel --offset 1h -o table`.

**Workspace de Log Analytics fuera del RG (revisar):**
```bash
az group list --query "[?starts_with(name,'DefaultResourceGroup')].name" -o tsv
az monitor log-analytics workspace list --query "[].{ws:name, rg:resourceGroup}" -o table
```
Si aparece un workspace creado por este lab (el anotado en el paso 4) fuera de `rg-ai200-lp9-otel`:
```bash
az monitor log-analytics workspace delete -g <rg-del-workspace> -n <workspace> --force true --yes
```
✅ **Comprobación:** el `list` ya no lo muestra. (Un workspace borrado queda en *soft-delete* ~14 días; `--force true` lo elimina de forma permanente: dato no verificado hoy, contrastar con Learn.) **No borres** `DefaultResourceGroup-*` ni workspaces que no sean de este lab.

Inventario del día: `az group list -o table`: no debe quedar ningún `rg-ai200-*`.

## Incidencias
*(se rellenará al ejecutar: qué pasó, por qué, cómo se arregló)*

| Paso | Incidencia | Causa | Solución |
|---|---|---|---|
| — | — | — | — |

## Nota de saneado antes de subir
- Quitar suscripción, tenant, object id, usuario, hash real de `appi-exercise-<hash>` y todo `IngestionEndpoint`/`InstrumentationKey`/`ApplicationId` de las salidas.
- **`.env` y `.env.ps1` de este lab contienen `APPLICATIONINSIGHTS_CONNECTION_STRING`** (con `InstrumentationKey` e IDs): aunque las cuentas del lab se destruyen, la regla del repo es no subir `.env` con claves; **no subirlos** (o subir una versión con la cadena sustituida por `<connection-string>`). Revisar `.gitignore` antes del commit.
