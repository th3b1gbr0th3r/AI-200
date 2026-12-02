# Lab LP8-01 · Manage secrets with Azure Key Vault (plataforma: lab de LP8M01)

- **Guía oficial:** https://microsoftlearning.github.io/mslearn-azure-ai/instructions/app-sec-config/01-aks-retrieve-secrets.html (fuente Markdown: `instructions/app-sec-config/01-aks-retrieve-secrets.md`; el código de este README está copiado literal de ahí). **Ojo:** pese al nombre del fichero (`aks`), el lab **no usa AKS**: Key Vault + app Flask local.
- **Estado: PREPARADO, sin ejecutar** (01/12/2026). Todas las salidas marcadas «(pendiente de ejecutar; salida esperada según la guía)» se sustituirán por las reales al hacer el lab.
- **Notas teóricas:** [08-1-keyvault.md](../../docs/modulos/08-1-keyvault.md). Índice del bloque: [08-secretos-configuracion.md](../../docs/modulos/08-secretos-configuracion.md).
- **Duración:** ~20 min según la guía (contar 30 con propagación de roles y la comprobación). **Origen MIT** de `azdeploy.py` y `client/`: ver [`../NOTICE.md`](../NOTICE.md). Zip original: `key-vault-python.zip` (descargado de `https://github.com/MicrosoftLearning/mslearn-azure-ai/raw/main/downloads/python/key-vault-python.zip`; ya descomprimido en esta carpeta, sin modificar).

Cada paso tiene: **por qué → comando → salida → qué mirar → comprobación (y qué hacer si no coincide)**. Los IDs de suscripción se sustituirán por `<sub-id>` al sanear.

## Qué se construye
```
azdeploy.py 1 → RG + Key Vault kv-exercise-<hash> (RBAC habilitado, sin access policies)
azdeploy.py 2 → rol "Key Vault Secrets Officer" para tu usuario sobre el vault
azdeploy.py 3 → 2 secretos: openai-api-key y cosmosdb-connection-string (valores de ejemplo, con tags)
azdeploy.py 5 → .env / .env.ps1 con KEY_VAULT_URL
client/keyvault_functions.py → 4 funciones que pegas tú (retrieve, list, new version, cache)
client/app.py → Flask en http://localhost:5000
```
- Autenticación **sin claves**: `DefaultAzureCredential` (en local usa la sesión de `az login`) + RBAC de datos. Analogía K8s: ServiceAccount + RoleBinding en lugar de un `Secret` con credenciales.
- **No hay AKS ni `kubectl`**: no aplica la regla del proxy de AKS. Sí aplica el proxy de empresa al HTTPS: `az`, `pip` y el SDK de Python hablan con `*.vault.azure.net:443`, de ahí el `REQUESTS_CA_BUNDLE`.
- **Coste:** Key Vault Standard (cobra por operaciones, céntimos por 10.000; importe exacto **no verificado**: mira la página de precios). Un lab de ~30 min cuesta prácticamente cero; se borra igualmente al final.
- Dependencias (`client/requirements.txt`): `azure-identity==1.21.0`, `azure-keyvault-secrets==4.9.0`, `flask==3.1.1`.
- Los secretos que carga el script son **valores de ejemplo públicos** (están en `azdeploy.py`), no credenciales reales.

## Antes de empezar (confirmar con el alumno)
| Qué | Valor | Nota |
|---|---|---|
| Suscripción | La del lab (usuario temporal) | Comprobar con `az account show` (paso 1) |
| Resource group | `rg-ai200-lp8-kv` (o el que imponga la plataforma) | Se borra entero al final |
| Región | La que indique la plataforma; si no, `westeurope` | Si falla por política/cuota, cambiar y repetir |
| Python | 3.12+ (el equipo tiene 3.12.3; `venv`/`ensurepip` disponibles, comprobado con `python3 -I -c "import venv, ensurepip"`) | La guía pide 3.12 o superior |
| `az` CLI | 2.92.0 instalada; sin extensiones adicionales (`az keyvault` es del núcleo) | Comprobado con `az version` |
| Permiso de purga | El usuario del lab debe poder purgar el vault al final | No verificado: si no puede, anotar «soft-deleted, pendiente de purga» |
| Puerto 5000 | Libre en el equipo | Comprobado: sin escucha el 01/12 |

---

## Paso 0 · Preparar la terminal
```bash
cd ~/claude/AI-200-Developing/labs/lp8-01-keyvault
deactivate 2>/dev/null
export REQUESTS_CA_BUNDLE=/etc/ssl/certs/ca-certificates.crt
```
**Por qué:** `deactivate` sale de cualquier `.venv` anterior; `REQUESTS_CA_BUNDLE` hace que `az` y Python confíen en el certificado del proxy (hay que exportarlo en **cada** terminal nueva).

✅ **Comprobación:** `pwd` termina en `labs/lp8-01-keyvault` y `ls` muestra `azdeploy.py` y `client`. Si no, estás en otra carpeta.

## Paso 1 · `az login` con el usuario del lab
```bash
az logout
az login
az account show --query "{sub:name, user:user.name}" -o table
```
Salida: *(pendiente de ejecutar; salida esperada según la guía: selección de suscripción y tabla con la suscripción del lab)*

**Qué mirar:** la suscripción debe ser la del lab, no la de empresa.

✅ **Comprobación:** si sale la cuenta de empresa, repite `az logout` y `az login`.

## Paso 2 · Registrar el proveedor de Key Vault
**Por qué:** si el proveedor no está registrado, `az keyvault create` falla.
```bash
az provider register --namespace Microsoft.KeyVault
az provider show -n Microsoft.KeyVault --query registrationState -o tsv
```
Salida: *(pendiente de ejecutar; salida esperada: sin salida en el `register`; `Registered` en el `show`)*

✅ **Comprobación:** `Registered`. Si sale `Registering`, repite el `show` en un minuto.

## Paso 3 · Poner región y grupo en `azdeploy.py`
**Por qué:** el script tiene dos marcadores y la guía dice que no se cambie nada más.
```bash
sed -i 's/<your-resource-group-name>/rg-ai200-lp8-kv/; s/<your-azure-region>/westeurope/' azdeploy.py
grep -nE '^(rg|location) =' azdeploy.py
```
Salida: *(pendiente de ejecutar; salida esperada: `rg = "rg-ai200-lp8-kv"` y `location = "westeurope"`)*

**Qué mirar:** sustituye los valores por los que dé la plataforma.

✅ **Comprobación:** si algún valor sigue con `<your-…>`, el `sed` no lo encontró: edítalo a mano.

## Paso 4 · Crear vault, rol y secretos (`azdeploy.py` 1, 2, 3)
**Por qué:** el script crea el vault con `--enable-rbac-authorization true` (RBAC en vez de access policies), te asigna **Key Vault Secrets Officer** y guarda dos secretos con `content-type` y tags. Si el vault de ese nombre estaba *soft-deleted* de una ejecución anterior, el script lo **recupera** (`az keyvault recover`) en lugar de crearlo.
```bash
python3 azdeploy.py      # menú → 1 → Enter → 2 → Enter → 3 → Enter
```
Salida: *(pendiente de ejecutar; salida esperada según el script)*
```text
Resource group created: rg-ai200-lp8-kv
Key Vault created: kv-exercise-<hash>
Key Vault Secrets Officer role assigned
Secret stored: openai-api-key
Secret stored: cosmosdb-connection-string
```
**Qué mirar:** el sufijo del vault es un hash de tu object id (se repite entre ejecuciones del mismo usuario: por eso puede aparecer «recovering soft-deleted»).

✅ **Comprobación (solo lectura, con `az`):**
```bash
RG=rg-ai200-lp8-kv
KV=$(az keyvault list -g $RG --query "[0].name" -o tsv); echo $KV
az keyvault show -g $RG -n $KV --query "{estado:properties.provisioningState, rbac:properties.enableRbacAuthorization, softDelete:properties.enableSoftDelete, purgeProt:properties.enablePurgeProtection}" -o tsv
az keyvault secret list --vault-name $KV --query "[].name" -o tsv
az role assignment list --scope $(az keyvault show -g $RG -n $KV --query id -o tsv) --query "[].roleDefinitionName" -o tsv
```
Esperado: `Succeeded True True None` (purge protection sin activar → se podrá purgar); los dos nombres de secreto; `Key Vault Secrets Officer`. Si el secret list da `Forbidden`, el rol no se ha propagado (espera 2-5 min); si falta un secreto, relanza la opción 3.

## Paso 5 · Verificar y obtener la conexión (opciones 4 y 5)
**Por qué:** la opción 4 comprueba estado, secretos y rol; la 5 escribe `.env` con `KEY_VAULT_URL`.
```bash
python3 azdeploy.py      # menú → 4 → Enter → 5 → Enter → 6
source .env
[ -n "${KEY_VAULT_URL:-}" ] && echo "KEY_VAULT_URL definida"; echo "$KEY_VAULT_URL"
```
Salida: *(pendiente de ejecutar; salida esperada: `Status: Succeeded`, `Secret ... : Stored` x2, `Role assigned ... (Key Vault Secrets Officer)`; `KEY_VAULT_URL definida` y `https://kv-exercise-<hash>.vault.azure.net/`)*

**Qué mirar:** `.env` solo contiene la URL (sin claves), por eso se puede versionar.

✅ **Comprobación de red (HTTPS, proxy):**
```bash
curl -s -m 20 -o /dev/null -w "%{http_code}\n" "${KEY_VAULT_URL}secrets?api-version=7.4"
```
Esperado: `401` (el vault responde y exige token: red OK). `000` o error de certificado → proxy: comprueba `REQUESTS_CA_BUNDLE`/`--cacert /etc/ssl/certs/ca-certificates.crt`.

## Paso 6 · Pegar el código en `client/keyvault_functions.py`
**Por qué:** el starter trae `get_client()` (SecretClient + `DefaultAzureCredential`) y los marcadores `BEGIN/END`; las cuatro funciones las escribes tú. Pega cada bloque **entre sus marcadores** con sangría de espacios (no tabs). Código literal de la guía.

Se abre con `code client/keyvault_functions.py`.

### 6.1 Recuperar secretos (`# BEGIN RETRIEVE SECRETS FUNCTION`)
**Por qué:** `get_secret()` devuelve valor y metadatos; el valor se trunca para no mostrarlo entero; `ResourceNotFoundError` = config errónea, `HttpResponseError` = auth/servidor.
```python
def retrieve_secrets():
    """Retrieve secrets and display their metadata."""
    client = get_client()
    results = []

    secret_names = ["openai-api-key", "cosmosdb-connection-string"]

    for name in secret_names:
        try:
            # get_secret returns the secret value and its properties,
            # including version, content type, creation date, and tags
            secret = client.get_secret(name)
            results.append({
                "name": secret.name,
                "value": secret.value[:20] + "..." if len(secret.value) > 20 else secret.value,
                "version": secret.properties.version,
                "content_type": secret.properties.content_type,
                "created_on": str(secret.properties.created_on),
                "tags": secret.properties.tags or {},
                "status": "retrieved"
            })
        except ResourceNotFoundError:
            results.append({
                "name": name,
                "value": None,
                "version": None,
                "content_type": None,
                "created_on": None,
                "tags": {},
                "status": "not found"
            })
        except HttpResponseError as e:
            results.append({
                "name": name,
                "value": None,
                "version": None,
                "content_type": None,
                "created_on": None,
                "tags": {},
                "status": f"error: {e.message}"
            })

    return results
```

### 6.2 Listar propiedades (`# BEGIN LIST SECRETS FUNCTION`)
**Por qué:** `list_properties_of_secrets()` da el inventario **sin valores** (mínimo privilegio).
```python
def list_secret_properties():
    """List all secret properties without retrieving values."""
    client = get_client()
    results = []

    # list_properties_of_secrets returns metadata for every secret
    # in the vault without exposing the secret values, which follows
    # the principle of least privilege
    for prop in client.list_properties_of_secrets():
        results.append({
            "name": prop.name,
            "enabled": prop.enabled,
            "content_type": prop.content_type,
            "created_on": str(prop.created_on),
            "updated_on": str(prop.updated_on)
        })

    return results
```

### 6.3 Crear una versión nueva (`# BEGIN CREATE SECRET VERSION FUNCTION`)
**Por qué:** `set_secret()` sobre un nombre existente crea una versión nueva y conserva la anterior; `get_secret()` sin versión devuelve la última (rotación simulada).
```python
def create_secret_version(secret_name, new_value):
    """Create a new version of a secret and verify the update."""
    client = get_client()

    # Retrieve the current version before updating
    try:
        current = client.get_secret(secret_name)
        old_version = current.properties.version
        old_value = current.value[:20] + "..." if len(current.value) > 20 else current.value
    except ResourceNotFoundError:
        old_version = None
        old_value = None

    # set_secret creates a new version of the secret. The previous
    # version is preserved and can still be retrieved by version ID.
    client.set_secret(
        secret_name,
        new_value,
        content_type="text/plain",
        tags={"environment": "development", "rotated": "true"}
    )

    # Confirm the update by retrieving the secret again —
    # get_secret always returns the latest version
    confirmed = client.get_secret(secret_name)

    return {
        "name": secret_name,
        "old_version": old_version,
        "old_value": old_value,
        "new_version": confirmed.properties.version,
        "new_value": confirmed.value[:20] + "..." if len(confirmed.value) > 20 else confirmed.value,
        "created_on": str(confirmed.properties.created_on),
        "tags": confirmed.properties.tags or {}
    }
```

### 6.4 Recuperación con caché (`# BEGIN CACHED RETRIEVAL FUNCTION`)
**Por qué:** caché en memoria con TTL de 30 s y `time.monotonic()`: 5 rondas × 2 secretos = 10 accesos, solo 2 llamadas al vault.
```python
def cached_retrieval():
    """Demonstrate time-based caching to reduce Key Vault API calls."""
    client = get_client()
    cache = {}
    cache_ttl = 30
    vault_calls = 0
    access_log = []

    secret_names = ["openai-api-key", "cosmosdb-connection-string"]

    # Simulate five rounds of secret access. The first round fetches
    # from Key Vault (cache miss), and subsequent rounds return the
    # cached value if the TTL has not expired.
    for i in range(5):
        for name in secret_names:
            cached = cache.get(name)
            now = time.monotonic()

            if cached and (now - cached["timestamp"]) < cache_ttl:
                access_log.append({
                    "round": i + 1,
                    "secret": name,
                    "result": "cache hit",
                    "value": cached["value"]
                })
            else:
                secret = client.get_secret(name)
                vault_calls += 1
                truncated = secret.value[:20] + "..." if len(secret.value) > 20 else secret.value
                cache[name] = {
                    "value": truncated,
                    "timestamp": now
                }
                access_log.append({
                    "round": i + 1,
                    "secret": name,
                    "result": "cache miss",
                    "value": truncated
                })

    return {
        "access_log": access_log,
        "vault_calls": vault_calls,
        "total_accesses": len(access_log),
        "cache_ttl_seconds": cache_ttl
    }
```

✅ **Comprobación (solo lectura):**
```bash
grep -c "^def " client/keyvault_functions.py
python3 -I -m py_compile client/keyvault_functions.py && echo "sintaxis OK"
```
Esperado: `5` (`get_client` + las 4) y `sintaxis OK`. Si falla con `IndentationError`, el bloque está mal alineado: vuelve a pegarlo y selecciona + Tab.

## Paso 7 · Entorno Python
```bash
cd client
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
pip list | grep -iE "azure-keyvault-secrets|azure-identity|flask"
```
Salida: *(pendiente de ejecutar; salida esperada: `azure-identity 1.21.0`, `azure-keyvault-secrets 4.9.0`, `Flask 3.1.1`)*

**Qué mirar:** si `pip` falla con error de certificado, usa `PIP_CERT=/etc/ssl/certs/ca-certificates.crt pip install -r requirements.txt` (variable acordada para este comando).

✅ **Comprobación:** las tres versiones. Si falta una, repite `pip install`.

## Paso 8 · Ejecutar la app y probar los cuatro patrones
```bash
python app.py
```
Abre `http://localhost:5000` (la terminal debe tener `KEY_VAULT_URL`: si abriste otra, `source ../.env`).

| Botón | Resultado esperado (guía) | Qué demuestra |
|---|---|---|
| Retrieve Secrets | 2 secretos `retrieved`, valor truncado, versión, content type, fecha y tags | `get_secret` + metadatos |
| List Secret Properties | 2 filas: nombre, enabled, content type, fechas (sin valores) | Inventario sin valores |
| Create New Version | Versión anterior y valor frente a la nueva de `openai-api-key` (valor `sk-rotated-key-xxxxxxxx`) | Versionado / rotación |
| Retrieve Secrets (otra vez) | `openai-api-key` con la versión nueva | Última versión por defecto |
| Run Cached Retrieval | Ronda 1: 2 `cache miss`; rondas 2-5: `cache hit`; «2 Key Vault API call(s) for 10 accesses» | Caché con TTL |

Salida: *(pendiente de ejecutar; salida esperada según la guía)*

✅ **Comprobación independiente con `az` (versiones), tras «Create New Version»:**
```bash
az keyvault secret list-versions --vault-name $KV --name openai-api-key --query "[].{v:id, creada:attributes.created}" -o table
```
Esperado: 2 versiones (la del script y la rotada); tras repetir «Create New Version», una más cada vez. No se muestran valores.

**Si falla:** `Forbidden`/`HttpResponseError` → rol sin propagar (espera 2-5 min) o `az login` con otro usuario; `KEY_VAULT_URL environment variable must be set` → falta `source .env`; error de certificado → `REQUESTS_CA_BUNDLE` (paso 0).

## Paso 9 · Preguntas para el docente y repaso
- ¿Rotar con `set_secret` desde la app o con Event Grid? ¿Cómo evitar que la caché de 1 h sirva la clave vieja? (doble credencial o invalidación por evento).
- ¿Qué rol necesita la **app** frente al operador? (`Secrets User` vs `Secrets Officer`; aquí tu usuario tiene Officer solo porque el lab crea una versión).
- Test del módulo 1: ver [08-secretos-configuracion.md](../../docs/modulos/08-secretos-configuracion.md#preguntas-de-repaso-knowledge-check-de-la-presentación).

## Cleanup (obligatorio al acabar)
Para Flask con `Ctrl+C`, `deactivate` y:
```bash
export REQUESTS_CA_BUNDLE=/etc/ssl/certs/ca-certificates.crt
az group delete --name rg-ai200-lp8-kv --no-wait --yes
az group exists --name rg-ai200-lp8-kv
```
Salida: *(pendiente de ejecutar; salida esperada: `true` mientras se borra y `false` al terminar)*

✅ **Comprobación:** repite `az group exists --name rg-ai200-lp8-kv` hasta `false`. Si pasados 15 minutos sigue `true`: `az group show -n rg-ai200-lp8-kv --query properties.provisioningState -o tsv`; si `Failed`, relanza el `delete`.

**Soft delete (punto específico de este lab):** borrar el grupo **no purga** el vault: queda *soft-deleted* con su nombre reservado (90 días por defecto). Comprobación y purga:
```bash
az keyvault list-deleted --query "[?starts_with(name,'kv-exercise-')].{name:name, purgeDate:properties.scheduledPurgeDate}" -o table
az keyvault purge --name kv-exercise-<hash>
az keyvault list-deleted --query "[?starts_with(name,'kv-exercise-')].name" -o tsv
```
Esperado: primero aparece el vault; tras el `purge`, la última consulta sale vacía. Si el `purge` da `Forbidden`, tu usuario no tiene permiso de purga: anotarlo como «soft-deleted, pendiente de purga» (no impide repetir el lab: `azdeploy.py` lo recupera). Las asignaciones de rol van sobre el vault y desaparecen con él. Si las credenciales caducan antes de verificar, documentarlo como «no verificado».

## Resumen de incidencias
| Síntoma | Causa | Arreglo |
|---|---|---|
| *(vacío: se rellena al ejecutar el lab)* | | |
