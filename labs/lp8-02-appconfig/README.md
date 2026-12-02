# Lab LP8-02 · Retrieve settings and secrets from Azure App Configuration (plataforma: lab de LP8M02)

- **Guía oficial:** https://microsoftlearning.github.io/mslearn-azure-ai/instructions/app-sec-config/02-exercise-retrieve-settings.html (fuente Markdown: `instructions/app-sec-config/02-exercise-retrieve-settings.md`; el código de este README está copiado literal de ahí).
- **Estado: PREPARADO, sin ejecutar** (01/12/2026). Todas las salidas marcadas «(pendiente de ejecutar; salida esperada según la guía)» se sustituirán por las reales al hacer el lab.
- **Notas teóricas:** [08-2-appconfiguration.md](../../docs/modulos/08-2-appconfiguration.md). Índice del bloque: [08-secretos-configuracion.md](../../docs/modulos/08-secretos-configuracion.md).
- **Duración:** ~30 min según la guía. **Origen MIT** de `azdeploy.py` y `client/`: ver [`../NOTICE.md`](../NOTICE.md). Zip original: `app-config-python.zip` (descargado de `https://github.com/MicrosoftLearning/mslearn-azure-ai/raw/main/downloads/python/app-config-python.zip`; ya descomprimido en esta carpeta, sin modificar).

Cada paso tiene: **por qué → comando → salida → qué mirar → comprobación (y qué hacer si no coincide)**. Los IDs de suscripción se sustituirán por `<sub-id>` al sanear.

## Qué se construye
```
azdeploy.py 1 → RG + App Configuration appconfig-exercise-<hash> (SKU Standard)
azdeploy.py 2 → Key Vault kv-exercise-<hash> (RBAC)
azdeploy.py 3 → roles: App Configuration Data Owner (store) + Key Vault Secrets Officer (vault) para tu usuario
azdeploy.py 4 → ajustes: OpenAI:Endpoint, OpenAI:DeploymentName, Pipeline:BatchSize=10, Pipeline:RetryCount=3 (sin label),
                Pipeline:BatchSize=200 y RetryCount=5 (label Production), Sentinel=1,
                secreto openai-api-key en el vault y referencia OpenAI:ApiKey → ese secreto
azdeploy.py 6 → .env / .env.ps1 con AZURE_APPCONFIG_ENDPOINT
client/appconfig_functions.py → 3 funciones que pegas tú (load, list, refresh)
client/app.py → Flask en http://localhost:5000
```
- Autenticación **sin claves**: `DefaultAzureCredential` para el store y para resolver la referencia (`AzureAppConfigurationKeyVaultOptions(credential=...)`). Analogía K8s: un ConfigMap con overlay por entorno y un `secretKeyRef` resuelto con la identidad del pod.
- **No hay AKS ni `kubectl`**: no aplica la regla del proxy de AKS. Sí el proxy HTTPS de empresa (`REQUESTS_CA_BUNDLE`) hacia `*.azconfig.io` y `*.vault.azure.net`.
- **Coste:** App Configuration **Standard** (cuota diaria + operaciones: es el recurso con más coste de este bloque; importe **no verificado**, mira la página de precios) y Key Vault Standard (céntimos). Se borra al final; el store, además, queda *soft-deleted* (ver cleanup).
- Dependencias (`client/requirements.txt`): `azure-identity==1.21.0`, `azure-appconfiguration==1.7.1`, `azure-appconfiguration-provider==2.3.1`, `flask==3.1.1`.
- **Los feature flags de la presentación no se practican en este lab** (el starter no los incluye).

## Antes de empezar (confirmar con el alumno)
| Qué | Valor | Nota |
|---|---|---|
| Suscripción | La del lab (usuario temporal) | Comprobar con `az account show` (paso 1) |
| Resource group | `rg-ai200-lp8-appcfg` (o el que imponga la plataforma) | Se borra entero al final |
| Región | La que indique la plataforma; si no, `westeurope` | Si falla por política/cuota, cambiar y repetir |
| Python | 3.12+ (el equipo tiene 3.12.3; `venv`/`ensurepip` disponibles) | La guía pide 3.12 o superior |
| `az` CLI | 2.92.0; `az appconfig` es del núcleo, sin extensiones | Comprobado con `az appconfig -h` |
| Proveedores | `Microsoft.AppConfiguration` y `Microsoft.KeyVault` | Paso 2 |
| Permiso de purga | El usuario del lab debe poder purgar store y vault | No verificado |
| Puerto 5000 | Libre | Comprobado: sin escucha el 01/12 |

---

## Paso 0 · Preparar la terminal
```bash
cd ~/claude/AI-200-Developing/labs/lp8-02-appconfig
deactivate 2>/dev/null
export REQUESTS_CA_BUNDLE=/etc/ssl/certs/ca-certificates.crt
```
**Por qué:** igual que en LP8-01: salir de `.venv` previos y confiar en el certificado del proxy (en **cada** terminal nueva).

✅ **Comprobación:** `pwd` termina en `labs/lp8-02-appconfig` y `ls` muestra `azdeploy.py` y `client`.

## Paso 1 · `az login` con el usuario del lab
```bash
az logout
az login
az account show --query "{sub:name, user:user.name}" -o table
```
Salida: *(pendiente de ejecutar; salida esperada: tabla con la suscripción del lab)*

✅ **Comprobación:** debe ser la suscripción del lab, no la de empresa; si no, repite.

## Paso 2 · Registrar proveedores
```bash
az provider register --namespace Microsoft.AppConfiguration
az provider register --namespace Microsoft.KeyVault
az provider show -n Microsoft.AppConfiguration --query registrationState -o tsv
az provider show -n Microsoft.KeyVault --query registrationState -o tsv
```
Salida: *(pendiente de ejecutar; salida esperada: `Registered` dos veces)*

✅ **Comprobación:** ambos `Registered`. Si `Registering`, repite en un minuto.

## Paso 3 · Poner región y grupo en `azdeploy.py`
```bash
sed -i 's/<your-resource-group-name>/rg-ai200-lp8-appcfg/; s/<your-azure-region>/westeurope/' azdeploy.py
grep -nE '^(rg|location) =' azdeploy.py
```
Salida: *(pendiente de ejecutar; salida esperada: `rg = "rg-ai200-lp8-appcfg"` y `location = "westeurope"`)*

✅ **Comprobación:** ningún valor con `<your-…>`; si queda, edítalo a mano. No cambies nada más del script.

## Paso 4 · Crear store, vault, roles y ajustes (`azdeploy.py` 1, 2, 3, 4)
**Por qué:** el script crea el store Standard, el vault RBAC, asigna **App Configuration Data Owner** y **Key Vault Secrets Officer** a tu usuario, y carga los ajustes: valores sin label, valores con label `Production`, `Sentinel`, y la referencia `OpenAI:ApiKey` creada con `az appconfig kv set-keyvault` apuntando al URI del secreto.
```bash
python3 azdeploy.py      # menú → 1 → Enter → 2 → Enter → 3 → Enter → 4 → Enter
```
Salida: *(pendiente de ejecutar; salida esperada según el script)*
```text
App Configuration store created: appconfig-exercise-<hash>
Key Vault created: kv-exercise-<hash>
App Configuration Data Owner role assigned
Key Vault Secrets Officer role assigned
Setting stored: OpenAI:Endpoint (no label)
Setting stored: OpenAI:DeploymentName (no label)
Setting stored: Pipeline:BatchSize (no label)
Setting stored: Pipeline:RetryCount (no label)
Setting stored: Pipeline:BatchSize = 200 (Production)
Setting stored: Pipeline:RetryCount = 5 (Production)
Setting stored: Sentinel = 1
Secret stored in Key Vault: openai-api-key
Key Vault reference created: OpenAI:ApiKey -> openai-api-key
```
**Qué mirar:** `Pipeline:BatchSize` existe **dos veces** (sin label = 10; `Production` = 200). Eso es el *label stacking* del paso 8.

✅ **Comprobación (solo lectura, con `az`; no muestra valores secretos):**
```bash
RG=rg-ai200-lp8-appcfg
AC=$(az appconfig list -g $RG --query "[0].name" -o tsv); echo $AC
KV=$(az keyvault list -g $RG --query "[0].name" -o tsv); echo $KV
az appconfig show -g $RG -n $AC --query "{estado:provisioningState, sku:sku.name}" -o tsv
az appconfig kv list -n $AC --auth-mode login --query "[].{key:key, label:label, tipo:contentType}" -o table
```
Esperado: `Succeeded Standard`; 8 filas: 4 sin label, 2 `Production`, `Sentinel` y `OpenAI:ApiKey` con content type `application/vnd.microsoft.appconfig.keyvaultref+json;charset=utf-8`. Si falta alguna, relanza la opción 4 (usa `--yes`: sobrescribe). `Forbidden` en `kv list` → rol sin propagar (2-5 min).

## Paso 5 · Estado y conexión (opciones 5 y 6)
```bash
python3 azdeploy.py      # menú → 5 → Enter → 6 → Enter → 7
source .env
[ -n "${AZURE_APPCONFIG_ENDPOINT:-}" ] && echo "AZURE_APPCONFIG_ENDPOINT definida"; echo "$AZURE_APPCONFIG_ENDPOINT"
```
Salida: *(pendiente de ejecutar; salida esperada: estados `Succeeded`, `8 setting(s) stored`, `Key Vault reference: OpenAI:ApiKey`, roles asignados; `https://appconfig-exercise-<hash>.azconfig.io`)*

✅ **Comprobación de red (HTTPS, proxy):**
```bash
curl -s -m 20 -o /dev/null -w "%{http_code}\n" "${AZURE_APPCONFIG_ENDPOINT}/kv?api-version=2023-10-01"
```
Esperado: `401` (responde y exige token). `000`/error de certificado → revisa el proxy y `--cacert /etc/ssl/certs/ca-certificates.crt`.

## Paso 6 · Revisar el código que ya trae el starter
**Por qué:** `get_provider()` (ya escrito) es el corazón del lab: dos `SettingSelector` en orden (**sin label** primero, `Production` después: el último gana), `key_vault_options` para resolver la referencia y `refresh_on=["Sentinel"]` con `refresh_interval=1`.
```bash
sed -n 33,64p client/appconfig_functions.py
```
✅ **Comprobación:** ves `label_filter="\0"` y `label_filter="Production"` en ese orden. No lo modifiques.

## Paso 7 · Pegar el código en `client/appconfig_functions.py`
Pega cada bloque **entre sus marcadores** con sangría de espacios. Código literal de la guía. Se abre con `code client/appconfig_functions.py`.

### 7.1 Cargar ajustes (`# BEGIN LOAD SETTINGS FUNCTION`)
**Por qué:** `provider[key]` da la vista fusionada: `Pipeline:BatchSize` saldrá 200 (Production), no 10; `OpenAI:ApiKey` llega ya resuelto (valor del secreto, truncado a 10 caracteres).
```python
def load_settings():
    """Load all settings with label stacking and Key Vault reference resolution."""
    provider = get_provider()
    results = []

    # The provider resolves Key Vault references automatically and
    # applies label stacking: Production-labeled values override
    # unlabeled defaults for matching keys
    known_keys = [
        "OpenAI:Endpoint",
        "OpenAI:DeploymentName",
        "OpenAI:ApiKey",
        "Pipeline:BatchSize",
        "Pipeline:RetryCount",
        "Sentinel"
    ]

    for key in known_keys:
        try:
            value = provider[key]
            is_secret = key == "OpenAI:ApiKey"
            display_value = value[:10] + "..." if is_secret and len(value) > 10 else value
            results.append({
                "key": key,
                "value": display_value,
                "type": "Key Vault reference" if is_secret else "configuration",
                "status": "loaded"
            })
        except KeyError:
            results.append({
                "key": key,
                "value": None,
                "type": "unknown",
                "status": "not found"
            })

    return results
```

### 7.2 Listar propiedades (`# BEGIN LIST SETTINGS FUNCTION`)
**Por qué:** vista **cruda** de almacenamiento con el cliente de gestión: una fila por clave y label, con content type.
```python
def list_setting_properties():
    """List all setting properties from the App Configuration store."""
    client = get_client()
    results = []

    # list_configuration_settings returns every setting in the store
    # including all labels, showing the raw storage view rather than
    # the merged view that load() provides
    for setting in client.list_configuration_settings():
        results.append({
            "key": setting.key,
            "label": setting.label or "(no label)",
            "content_type": setting.content_type or "—",
            "last_modified": str(setting.last_modified) if setting.last_modified else "—",
            "read_only": setting.read_only
        })

    return results
```

### 7.3 Refresco dinámico (`# BEGIN REFRESH CONFIGURATION FUNCTION`)
**Por qué:** cambia `Pipeline:BatchSize` (label `Production`), sube el `Sentinel` y llama a `provider.refresh()`: el proveedor detecta el cambio del Sentinel y recarga sin reiniciar la app.
```python
def refresh_configuration():
    """Demonstrate sentinel-based dynamic refresh of configuration settings."""
    provider = get_provider()
    client = get_client()

    # Capture current values before the change
    tracked_keys = ["Pipeline:BatchSize"]
    before = {}
    for key in tracked_keys:
        try:
            before[key] = provider[key]
        except KeyError:
            before[key] = "—"

    # Update Pipeline:BatchSize with a new value to simulate a
    # configuration change, then increment the Sentinel key to
    # signal the provider that settings have changed
    import random
    new_batch = str(random.randint(100, 999))

    setting = ConfigurationSetting(
        key="Pipeline:BatchSize",
        value=new_batch,
        label="Production",
        content_type="text/plain"
    )
    client.set_configuration_setting(setting)

    # Update the Sentinel to signal the provider that settings have changed.
    # Using a timestamp ensures the value is always different from whatever
    # the provider has cached, even if settings were reset externally.
    new_sentinel = str(int(time.time()))

    sentinel_setting = ConfigurationSetting(
        key="Sentinel",
        value=new_sentinel
    )
    client.set_configuration_setting(sentinel_setting)

    # Wait briefly for the refresh interval to elapse, then call
    # refresh() to reload settings from the store
    time.sleep(2)
    provider.refresh()

    # Capture values after the refresh
    after = {}
    for key in tracked_keys:
        try:
            after[key] = provider[key]
        except KeyError:
            after[key] = "—"

    settings = []
    for key in tracked_keys:
        settings.append({
            "key": key,
            "before": before[key],
            "after": after[key],
            "changed": before[key] != after[key]
        })

    return {
        "settings": settings,
        "sentinel_value": new_sentinel,
        "new_batch_size": new_batch,
        "batch_size_updated": after["Pipeline:BatchSize"] == new_batch
    }
```

✅ **Comprobación (solo lectura):**
```bash
grep -c "^def " client/appconfig_functions.py
python3 -I -m py_compile client/appconfig_functions.py && echo "sintaxis OK"
```
Esperado: `5` (`get_client`, `get_provider` + las 3) y `sintaxis OK`. Si hay `IndentationError`, repega el bloque y selecciona + Tab.

## Paso 8 · Entorno Python
```bash
cd client
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
pip list | grep -iE "azure-appconfiguration|azure-identity|flask"
```
Salida: *(pendiente de ejecutar; salida esperada: `azure-appconfiguration 1.7.1`, `azure-appconfiguration-provider 2.3.1`, `azure-identity 1.21.0`, `Flask 3.1.1`)*

**Qué mirar:** si `pip` falla por certificado: `PIP_CERT=/etc/ssl/certs/ca-certificates.crt pip install -r requirements.txt`.

✅ **Comprobación:** las cuatro versiones.

## Paso 9 · Ejecutar la app y probar los tres patrones
```bash
python app.py
```
Abre `http://localhost:5000` (terminal con `AZURE_APPCONFIG_ENDPOINT`; si es otra, `source ../.env`).

| Botón | Resultado esperado (guía) | Qué demuestra |
|---|---|---|
| Load Settings | 6 claves `loaded`; `Pipeline:BatchSize` = 200 y `RetryCount` = 5 (Production gana); `OpenAI:ApiKey` valor truncado `sk-proj-ab...` (tipo «Key Vault reference») | Label stacking + referencia resuelta |
| List Setting Properties | 8 filas con label (`(no label)` / `Production`), content type y fecha | Vista cruda |
| Refresh Configuration | `Pipeline:BatchSize` antes = 200, después = un número aleatorio 100-999, `changed = true`, `batch_size_updated = true` | Refresco por Sentinel |

Salida: *(pendiente de ejecutar; salida esperada según la guía)*

✅ **Comprobación independiente con `az` tras «Refresh Configuration»:**
```bash
az appconfig kv show -n $AC --auth-mode login --key Pipeline:BatchSize --label Production --query value -o tsv
az appconfig kv show -n $AC --auth-mode login --key Sentinel --query value -o tsv
```
Esperado: el número aleatorio mostrado en la UI y un timestamp Unix en el Sentinel. Si no cambian, el botón falló: lee el mensaje de error de la UI.

**Si falla:** `Forbidden` → roles sin propagar o `az login` con otro usuario; `AZURE_APPCONFIG_ENDPOINT environment variable must be set` → falta `source .env`; `OpenAI:ApiKey` no carga → falta `Key Vault Secrets Officer` (opción 3) o el secreto (opción 4).

## Paso 10 · Preguntas para el docente y repaso
- ¿`Data Reader` + `Secrets User` bastan en producción? (sí; el lab usa Owner/Officer porque también escribe).
- ¿Cómo se activan feature flags (`feature_flags_enabled=True` + `FeatureManager`) si el lab no los trae?
- Test del módulo 2: ver [08-secretos-configuracion.md](../../docs/modulos/08-secretos-configuracion.md#preguntas-de-repaso-knowledge-check-de-la-presentación).

## Cleanup (obligatorio al acabar)
Para Flask con `Ctrl+C`, `deactivate` y:
```bash
export REQUESTS_CA_BUNDLE=/etc/ssl/certs/ca-certificates.crt
az group delete --name rg-ai200-lp8-appcfg --no-wait --yes
az group exists --name rg-ai200-lp8-appcfg
```
Salida: *(pendiente de ejecutar; salida esperada: `true` mientras se borra y `false` al terminar)*

✅ **Comprobación:** repite `az group exists …` hasta `false`. Si pasados 15 minutos sigue `true`: `az group show -n rg-ai200-lp8-appcfg --query properties.provisioningState -o tsv`; si `Failed`, relanza el `delete`.

**Soft delete (store y vault):** el borrado del grupo deja ambos *soft-deleted* con el nombre reservado. Comprobación y purga:
```bash
az keyvault list-deleted --query "[?starts_with(name,'kv-exercise-')].name" -o tsv
az keyvault purge --name kv-exercise-<hash>
az appconfig list-deleted --query "[].name" -o tsv
az appconfig purge --name appconfig-exercise-<hash> --yes
```
Esperado: `list-deleted` muestra cada recurso antes de la purga y sale vacío después. *(`az appconfig list-deleted/purge` y la retención por defecto del store: no verificados; mira `az appconfig purge -h` y Microsoft Learn.)* Si falla por permisos, anotar «soft-deleted, pendiente de purga». Las asignaciones de rol van sobre los recursos y desaparecen con ellos. Si las credenciales caducan antes de verificar, documentarlo como «no verificado».

## Resumen de incidencias
| Síntoma | Causa | Arreglo |
|---|---|---|
| *(vacío: se rellena al ejecutar el lab)* | | |
