# LP8 · Módulo 2 · Ajustes de aplicación con Azure App Configuration

Volver al [índice de LP8](08-secretos-configuracion.md). Lab: [LP8-02 · App Configuration](../../labs/lp8-02-appconfig/README.md). Fuente: presentación del módulo 2.

## Objetivos del módulo (presentación)
- Conectar con App Configuration desde código con la **librería proveedor** de Python y managed identity.
- Organizar ajustes con **labels** e implementar **feature flags**.
- Referenciar secretos de Key Vault desde App Configuration (una única vía de lectura).
- Decidir qué va en App Configuration y qué en Key Vault.

## El servicio
Almacén clave-valor gestionado, separado del código. Claves jerárquicas (`Pipeline:BatchSize`, separador `:` o `/`), **labels** para variantes por entorno, feature flags, refresco dinámico sin reiniciar. Analogía K8s: `ConfigMap` con overlays de Kustomize y recarga en caliente.

## Modelo de datos y conexión
- Par clave-valor con label y content type opcionales.
- `load()` del paquete `azure-appconfiguration-provider` devuelve un objeto tipo diccionario (`config["Pipeline:BatchSize"]`).
- `SettingSelector(key_filter="Pipeline:*", label_filter="Production")` filtra por prefijo y label.
- Hay dos clientes distintos: el **proveedor** (`load`, vista fusionada y refrescable) y `AzureAppConfigurationClient` (gestión: lista cruda, `set_configuration_setting`).

## Labels y composición
- Los selectores se cargan **en orden y el último gana**: primero los valores sin label (`label_filter="\0"`, la etiqueta nula), después `Production`, que sobrescribe las claves coincidentes.
- Analogía: `values.yaml` + `values-prod.yaml` en Helm.

## Feature flags
`load(..., feature_flags_enabled=True)` + `FeatureManager(config).is_enabled("UseNewModel")` (paquete `featuremanagement`). Los operadores activan/desactivan sin redesplegar; tienen su propio ciclo de refresco. *El lab no usa feature flags (no están en el starter); sale en la presentación.*

## Refresco dinámico: clave Sentinel
`load(..., refresh_on=["Sentinel"], refresh_interval=1)` + `provider.refresh()`: el proveedor solo vigila la clave `Sentinel`; cuando cambia su valor, recarga todo. Actualizas varios ajustes y **al final** subes el Sentinel: cambio atómico a ojos de la app. Analogía K8s: anotación con checksum que dispara el rollout, pero sin reiniciar pods.

## Referencias a Key Vault
- App Configuration guarda un **URI** (con content type de referencia), no el valor.
- El proveedor la resuelve solo si le pasas `AzureAppConfigurationKeyVaultOptions(credential=...)`; la app lee secretos y ajustes por el mismo diccionario.
- Roles: la identidad necesita **App Configuration Data Reader** (store) y **Key Vault Secrets User** (vault). `secret_refresh_interval` refresca los secretos con ciclo propio.
- Cómo se crea: `az appconfig kv set-keyvault --secret-identifier <URI del secreto>` (lo hace `azdeploy.py` opción 4).

## ¿App Configuration o Key Vault?
| Criterio | Pregunta | Resultado |
|---|---|---|
| Sensibilidad | ¿Concede acceso a un recurso? | Key Vault |
| Rotación | ¿Necesita auditoría por objeto y caducidad? | Key Vault |
| Control de acceso | ¿Hace falta permiso por objeto? | Key Vault |
| Comportamiento | ¿Cambia el comportamiento (batch, flags, endpoints)? | App Configuration |
Arquitectura complementaria: App Configuration como punto único de entrada; los valores sensibles detrás, vía referencia.

## El lab en una línea
Store `appconfig-exercise-<hash>` (Standard) + vault `kv-exercise-<hash>`; ajustes con y sin label `Production`, `Sentinel`, y `OpenAI:ApiKey` como referencia. App Flask local: `load_settings` (label stacking + resolución de referencia), `list_setting_properties` (vista cruda) y `refresh_configuration` (cambia BatchSize + Sentinel y refresca).

## Test (propuestas, a confirmar)
- **M2-1 → C.** Guarda un URI al secreto + metadatos y el content type de referencia; no copia el valor (A) ni un SAS (B).
- **M2-2 → A.** Principio de mínimo privilegio: lectura de config + lectura de secretos. Data Owner/Administrator dan escritura/administración innecesarias; Secrets User en App Configuration no existe como rol de ese servicio.

## Errores comunes
| Síntoma | Causa |
|---|---|
| `Forbidden` al cargar | Falta `App Configuration Data Owner/Reader` o aún no se propagó |
| `OpenAI:ApiKey` llega como JSON de referencia o falla | Falta `key_vault_options` en `load()` o falta `Secrets User/Officer` sobre el vault |
| `Production` no sobrescribe | Orden de los selectores invertido (el último gana) |
| `refresh()` no recarga | No cambió el valor del Sentinel o no pasó `refresh_interval`; el refresco es perezoso (ocurre al llamar a `refresh()`) |
| Se esperan labels y `load` solo trae la etiqueta nula | Falta el `SettingSelector` del label |

## Preguntas de repaso propias
1. ¿Qué devuelve `list_configuration_settings()` frente a `load()`? La vista cruda (una fila por clave+label, con content type) frente a la fusionada con referencias resueltas.
2. ¿Por qué un Sentinel y no vigilar cada clave? Un único cambio dispara la recarga completa y evita lecturas parciales.
3. ¿Dónde pones la cadena de conexión de Cosmos? En Key Vault, expuesta en App Configuration como referencia.
